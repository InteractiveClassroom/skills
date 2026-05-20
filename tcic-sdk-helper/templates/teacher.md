# Teacher 接入模板

## 前置确认

在生成代码前，请确认以下信息：

- **班型**：小班课（Small）/ 直播大班课（Big）/ 圆桌会议（RoundTable）？
- **是否需要白板**：需要则传入 `board.domId`
- **classId / userId / token**：由后端接口获取（CreateRoom / RegisterUser / LoginUser）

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
    domId: 'board-container', // 白板挂载容器（如不需白板可去掉此配置）
    ratio: '16:9',
  },
});

// ========== 2. 初始化 SDK ==========

const initResult = await classroom.init();
if (!initResult.ok) {
  // 初始化失败，检查网络或 schoolId 是否正确
  console.error('SDK 初始化失败:', initResult.message);
  return;
}

// ========== 3. 注册事件监听（必须在 joinClass 前） ==========

// 被踢出课堂（Token 过期、管理员踢出、重复登录等）
classroom.on(TEvent.KICK_OUT, (reason) => {
  console.warn('被踢出课堂，原因:', reason);
  // 执行清理逻辑并跳转到退出页
  cleanup();
});

// 学生加入课堂
classroom.on(TEvent.MEMBER_JOIN, (member: MemberInfo) => {
  console.log(`${member.nickName} 加入课堂`);
});

// 学生离开课堂
classroom.on(TEvent.MEMBER_LEAVE, (member: MemberInfo) => {
  console.log(`${member.nickName} 离开课堂`);
});

// 课堂结束（其他老师/助教调用了 endClass）
classroom.on(TEvent.CLASS_END, () => {
  console.log('课堂已结束');
  cleanup();
});

// ========== 4. 加入课堂（老师角色） ==========

const joinResult = await classroom.joinClass({
  classId: 123456789,     // 后端 CreateRoom 返回的课堂 ID
  userId: 'teacher_001',  // 后端 RegisterUser 返回的用户 ID
  token: 'xxx',           // 后端 LoginUser 返回的 Token
  role: 'teacher',        // 老师角色
  nickName: '张老师',
});
if (!joinResult.ok) {
  console.error('加入课堂失败:', joinResult.message);
  return;
}

// ========== 5. 开启本地音视频（老师自动上台，无需等待） ==========

// 开启摄像头（传入 DOM 容器用于本地预览）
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
        removeVideoDom(userId); // 你的 DOM 清理逻辑
        bindings.delete(userId);
      }
    }

    // 绑定新上台成员（跳过自己，自己用 startCamera 渲染）
    for (const member of stageMembers) {
      if (member.userId === myUserId) continue;
      if (bindings.has(member.userId)) continue;

      const dom = createVideoDom(member.userId); // 你的 DOM 创建逻辑
      const binding = classroom.bindRemoteView(
        member.userId,
        dom,
        StreamType.Camera,
      );
      bindings.set(member.userId, binding);
    }
  }
);

// ========== 7. 开始上课 ==========

const startResult = await classroom.startClass();
if (!startResult.ok) {
  console.warn('开始上课失败:', startResult.message);
}

// ========== 8. 课堂管理操作 ==========

// --- 禁言控制 ---
// 全员禁言
await classroom.setSilenceMode('muteAll');
// 恢复自由聊天
await classroom.setSilenceMode('freeChat');

// --- 全员静音 ---
await classroom.muteAudioAll(true);   // 静音
await classroom.muteAudioAll(false);  // 取消静音

// --- 设置课堂布局 ---
await classroom.setLayout('grid');    // 九宫格/宫格模式

// ========== 9. 成员管理操作 ==========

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

// --- 处理举手列表 ---
classroom.state.handUpList$.subscribe((list: MemberInfo[]) => {
  // 渲染举手列表 UI
  renderHandUpPanel(list);
});

// 同意学生上台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Up,
});

// 清空所有举手
await classroom.clearHandUpList();

// ========== 10. 结束课堂 ==========

const endResult = await classroom.endClass();
if (!endResult.ok) {
  console.warn('结束课堂失败:', endResult.message);
}

// ========== 11. 清理退出 ==========

function cleanup() {
  // 解绑所有远端流
  for (const [, binding] of bindings) {
    classroom.unbindRemoteView(binding);
  }
  bindings.clear();

  // 取消订阅
  unsubStageList();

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

1. **老师自动上台**：老师进房后 `stageStatus$` 自动为 `'active'`，无需等待即可调 `startCamera` / `startMicrophone`
2. **事件监听时机**：`classroom.on()` 必须在 `joinClass()` 前注册，否则可能丢失早期事件
3. **远端流必须响应式**：禁止写死 userId 调用 `bindRemoteView`，必须订阅 `stageList$` 动态绑定
4. **资源必须释放**：`leaveClass()` 和 `destroy()` 必须都调用，缺一不可
5. **TResult 检查**：所有异步方法返回 `TResult<T>`，必须检查 `result.ok`，禁止 try/catch
6. **白板配置**：如需白板，在 `new TencentClassroom()` 时传入 `board.domId`，SDK 在 joinClass 后自动初始化
7. **班型透明**：`bindRemoteView` 对所有班型统一使用，SDK 内部自动选择 RTC 或 Live 渲染
