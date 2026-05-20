<!--
  @generated from docs/.generated/sdk/groups/member.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
### approveHandUp()

老师同意学生举手请求，邀请上台（等同 memberAction Stage_Up）。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 要邀请上台的学生 userId |

**返回值**: `Promise<any>`

---

### clearHandUpList()

清空全部举手列表（老师/助教权限）。

**返回值**: `Promise<TResult<void>>`

---

### deleteHandUpMembers()

从举手列表中移除指定成员。

| 参数 | 类型 | 说明 |
|------|------|------|
| userIds | `string`[] | 要移除的用户 ID 数组 |

**返回值**: `Promise<TResult<void>>`

---

### getAllCommand()

批量查询所有用户的上台邀请状态，返回当前所有待处理和已完成的邀请记录。

**返回值**: `Promise<TResult<any>>`

---

### getHandUpList()

分页获取当前举手列表，返回正在等待审批的学生。

| 参数 | 类型 | 说明 |
|------|------|------|
| page? | `number` | 页码（默认 1） |
| pageSize? | `number` | 每页条数（默认 20） |

**返回值**: `Promise<TResult<HandUpListResponse>>`

---

### getMemberInfo()

查询单个成员信息。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 目标用户 ID |
| forceRemote? | `boolean` | true=强制从服务端拉取；false=优先使用本地缓存（默认） |

**返回值**: `Promise<TResult<MemberInfo>>`

---

### getMemberList()

分页获取课堂成员列表（花名册），包括角色、在线状态、权限等信息。

| 参数 | 类型 | 说明 |
|------|------|------|
| page? | `number` | 页码，从 1 开始（默认 1） |
| pageSize? | `number` | 每页条数（默认 20） |

**返回值**: `Promise<TResult<MemberListResponse>>`

---

### getPermissionList()

主动拉取最新权限列表（进房后 SDK 会自动拉取一次，此方法用于强制刷新）。

**返回值**: `Promise<TResult<void>>`

---

### getUserCommand()

查询指定用户当前的上台邀请状态（是否已发送邀请、是否已接受/拒绝）。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 目标用户 ID |

**返回值**: `Promise<TResult<any>>`

---

### handUp()

学生举手，申请连麦上台发言。

**返回值**: `Promise<any>`

---

### handUpCancel()

学生取消举手，撤回上台申请。

**返回值**: `Promise<any>`

---

### lockStageLoop()

锁定/解锁循环上台轮换（锁定后暂停自动切换，当前学生持续在台上；解锁后恢复自动轮换）。

| 参数 | 类型 | 说明 |
|------|------|------|
| lock? | `boolean` | true=锁定暂停轮换（默认 true）/ true=lock and pause rotation (default true), false=解锁恢复 / false=unlock and resume |

**返回值**: `Promise<TResult<void>>`

---

### memberAction()

统一成员操作入口，支持上台/下台/禁言/踢出/授权等多种操作。

| 参数 | 类型 | 说明 |
|------|------|------|
| param | [`MemberActionParam`](/sdk/types/MemberActionParam) | 操作参数，包含 action 类型和目标 userId |

**返回值**: `Promise<any>`

**示例**:

```ts
// 邀请学生上台 / Invite a student to the stage
await classroom.memberAction({ userId: 'stu_001', action: MemberActionType.Stage_Up });

// 禁言学生 / Silence a student
await classroom.memberAction({ userId: 'stu_002', action: MemberActionType.Silence });

// 踢出学生 / Kick a student
await classroom.memberAction({ userId: 'stu_003', action: MemberActionType.Kick_Out });
```

---

### memberLike()

发送点赞，课堂总点赞计数通过 `state.likeCount$` 响应式更新。

**返回值**: `Promise<TResult<void>>`

---

### rejectHandUp()

老师拒绝学生举手（清除其举手状态）。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 要拒绝的学生 userId |

**返回值**: `Promise<any>`

---

### sendCommand()

向指定用户发送上台邀请命令，用于老师主动点名上台流程。

学生端通过订阅 `state.askStageStatus$` 接收邀请并决定是否同意。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 目标用户 ID |
| param? | `Record<string, unknown>` | 可选的附加参数（如指定开麦/开摄像头） |

**返回值**: `Promise<TResult<any>>`

**示例**:

```ts
// 老师邀请学生上台 / Teacher invites student to stage
await classroom.sendCommand('stu_001');

// 带附加参数 / With additional params
await classroom.sendCommand('stu_001', { autoMic: true, autoCamera: false });
```

---

### startStageLoop()

开启循环上台功能，让学生按配置自动轮流上台展示（老师/助教权限）。

开启后 SDK 会按照设定的时长自动轮换台上学生，直到调用 `stopStageLoop()` 或所有学生轮完。
until `stopStageLoop()` is called or all students have had their turn.

| 参数 | 类型 | 说明 |
|------|------|------|
| params | [`StageLoopParams`](/sdk/types/StageLoopParams) | 循环上台参数（每人时长/间隔/自动开麦/自动开摄像头等） |

**返回值**: `Promise<TResult<void>>`

---

### stopStageLoop()

停止循环上台，所有当前在台上的轮换学生将被自动下台。

**返回值**: `Promise<TResult<void>>`

---

### updateStageLoop()

热更新循环上台参数（无需先停止再重启，参数变更立即生效）。

| 参数 | 类型 | 说明 |
|------|------|------|
| params | [`StageLoopParams`](/sdk/types/StageLoopParams) | 新的循环上台参数 |

**返回值**: `Promise<TResult<void>>`

---