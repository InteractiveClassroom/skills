# IM 消息收发

## 发送消息

```typescript
import { TencentClassroom, TEvent } from '@tencent-classroom/sdk';

const classroom = TencentClassroom.instance;

// 发送文本消息
const result = await classroom.sendTextMessage('大家好！');
if (!result.ok) {
  console.warn('发送失败:', result.message);
}

// 发送图片消息
const file = document.querySelector<HTMLInputElement>('input[type=file]')!.files![0];
await classroom.sendImageMessage(file);

// 发送文件消息
await classroom.sendFileMessage(file);

// 定向私聊（仅指定用户可见）
await classroom.sendDirectedMessage('student_001', '请回答问题');

// 发送自定义消息
await classroom.sendCustomMessage({ type: 'emoji', code: '👍' });
```

## 接收消息（响应式订阅）

```typescript
// 订阅消息列表（新消息自动追加）
const unsubscribe = classroom.state.messageList$.subscribe((messages) => {
  renderChatList(messages);
});

// 订阅未读计数
classroom.state.messageUnreadCount$.subscribe((count) => {
  updateBadge(count);
});

// 标记已读
classroom.markAllMessagesAsRead();
```

## 拉取历史消息

SDK 提供四个互补 API：

| API | 实现 | 用途 |
|---|---|---|
| `fetchHistoryMessages()` | 课堂后台 HTTP `record/getClassMessage` | 进房历史（SDK 自动调用一次） |
| `loadOlderMessages(count)` | TIM SDK `getMessageListHopping`（direction=0） | 向上分页，UI 滚到顶部时调用 |
| `loadNewerMessages(count)` | TIM SDK `getMessageListHopping`（direction=1） | 向下渐进分页，滚到底部时调用 |
| `seekToLatestMessages()` | TIM SDK `getMessageList` 循环约 100 条 + replace | 一键回到最新（"↓ N 条新消息"按钮） |

```typescript
// 进房历史（通常无需手动调用，SDK 自动调用一次；可作为重拉/刷新兜底）
const history = await classroom.fetchHistoryMessages();
if (history.ok) prependMessages(history.data);

// 滚动到顶部时分页加载更早消息（基于 messageList$ 头部 seq 锚点）
const older = await classroom.loadOlderMessages(15);
if (older.ok && older.data.length === 0) console.log('已无更早消息');

// 滚动到底部时渐进追上实时尾（处于历史浏览态时调用）
const newer = await classroom.loadNewerMessages(15);
if (newer.ok && newer.data.length === 0) console.log('已是最新');

// 用户点击"↓ N 条新消息"按钮 → 一键回到最新（整批替换约 100 条最新）
if (classroom.state.hasNewerMessages$.get()) {
  await classroom.seekToLatestMessages();
}
```

> 消息列表 `messageList$` 内置 **500 条上限**，触发**双向裁剪**：
> - append（实时 / `loadNewerMessages`）超限 → 裁头部 → `state.hasOlderMessages$=true`
> - prepend（`loadOlderMessages`）超限 → 裁尾部 → `state.hasNewerMessages$=true`（进入"历史浏览"模式）
>
> 历史浏览态下：实时消息**不再追加到列表**，仅累加 `state.newerMessagesCount$`；UI 应订阅这两个状态展示"↓ N 条新消息"按钮。
>
> 5 个用户主动发送 API（sendText/Image/File/Custom/DirectedMessage）在 `hasNewerMessages$=true` 时**自动 await `seekToLatestMessages()`**，无需调用方处理。

## 撤回消息

```typescript
// 撤回自己的消息（参数为 Message.id 字符串）
await classroom.revokeMessage(message.id);

// 老师/助教撤回他人消息（参数为 Message.seq 数字）
await classroom.revokeClassMessage(message.seq);
```

## 禁言控制（老师/助教）

```typescript
// 设置聊天模式
await classroom.setSilenceMode('freeChat');    // 自由聊天
await classroom.setSilenceMode('muteAll');     // 全员禁言
await classroom.setSilenceMode('publicOnly');  // 仅公开消息
await classroom.setSilenceMode('privateOnly'); // 仅私聊

// 对单个学生禁言
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Silence,
});
```

## 清理

```typescript
// 组件卸载时取消订阅
unsubscribe();
```
