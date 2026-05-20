# Assistant 接入模板

## 前置确认

在生成代码前，请确认以下信息：

- **班型**：小班课（Small）/ 直播大班课（Big）/ 圆桌会议（RoundTable）？
- **是否需要白板**：需要则传入 `board.domId`
- **classId / userId / token**：由后端接口获取

---

## 与老师的区别

| 对比项 | 老师（teacher） | 助教（assistant） |
|--------|----------------|------------------|
| 上台方式 | 自动上台（avAutoStage） | 默认在台上（但非 avAutoStage） |
| 管理权限 | 完整 | 与老师一致 |
| 成员列表可见 | 是 | 是 |
| 是否为课堂所有者 | 是（teacherId） | 否 |
| joinClass role | `'teacher'` | `'assistant'` |
| 角色判断 | `userId === classInfo.teacherId` | `userId in classInfo.assistants` |

> 助教的能力和老师几乎一致：可以上下课、管理成员、开关音视频、操作白板/课件。  
> 主要区别：助教不是课堂所有者，部分后台设置可能限制助教的特定操作。

---

## 完整接入代码

```typescript
import {
  TencentClassroom,
  TEvent,
  StreamType,
  MemberActionType,
} from '@tencent-classroom/sdk';
import type { MemberInfo, ViewBinding } from '@tencent-classroom/sdk';

// ========== 1. 创建实例 ==========

const classroom = new TencentClassroom({
  schoolId: 100,          // 你的应用 ID
  board: {
    domId: 'board-container', // 白板挂载容器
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

// 被踢出课堂
classroom.on(TEvent.KICK_OUT, (reason) => {
  console.warn('被踢出课堂，原因:', reason);
  cleanup();
});

// 学生加入/离开
classroom.on(TEvent.MEMBER_JOIN, (member: MemberInfo) => {
  console.log(`${member.nickName} 加入课堂`);
});

classroom.on(TEvent.MEMBER_LEAVE, (member: MemberInfo) => {
  console.log(`${member.nickName} 离开课堂`);
});

// 课堂结束
classroom.on(TEvent.CLASS_END, () => {
  console.log('课堂已结束');
  cleanup();
});

// ========== 4. 加入课堂（助教角色） ==========

const joinResult = await classroom.joinClass({
  classId: 123456789,       // 后端 CreateRoom 返回的课堂 ID
  userId: 'assistant_001',  // 后端 RegisterUser 返回的用户 ID
  token: 'xxx',             // 后端 LoginUser 返回的 Token
  role: 'assistant',        // 助教角色
  nickName: '李助教',
});
if (!joinResult.ok) {
  console.error('加入课堂失败:', joinResult.message);
  return;
}

// ========== 5. 开启本地音视频（助教默认在台上，可直接推流） ==========

// 开启摄像头
const camResult = await classroom.startCamera(
  document.getElementById('local-video')!
);
if (!camResult.ok) {
  console.warn('摄像头开启失败:', camResult.message);
}

// 开启麦克风
const micResult = await classroom.startMicrophone();
if (!micResult.ok) {
  console.warn('麦克风开启失败:', micResult.message);
}

// ========== 6. 远端流订阅（stageList$ 驱动） ==========

const bindings = new Map<string, ViewBinding>();
const myUserId = classroom.state.userId$.get();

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

    // 绑定新上台成员（跳过自己）
    for (const member of stageMembers) {
      if (member.userId === myUserId) continue;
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

// ========== 7. 课堂管理（助教与老师权限一致） ==========

// --- 上下课管理 ---
// 助教也可以开始/结束课堂
const startResult = await classroom.startClass();
if (!startResult.ok) {
  console.warn('开始上课失败:', startResult.message);
}

// --- 禁言控制 ---
await classroom.setSilenceMode('muteAll');    // 全员禁言
await classroom.setSilenceMode('freeChat');   // 恢复自由聊天

// --- 全员静音 ---
await classroom.muteAudioAll(true);

// --- 设置布局 ---
await classroom.setLayout('grid');

// ========== 8. 成员管理（助教与老师权限一致） ==========

// 邀请学生上台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Up,
});

// 请学生下台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Down,
});

// 踢出学生
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Kick_Out,
});

// 关闭学生麦克风
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Mic_Close,
});

// 关闭学生摄像头
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Camera_Close,
});

// 授予白板权限
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Board_Enable,
});

// --- 处理举手列表 ---
const unsubHandUp = classroom.state.handUpList$.subscribe(
  (list: MemberInfo[]) => {
    renderHandUpPanel(list);
  }
);

// 同意上台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Up,
});

// 清空所有举手
await classroom.clearHandUpList();

// ========== 9. 结束课堂 ==========

const endResult = await classroom.endClass();
if (!endResult.ok) {
  console.warn('结束课堂失败:', endResult.message);
}

// ========== 10. 清理退出 ==========

function cleanup() {
  // 解绑所有远端流
  for (const [, binding] of bindings) {
    classroom.unbindRemoteView(binding);
  }
  bindings.clear();

  // 取消订阅
  unsubStageList();
  unsubHandUp();

  // 离开课堂
  classroom.leaveClass();

  // 销毁实例
  classroom.destroy();
}

// 正常流程结束时调用
cleanup();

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

function renderHandUpPanel(list: MemberInfo[]): void {
  // 渲染举手面板
}
```

---

## 注意事项

1. **助教默认在台上**：助教进房后默认在台上，可直接调用 `startCamera` / `startMicrophone`，无需等待
2. **权限与老师一致**：助教拥有与老师相同的管理权限（上下课、成员管理、禁言、白板等）
3. **非课堂所有者**：助教不是 `classInfo.teacherId`，某些极端场景后台配置可能限制助教操作
4. **多助教支持**：同一课堂可有多位助教，都在 `classInfo.assistants` 列表中
5. **事件监听时机**：`classroom.on()` 必须在 `joinClass()` 前注册
6. **远端流必须响应式**：禁止写死 userId 调用 `bindRemoteView`，必须订阅 `stageList$` 动态绑定
7. **资源必须释放**：`leaveClass()` 和 `destroy()` 必须都调用，缺一不可
8. **TResult 检查**：所有异步方法返回 `TResult<T>`，必须检查 `result.ok`，禁止 try/catch
