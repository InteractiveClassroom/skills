<!--
  @generated from docs/.generated/sdk/groups/classroom.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->

## 目录

- [canControlClass()](#cancontrolclass)
- [canManageMember()](#canmanagemember)
- [canOpenCamera()](#canopencamera)
- [canOpenMic()](#canopenmic)
- [canOperateBoard()](#canoperateboard)
- [canOperateDocument()](#canoperatedocument)
- [canSendChatMessage()](#cansendchatmessage)
- [canShareScreen()](#cansharescreen)
- [endClass()](#endclass)
- [getAllPermissions()](#getallpermissions)
- [getClassInfo()](#getclassinfo)
- [getTasks()](#gettasks)
- [getTranslateConfig()](#gettranslateconfig)
- [getUserPermission()](#getuserpermission)
- [isFeatureAvailable()](#isfeatureavailable)
- [isOnStage()](#isonstage)
- [muteAudioAll()](#muteaudioall)
- [muteVideoAll()](#mutevideoall)
- [releaseResource()](#releaseresource)
- [requireResource()](#requireresource)
- [revokeClassMessage()](#revokeclassmessage)
- [setClassCustomData()](#setclasscustomdata)
- [setEnableStage()](#setenablestage)
- [setLayout()](#setlayout)
- [setResourceLimit()](#setresourcelimit)
- [setSilenceMode()](#setsilencemode)
- [setTranslate()](#settranslate)
- [startClass()](#startclass)
- [stopTask()](#stoptask)
- [submitClassRate()](#submitclassrate)
- [translate()](#translate)
- [updateTask()](#updatetask)

---
### canControlClass()

当前用户是否可以控制课堂生命周期（开始/结束上课，通常仅老师拥有此权限）。

**返回值**: `boolean`

---

### canManageMember()

当前用户是否可以管理成员（踢人/禁言/上下台/授权，通常仅老师/助教拥有此权限）。

**返回值**: `boolean`

---

### canOpenCamera()

当前用户是否可以打开摄像头（综合考虑全员禁视频 + 个人权限）。

**返回值**: `boolean`

---

### canOpenMic()

当前用户是否可以打开麦克风（综合考虑全员静音状态 + 个人权限）。

**返回值**: `boolean`

---

### canOperateBoard()

当前用户是否拥有白板权限（涂鸦、工具切换、翻页等全部白板操作能力）。

后台只有一个统一的 `board` 权限，涵盖所有白板操作。
老师/助教默认 true，学生需老师通过 memberAction(Board_Enable) 授权。

**返回值**: `boolean`

---

### canOperateDocument()

当前用户是否可以操作课件（上传/删除/绑定白板，通常仅老师/助教拥有此权限）。

**返回值**: `boolean`

---

### canSendChatMessage()

当前用户是否可以发送聊天消息（综合禁言模式 + 角色权限 + 个人禁言状态）。

**返回值**: `boolean`

---

### canShareScreen()

当前用户是否可以屏幕共享（需要 screenSharePermission > 0）。

**返回值**: `boolean`

---

### endClass()

结束课堂（老师/助教权限）。状态最终更新由 IM class_end 信令驱动，不立即变更本地状态。

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
const result = await classroom.endClass();
if (result.ok) {
  // 结课请求已发送，等待 IM 信令确认后 classStatus$ 变为 'ended'
  // End request sent; classStatus$ updates to 'ended' once IM signal arrives
}
```

---

### getAllPermissions()

获取所有在线用户的权限信息列表。

**返回值**: `MemberInfo[]`

---

### getClassInfo()

主动拉取最新课堂信息（进房后 SDK 会自动更新，此方法用于强制刷新场景）。

| 参数 | 类型 | 说明 |
|------|------|------|
| allTask? | `boolean` | true=同时拉取所有任务列表 / true=also fetch all tasks |

**返回值**: `Promise<TResult<ClassInfo>>`

---

### getTasks()

查询课堂任务列表（本地缓存优先；传入 seq 时与服务端比对，仅差异时才刷新）。

| 参数 | 类型 | 说明 |
|------|------|------|
| seq? | `number` | 本地已知的最新任务序列号（用于增量判断） |

**返回值**: `Promise<TResult<GetTaskListResult>>`

---

### getTranslateConfig()

获取当前翻译配置（同步方法，从本地缓存读取，包含是否开启及目标语言）。

**返回值**: [`TranslateConfig`](/sdk/types/TranslateConfig)

---

### getUserPermission()

获取指定用户的权限信息（来自本地 memberMap$ 缓存）。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 目标用户 ID |

**返回值**: `MemberInfo | null`

---

### isFeatureAvailable()

三层权限检查：套餐功能开关 → 动态授权（老师实时授予/收回） → 角色默认能力。

传入 `PackageFeatureConfig` 或 `RoleCapabilities` 的 key 名即可判断当前用户是否拥有该能力。

| 参数 | 类型 | 说明 |
|------|------|------|
| feature | `keyof PackageFeatureConfig \| keyof RoleCapabilities` | 功能/权限名称 |

**返回值**: `boolean`

**示例**:

```ts
if (classroom.isFeatureAvailable('memberManage')) {
  // 可管理成员 / Can manage members
}
if (classroom.isFeatureAvailable('enableBeauty')) {
  // 套餐支持美颜 / Package supports beauty
}
```

---

### isOnStage()

当前用户是否在台上（即 stage 字段为 true，可使用音视频能力）。

**返回值**: `boolean`

---

### muteAudioAll()

全体音频静音/解除静音（老师/助教权限），影响所有学生的麦克风开启权限。

| 参数 | 类型 | 说明 |
|------|------|------|
| mute | `boolean` | true=全体静音 / mute all, false=解除全体静音 / unmute all |

**返回值**: `Promise<TResult<void>>`

---

### muteVideoAll()

全体禁视频/解除禁视频（老师/助教权限），影响所有学生的摄像头开启权限。

| 参数 | 类型 | 说明 |
|------|------|------|
| mute | `boolean` | true=全体禁视频 / disable all video, false=解除 / re-enable |

**返回值**: `Promise<TResult<void>>`

---

### releaseResource()

释放已持有的资源（如停止屏幕共享时释放锁，允许其他人使用）。

| 参数 | 类型 | 说明 |
|------|------|------|
| name | `string` | 资源名称 |

**返回值**: `Promise<TResult<void>>`

---

### requireResource()

抢占/获取资源（当前持有者数量达到 limit 时失败），成功后其他用户再请求会被拒绝。

| 参数 | 类型 | 说明 |
|------|------|------|
| name | `string` | 资源名称（如 'screen_share'、'mic'） |

**返回值**: `Promise<TResult<void>>`

---

### revokeClassMessage()

撤回群聊消息（老师/助教权限，按 IM 消息序列号撤回）。

与 `revokeMessage()` 的区别：此方法按 IM seq 撤回；`revokeMessage()` 按消息 ID 撤回自己的消息。
`revokeMessage()` uses message ID and only revokes the caller's own messages.

| 参数 | 类型 | 说明 |
|------|------|------|
| messageSeq | `number` | IM 消息序列号（Message.seq 字段） |

**返回值**: `Promise<TResult<void>>`

---

### setClassCustomData()

设置课堂自定义数据（存储在服务端，所有端可通过 state.classCustomData$ 读取）。

| 参数 | 类型 | 说明 |
|------|------|------|
| data | `object` | 任意可序列化 JSON 对象 |

**返回值**: `Promise<TResult<void>>`

---

### setEnableStage()

开启/关闭举手连麦功能（老师/助教权限），关闭后学生无法举手申请上台。

| 参数 | 类型 | 说明 |
|------|------|------|
| enable | `boolean` | true=开启举手功能 / enable hand-raise, false=关闭 / disable |

**返回值**: `Promise<TResult<void>>`

---

### setLayout()

切换课堂视图布局（老师/助教权限），所有端同步切换。

| 参数 | 类型 | 说明 |
|------|------|------|
| layout | [`ClassLayout`](/sdk/types/ClassLayout) | 布局类型 |

**返回值**: `Promise<TResult<void>>`

---

### setResourceLimit()

设置资源并发上限，用于排他性资源管理（如屏幕共享同一时刻只允许一人）。

配合 `requireResource()` / `releaseResource()` 实现分布式锁语义。

| 参数 | 类型 | 说明 |
|------|------|------|
| name | `string` | 资源名称标识 |
| limit | `number` | 最大可同时持有的数量 |

**返回值**: `Promise<TResult<void>>`

---

### setSilenceMode()

设置聊天禁言模式，控制课堂内学生的发言权限（老师/助教权限）。

| 参数 | 类型 | 说明 |
|------|------|------|
| mode | [`SilenceMode`](/sdk/types/SilenceMode) | 'muteAll'=全员禁言 / all muted |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
// 全员禁言 / Mute all students
await classroom.setSilenceMode('muteAll');
// 恢复自由发言 / Restore free chat
await classroom.setSilenceMode('freeChat');
// 仅允许私聊（学生不能发公屏消息）/ Only allow private messages
await classroom.setSilenceMode('privateOnly');
```

---

### setTranslate()

开启/关闭 IM 消息自动翻译功能，开启后收到的消息会自动附带目标语言的翻译结果。

| 参数 | 类型 | 说明 |
|------|------|------|
| state | `0 \| 1` | 0=关闭自动翻译 / disable, 1=开启自动翻译 / enable |
| lang | `string` | 目标语言代码（如 'zh'、'en'、'ja'） |

**返回值**: `Promise<TResult<void>>`

---

### startClass()

开始上课（老师/助教权限）。课堂状态变为 `started`，所有端同步收到 TEvent.CLASS_START。

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
const result = await classroom.startClass();
if (result.ok) {
  // 课堂已开始，UI 可切换到上课状态
  // Class started — switch UI to in-class mode
}
```

---

### stopTask()

停止课堂业务任务（老师权限），停止后学生端不再展示该任务。

| 参数 | 类型 | 说明 |
|------|------|------|
| taskId | `string` | 任务 ID |

**返回值**: `Promise<TResult<void>>`

---

### submitClassRate()

提交课后评价（1~5 分 + 评价文字，课堂结束后调用）。

| 参数 | 类型 | 说明 |
|------|------|------|
| param | [`SubmitRateParam`](/sdk/types/SubmitRateParam) | 评价参数（分数 + 评价内容） |

**返回值**: `Promise<TResult<void>>`

---

### translate()

手动翻译单条 IM 消息（用于未开启自动翻译时，用户点击某条消息进行即时翻译）。

| 参数 | 类型 | 说明 |
|------|------|------|
| from | `string` | 发送者 userId |
| seq | `number` | 消息的 IM 序列号 |
| message | `string` | 消息原文内容 |
| lang | `string` | 目标语言代码 |

**返回值**: `Promise<TResult<void>>`

---

### updateTask()

创建或更新课堂业务任务（答题器/计时器等，老师权限）。

更新后 `state.taskList$` 自动同步，并触发 `TEvent.TASK_UPDATED`。

| 参数 | 类型 | 说明 |
|------|------|------|
| param | [`UpdateTaskParam`](/sdk/types/UpdateTaskParam) | 任务参数（类型、内容、配置等） |

**返回值**: `Promise<TResult<TaskInfo>>`

---