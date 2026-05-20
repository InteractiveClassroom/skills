<!--
  @generated from docs/.generated/sdk/groups/im.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
### fetchHistoryMessages()

拉取历史消息（支持增量分页加载，SDK 内部维护游标，不会返回重复消息）。

| 参数 | 类型 | 说明 |
|------|------|------|
| count? | `number` | 本次拉取条数（默认 20） |

**返回值**: `Promise<TResult<Message[]>>`

**示例**:

```ts
// 增量加载模式：滚动到顶部时继续拉取 / Incremental loading: fetch more on scroll-to-top
const first = await classroom.fetchHistoryMessages(20);
// ... 用户滚动到顶部 / user scrolls to top ...
const more = await classroom.fetchHistoryMessages(20);
if (more.ok && more.data.length === 0) {
  // 已无更多历史消息 / No more history messages
}
```

---

### markAllMessagesAsRead()

标记所有消息已读，将未读计数归零。

**返回值**: `void`

---

### markMessageAsRead()

标记指定序列号以前的消息为已读。

| 参数 | 类型 | 说明 |
|------|------|------|
| seq | `number` | 消息序列号（Message.seq 字段） |

**返回值**: `void`

---

### revokeMessage()

撤回消息（老师/助教可撤回他人消息；所有人可撤回自己 2 分钟内的消息）。

| 参数 | 类型 | 说明 |
|------|------|------|
| messageId | `string` | 消息 ID（Message.id 字段） |

**返回值**: `Promise<TResult>`

---

### sendCustomMessage()

发送自定义消息到群聊（content 会被序列化为 JSON 字符串，用于业务自定义扩展）。

| 参数 | 类型 | 说明 |
|------|------|------|
| data | `object` | 自定义消息数据对象，将被 JSON.stringify 序列化 |

**返回值**: `Promise<TResult>`

---

### sendDirectedMessage()

发送定向私聊消息，仅指定用户可见，不出现在群聊消息列表中。

| 参数 | 类型 | 说明 |
|------|------|------|
| toUserId | `string` | 目标用户 ID |
| text | `string` | 消息文本 |

**返回值**: `Promise<TResult>`

---

### sendFileMessage()

发送文件消息到群聊（支持任意格式文件）。

| 参数 | 类型 | 说明 |
|------|------|------|
| file | `File` | 文件对象 |

**返回值**: `Promise<TResult>`

---

### sendImageMessage()

发送图片消息到群聊（支持 jpg/png/gif 等常见图片格式）。

| 参数 | 类型 | 说明 |
|------|------|------|
| file | `File` | 图片文件对象 |

**返回值**: `Promise<TResult>`

---

### sendTextMessage()

发送群聊文本消息，所有课堂参与者可见。

| 参数 | 类型 | 说明 |
|------|------|------|
| text | `string` | 消息文本内容 |

**返回值**: `Promise<TResult>`

**示例**:

```ts
const result = await classroom.sendTextMessage('大家好！');
if (!result.ok) toast.error(result.message);
```

---