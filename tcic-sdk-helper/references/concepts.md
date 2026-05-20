# 产品概念与班型

## 基本概念

### 应用（schoolID）

- schoolID（应用 ID）是腾讯云实时互动-教育版后台区分不同应用的唯一标识
- 在控制台创建应用时自动生成，不同 schoolID 之间数据不互通
- SDK 中通过 `new TencentClassroom({ schoolId: 100 })` 传入

### 房间（ClassID）

- 一个房间 = 一个课堂，同一房间内用户可互相接收音视频
- ClassID（房间号）通过后台 CreateRoom API 产生，uint32 范围（300000000 - 400000000）
- 一个用户同一时间只能在一个房间内
- SDK 中通过 `classroom.joinClass({ classId: 123456 })` 传入

### 用户（UserID）

- UserID 是用户在 LCIC 应用中的唯一标识（27 位字符串）
- 通过后台 RegisterUser API 生成
- SDK 中通过 `classroom.joinClass({ userId: 'user_001' })` 传入

### Token

- 客户服务端调用腾讯云后台 LoginUser API 生成，有效期 7 天
- SDK 中通过 `classroom.joinClass({ token: 'xxx' })` 传入
- Token 过期时 SDK 会触发 `TEvent.KICK_OUT`（reason: byExpire）

---

## 获取接入参数

SDK 接入需要 `schoolId`、`classId`、`userId`、`token` 四个参数。前端开发者通常从自己的后端服务获取，后端通过腾讯云 API 生成。

### 获取流程

```
1. 在腾讯云控制台创建 LCIC 应用 → 获得 schoolId (SdkAppId)
2. 服务端调用 CreateRoom API → 获得 classId (RoomId)
3. 服务端调用 RegisterUser API → 获得 userId
4. 服务端调用 LoginUser API → 获得 token
5. 前端从服务端接口拿到 classId + userId + token → 传入 SDK
```

### 服务端 API 文档

**中文文档**（推荐国内开发者）：

| 步骤 | API | 文档链接 |
|------|-----|---------|
| 创建用户 | RegisterUser | https://cloud.tencent.com/document/product/1639/80935 |
| 用户登录 | LoginUser | https://cloud.tencent.com/document/product/1639/80938 |

**英文文档**（English docs）：

| Step | API | Documentation |
|------|-----|--------------|
| Register User | RegisterUser | https://www.tencentcloud.com/document/api/1168/52785 |
| User Login | LoginUser | https://www.tencentcloud.com/document/api/1168/52788 |

### 开发/调试阶段快速获取

如果只是开发调试，可以在腾讯云 LCIC 控制台手动创建房间和用户，直接从控制台复制参数。正式上线前再接入服务端 API。

### 代码示例

```typescript
// 前端从自己的后端接口获取接入参数
const { classId, userId, token } = await fetch('/api/get-class-token').then(r => r.json());

// 传入 SDK
const result = await classroom.joinClass({
  classId,
  userId,
  token,
  role: 'student',
  nickName: '小明',
});
```

---

## 角色体系

### 角色定义

| 角色 | 值 | 创建房间 | 成员列表可见 | 管理权限 | 音视频 |
|------|---|---------|------------|---------|--------|
| 老师 teacher | `'teacher'` | ✅ | ✅ | 完整 | 自动上台 |
| 助教 assistant | `'assistant'` | ✅ | ✅ | 与老师一致 | 默认在台上 |
| 学生 student | `'student'` | ❌ | ✅ | 无 | 需上台后开启 |
| 巡课 supervisor | `'supervisor'` | ❌ | ❌（不可见） | 只读 | 无 |

### 角色判断方式

- 老师：当前用户 userId === classInfo.teacherId
- 助教：当前用户 userId 在 classInfo.assistants 列表中
- 学生/巡课：进房时 role 参数指定，或后台创建课堂时配置

### 角色功能矩阵

| 功能 | 老师 | 助教 | 学生 | 巡课 |
|------|------|------|------|------|
| 上下课管理 | ✅ | ✅ | ❌ | ❌ |
| 音视频连麦 | ✅ | ✅ | ✅（需上台） | ❌ |
| 花名册/成员管理 | ✅ | ✅ | ❌ | ❌ |
| 课件上传/管理 | ✅ | ✅ | ❌ | ❌ |
| 白板/涂鸦 | ✅ | ✅ | ✅（需授权） | ❌ |
| 屏幕共享 | ✅ | ✅ | ✅（需上台） | ❌ |
| 聊天互动 | ✅ | ✅ | ✅ | ❌ |
| 教学工具（答题器等） | ✅ | ✅ | ❌ | ❌ |
| 设备检测 | ✅ | ✅ | ✅ | ❌ |
| 查看课堂信息 | ✅ | ✅ | ✅ | ✅ |

---

## 班型详解

### 技术判断方式

```typescript
import { RoomType } from '@tencent-classroom/sdk';

const info = classroom.classInfo;

// 判断班型
if (info?.roomType === RoomType.Big) {
  // 直播大班课
} else if (info?.roomType === RoomType.Small) {
  // 小班课 / 1v1 / 强互动大班课（都是 Small）
  if (info?.maxRtcMember === 1) {
    // 1v1 在线教学
  } else {
    // 互动小班课 或 强互动大班课
  }
} else if (info?.roomType === RoomType.RoundTable) {
  // 圆桌会议
}
```

### 产品名与代码映射

**关键认知**：产品叫"强互动大班课"，但代码里是 `RoomType.Small`！

| 产品名称 | RoomType | maxRtcMember | maxMember | 后台 CreateRoom 参数 |
|---------|----------|-------------|-----------|-------------------|
| 1v1 在线教学 | Small(0) | 1 | 2 | RoomType=0, MaxMicNumber=1 |
| 互动小班课 | Small(0) | 2-16 | ≤20 | RoomType=0, MaxMicNumber∈[2,16] |
| 强互动大班课 | Small(0) | 0-16 | ≤500 | RoomType=0, MaxMicNumber∈[0,16] |
| 直播大班课 | Big(1) | 0-1 | ≤100,000 | RoomType=1, MaxMicNumber∈[0,1] |
| 圆桌会议 | RoundTable(3) | ≤6 | ≤100,000 | （敬请期待） |
| 分组直播 | Group(4) | — | — | 特殊配置 |

### 各班型特征

#### 小班课（RoomType.Small）
- 全员走 RTC 实时音视频
- 所有成员可互相看到/听到
- 适用：K12、语言教学、素质教育

#### 直播大班课（RoomType.Big）
- 老师/台上成员走 RTC
- 台下学生走 Live 直播流观看
- 学生连麦上台后切换为 RTC
- 适用：公考培训、公开课、职业教育

#### 圆桌会议（RoomType.RoundTable）
- 主持人 + ≤6 嘉宾在台上互动
- 其余参与者 Live 观看
- 适用：研讨会、多人访谈

### 音视频渲染规则（对开发者透明）

开发者只需调用 `bindRemoteView(userId, dom, streamType)`，SDK 内部自动选择：

| 班型 | 观看对象 | SDK 内部渲染方式 |
|------|---------|---------------|
| 小班课 | 所有成员 | RTC 实时流 |
| 大班课 | 老师（自己在台上） | RTC 实时流 |
| 大班课 | 老师（自己未上台） | RTC 优先，弱网降级 Live |
| 大班课 | 其他台上成员（自己未上台） | Live 直播流 |

**开发者无需关心上述细节**，统一使用 `bindRemoteView` 即可。

---

## 关键 SDK 枚举

### RoomType — 班型
```typescript
enum RoomType {
  Small = 0,      // 小班课（含 1v1、互动小班、强互动大班课）
  Big = 1,        // 直播大班课
  OneVOne = 2,    // 1v1（部分老版本使用）
  RoundTable = 3, // 圆桌会议
  Group = 4,      // 分组直播
}
```

### AudienceType — 观众类型
```typescript
enum AudienceType {
  Unknown = 0,
  RTC = 1,  // 低延迟 RTC 观看
  CDN = 2,  // CDN 直播流观看
}
```

### ClassType — 已废弃
⚠️ 后台固定返回 `class_type=2`（United），新代码不应依赖此枚举，应改用 `RoomType` + `ClassSubType`。
