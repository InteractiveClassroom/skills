# Student 接入模板

## 前置确认

在生成代码前，请确认以下信息：

- **班型**：小班课（Small）/ 直播大班课（Big）？
- **是否需要白板**：需要则传入 `board.domId`
- **是否需要连麦（上台）功能**：小班课可能全员自动上台，大班课需举手连麦
- **classId / userId / token**：由后端接口获取

---

## 完整接入代码

```typescript
import {
  TencentClassroom,
  TEvent,
  StreamType,
} from '@tencent-classroom/sdk';
import type { MemberInfo, ViewBinding, Message } from '@tencent-classroom/sdk';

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
  console.error('SDK 初始化失败:', initResult.message);
  return;
}

// ========== 3. 注册事件监听（必须在 joinClass 前） ==========

// 被踢出课堂
classroom.on(TEvent.KICK_OUT, (reason) => {
  console.warn('被踢出课堂，原因:', reason);
  cleanup();
});

// 课堂结束
classroom.on(TEvent.CLASS_END, () => {
  console.log('课堂已结束');
  cleanup();
});

// 成员变化通知
classroom.on(TEvent.MEMBER_JOIN, (member: MemberInfo) => {
  console.log(`${member.nickName} 加入课堂`);
});

classroom.on(TEvent.MEMBER_LEAVE, (member: MemberInfo) => {
  console.log(`${member.nickName} 离开课堂`);
});

// ========== 4. 加入课堂（学生角色） ==========

const joinResult = await classroom.joinClass({
  classId: 123456789,     // 后端 CreateRoom 返回的课堂 ID
  userId: 'student_001',  // 后端 RegisterUser 返回的用户 ID
  token: 'xxx',           // 后端 LoginUser 返回的 Token
  role: 'student',        // 学生角色
  nickName: '小明',
});
if (!joinResult.ok) {
  console.error('加入课堂失败:', joinResult.message);
  return;
}

// ========== 5. 远端流订阅（stageList$ 驱动） ==========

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

// ========== 6. 等待课堂开始 ==========

const unsubClassStatus = classroom.state.classStatus$.subscribe((status) => {
  // 'notStarted' | 'started' | 'ended' | 'expired'
  if (status === 'started') {
    console.log('课堂已开始');
    showClassContent();
  } else if (status === 'ended') {
    console.log('课堂已结束');
    showEndPage();
  }
});

// ========== 7. 举手连麦 ==========

// 发起举手请求
async function requestHandUp() {
  const handUpResult = await classroom.handUp();
  if (!handUpResult.ok) {
    console.warn('举手失败:', handUpResult.message);
    return;
  }
  console.log('举手成功，等待老师同意...');
}

// 取消举手
async function cancelHandUp() {
  await classroom.handUpCancel();
}

// 监听举手状态变化
const unsubAskStage = classroom.state.askStageStatus$.subscribe((status) => {
  // 'idle' — 未举手
  // 'requesting' — 举手中，等待老师处理
  // 'approved' — 老师同意，即将上台
  // 'rejected' — 老师拒绝
  // 'timeout' — 超时未处理
  updateHandUpUI(status);
});

// ========== 8. 上台后开启音视频 ==========

// ⚠️ 学生必须上台后才能调用 startCamera / startMicrophone
const unsubStageStatus = classroom.state.stageStatus$.subscribe((status) => {
  if (status === 'active') {
    // 上台成功 → 开启摄像头和麦克风
    onStageActive();
  } else {
    // 下台了 → SDK 自动关闭推流，UI 层需清理本地预览
    onStageInactive();
  }
});

async function onStageActive() {
  console.log('已上台，开启音视频');

  const camResult = await classroom.startCamera(
    document.getElementById('local-video')!
  );
  if (!camResult.ok) {
    console.warn('摄像头开启失败:', camResult.message);
  }

  const micResult = await classroom.startMicrophone();
  if (!micResult.ok) {
    console.warn('麦克风开启失败:', micResult.message);
  }

  showLocalVideo();
}

function onStageInactive() {
  console.log('已下台，隐藏本地视频');
  // SDK 自动关闭音视频推流，UI 层只需隐藏预览区域
  hideLocalVideo();
}

// ========== 9. IM 消息收发 ==========

// 发送文本消息
async function sendMessage(text: string) {
  const result = await classroom.sendTextMessage(text);
  if (!result.ok) {
    console.warn('发送失败:', result.message);
  }
}

// 订阅消息列表（新消息自动追加）
const unsubMessageList = classroom.state.messageList$.subscribe(
  (messages: Message[]) => {
    renderChatList(messages);
  }
);

// 订阅未读计数
const unsubUnread = classroom.state.messageUnreadCount$.subscribe((count) => {
  updateBadge(count);
});

// 标记已读
function markRead() {
  classroom.markAllMessagesAsRead();
}

// ========== 10. 清理退出 ==========

function cleanup() {
  // 解绑所有远端流
  for (const [, binding] of bindings) {
    classroom.unbindRemoteView(binding);
  }
  bindings.clear();

  // 取消所有订阅
  unsubStageList();
  unsubClassStatus();
  unsubAskStage();
  unsubStageStatus();
  unsubMessageList();
  unsubUnread();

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

function showLocalVideo(): void {
  document.getElementById('local-video')!.style.display = 'block';
}

function hideLocalVideo(): void {
  document.getElementById('local-video')!.style.display = 'none';
}

function showClassContent(): void {
  // 显示课堂内容区域
}

function showEndPage(): void {
  // 显示结课页面
}

function updateHandUpUI(status: string): void {
  // 更新举手按钮状态
}

function renderChatList(messages: Message[]): void {
  // 渲染聊天列表
}

function updateBadge(count: number): void {
  // 更新未读数角标
}
```

---

## 注意事项

1. **学生不能直接推流**：必须等 `stageStatus$` 变为 `'active'` 后才能调用 `startCamera` / `startMicrophone`，否则返回 `NO_PERMISSION(1010)` 错误
2. **举手流程**：`handUp()` → 等待老师 `memberAction(Stage_Up)` → `stageStatus$` 变为 `'active'` → 开启音视频
3. **下台自动关流**：学生下台时 SDK 自动关闭音视频推流，但 UI 层需要自行隐藏本地预览 DOM
4. **白板权限联动**：学生上台后自动获得白板涂鸦权限（`boardPermission$` 变为 true），下台后自动失去
5. **事件监听时机**：`classroom.on()` 必须在 `joinClass()` 前注册，否则可能丢失早期事件
6. **远端流必须响应式**：禁止写死 userId 调用 `bindRemoteView`，必须订阅 `stageList$` 动态绑定
7. **课堂状态**：学生进房后应先检查 `classStatus$`，如为 `'notStarted'` 则显示等待页面
8. **资源必须释放**：`leaveClass()` 和 `destroy()` 必须都调用，缺一不可
9. **小班课自动上台**：部分小班课配置全员自动上台，学生进房后 `stageStatus$` 直接变为 `'active'`，无需举手
