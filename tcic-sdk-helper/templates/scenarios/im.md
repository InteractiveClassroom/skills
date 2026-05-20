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

```typescript
const history = await classroom.fetchHistoryMessages(20);
if (history.ok) {
  prependMessages(history.data); // Message[] 类型
}
```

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
