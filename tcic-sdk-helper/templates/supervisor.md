# Supervisor 接入模板

## 前置确认

在生成代码前，请确认以下信息：

- **班型**：小班课（Small）/ 直播大班课（Big）？
- **classId / userId / token**：由后端接口获取
- **用途**：巡课监控 / 录制回放 / 质量巡检？

---

## 巡课角色特点

| 特性 | 说明 |
|------|------|
| 音视频 | 只能观看，不能推流（不能上台） |
| 白板 | 只能查看，不能涂鸦 |
| 成员列表 | **不可见**：不出现在花名册中，不触发 MEMBER_JOIN 事件 |
| IM 消息 | 不能发送消息，可以查看消息记录 |
| 成员管理 | 无权操作（不能踢人、邀请上台等） |
| 课堂信息 | 可以查看课堂信息（classInfo、成员数等） |

> 巡课是完全只读的"隐形旁观者"——其他人看不到巡课员的存在。

---

## 完整接入代码

```typescript
import {
  TencentClassroom,
  TEvent,
  StreamType,
} from '@tencent-classroom/sdk';
import type { MemberInfo, ViewBinding } from '@tencent-classroom/sdk';

// ========== 1. 创建实例 ==========

const classroom = new TencentClassroom({
  schoolId: 100,          // 你的应用 ID
  board: {
    domId: 'board-container', // 白板挂载容器（只读查看）
    ratio: '16:9',
  },
});

// ========== 2. 初始化 SDK ==========

const initResult = await classroom.init();
if (!initResult.ok) {
  console.error('SDK 初始化失败:', initResult.message);
  return;
}

// ========== 3. 注册事件监听（必须在 joinClass 前） ==========

// 被踢出（Token 过期等）
classroom.on(TEvent.KICK_OUT, (reason) => {
  console.warn('被踢出，原因:', reason);
  cleanup();
});

// 课堂结束
classroom.on(TEvent.CLASS_END, () => {
  console.log('课堂已结束');
  cleanup();
});

// ========== 4. 加入课堂（巡课角色） ==========

const joinResult = await classroom.joinClass({
  classId: 123456789,       // 后端 CreateRoom 返回的课堂 ID
  userId: 'supervisor_001', // 后端 RegisterUser 返回的用户 ID
  token: 'xxx',             // 后端 LoginUser 返回的 Token
  role: 'supervisor',       // 巡课角色
  nickName: '巡课员',
});
if (!joinResult.ok) {
  console.error('加入课堂失败:', joinResult.message);
  return;
}

// ========== 5. 远端流订阅（只读观看） ==========

// 巡课员不能推流，只能观看台上成员的音视频
const bindings = new Map<string, ViewBinding>();

const unsubStageList = classroom.state.stageList$.subscribe(
  (stageMembers: MemberInfo[]) => {
    const currentIds = new Set(stageMembers.map((m) => m.userId));

    // 解绑已下台成员
    for (const [userId, binding] of bindings) {
      if (!currentIds.has(userId)) {
        classroom.unbindRemoteView(binding);
        removeVideoDom(userId);
        bindings.delete(userId);
      }
    }

    // 绑定新上台成员（巡课员不在台上，不需要跳过自己）
    for (const member of stageMembers) {
      if (bindings.has(member.userId)) continue;

      const dom = createVideoDom(member.userId);
      const binding = classroom.bindRemoteView(
        member.userId,
        dom,
        StreamType.Camera,
      );
      bindings.set(member.userId, binding);
    }
  }
);

// ========== 6. 监听课堂状态 ==========

const unsubClassStatus = classroom.state.classStatus$.subscribe((status) => {
  // 'notStarted' | 'started' | 'ended' | 'expired'
  updateStatusIndicator(status);
});

// ========== 7. 查看课堂信息（只读） ==========

// 查看成员数量
const unsubMemberCount = classroom.state.memberCount$.subscribe((count) => {
  updateMemberCountDisplay(count);
});

// 查看消息记录（只读，不能发送）
const unsubMessageList = classroom.state.messageList$.subscribe((messages) => {
  renderChatLog(messages);
});

// ========== 8. 屏幕共享流观看（可选） ==========

let screenBinding: ViewBinding | null = null;

const unsubScreenShare = classroom.state.screenShareStatus$.subscribe(
  (status) => {
    if (status === 'receiving') {
      const screenUserId = classroom.state.screenShareUserId$.get();
      if (screenUserId && !screenBinding) {
        const screenDom = document.getElementById('screen-share-container')!;
        screenBinding = classroom.bindRemoteView(
          screenUserId,
          screenDom,
          StreamType.Screen,
        );
      }
    } else {
      if (screenBinding) {
        classroom.unbindRemoteView(screenBinding);
        screenBinding = null;
      }
    }
  }
);

// ========== 9. 清理退出 ==========

function cleanup() {
  // 解绑所有远端流
  for (const [, binding] of bindings) {
    classroom.unbindRemoteView(binding);
  }
  bindings.clear();

  // 解绑屏幕共享
  if (screenBinding) {
    classroom.unbindRemoteView(screenBinding);
    screenBinding = null;
  }

  // 取消所有订阅
  unsubStageList();
  unsubClassStatus();
  unsubMemberCount();
  unsubMessageList();
  unsubScreenShare();

  // 离开课堂
  classroom.leaveClass();

  // 销毁实例
  classroom.destroy();
}

// 页面卸载时调用
window.addEventListener('beforeunload', () => {
  cleanup();
});

// ========== 辅助函数（需要开发者自行实现） ==========

function createVideoDom(userId: string): HTMLElement {
  const container = document.getElementById('video-grid')!;
  const div = document.createElement('div');
  div.id = `video-${userId}`;
  div.className = 'tc-video-item';
  container.appendChild(div);
  return div;
}

function removeVideoDom(userId: string): void {
  const dom = document.getElementById(`video-${userId}`);
  dom?.remove();
}

function updateStatusIndicator(status: string): void {
  // 更新课堂状态指示器
}

function updateMemberCountDisplay(count: number): void {
  // 更新成员数量显示
}

function renderChatLog(messages: unknown[]): void {
  // 渲染聊天记录（只读）
}
```

---

## 注意事项

1. **纯只读角色**：巡课员不能推流、不能发消息、不能管理成员，任何写操作都会返回 `NO_PERMISSION` 错误
2. **不可见**：巡课员不出现在成员列表中，不会触发其他人端的 `MEMBER_JOIN` 事件
3. **不需要跳过自己**：巡课员不会出现在 `stageList$` 中，无需 `myUserId` 过滤（但加上也不影响）
4. **白板只读**：白板内容可以看到（SDK 自动渲染到 `board.domId`），但没有涂鸦权限
5. **适合场景**：教学质量巡检、课堂录制、管理后台实时监控
6. **事件监听时机**：`classroom.on()` 必须在 `joinClass()` 前注册
7. **资源必须释放**：`leaveClass()` 和 `destroy()` 必须都调用，缺一不可
8. **TResult 检查**：所有异步方法返回 `TResult<T>`，必须检查 `result.ok`，禁止 try/catch
