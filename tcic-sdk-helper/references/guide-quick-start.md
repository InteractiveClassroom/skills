<!--
  @generated from docs/sdk/guide/quick-start.md
  @sdk-version 2.0.0-alpha.1
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->

## 目录

- [环境要求](#环境要求)
- [安装](#安装)
- [课堂生命周期概览](#课堂生命周期概览)
- [基本使用流程](#基本使用流程)
- [完整最小示例](#完整最小示例)
- [进阶：进房阶段详解（JoinProgress）](#进阶进房阶段详解joinprogress)
- [进阶：运行环境检测](#进阶运行环境检测)
- [进阶：状态订阅与事件监听](#进阶状态订阅与事件监听)
- [进阶：各角色使用流程](#进阶各角色使用流程)
- [进阶：平台检测](#进阶平台检测)
- [下一步](#下一步)

---
# 快速接入

本指南帮助你快速完成腾讯云实时互动-教育版无 UI SDK 的接入，实现创建实例、进房和离房的完整流程。

## 环境要求

- Node.js >= 16
- 支持 ES Module 的现代浏览器（Chrome 85+ / Edge 86+ / Safari 15+ / Firefox 80+）
- 若需音视频功能，浏览器必须支持 WebRTC

## 安装

### NPM（推荐）

```bash
pnpm add @tencent-classroom/sdk
# 或
npm install @tencent-classroom/sdk
```

### CDN / Script 标签引入

适用于不使用构建工具的项目，将 `{VERSION}` 替换为实际版本号（如 `2.0.0`）：

```html
<script src="https://unpkg.com/@tencent-classroom/sdk@{VERSION}/dist/umd/tencent-classroom-sdk.js"></script>
<script>
  const { TencentClassroom, TEvent, StreamType } = TencentClassroomSDK;
  // 其余用法与 NPM 方式完全相同
</script>
```

unpkg 是社区公共 CDN，加载速度受网络环境影响，**不建议在生产环境直接使用**。

推荐操作：
1. 下载 UMD 产物：`https://unpkg.com/@tencent-classroom/sdk@{VERSION}/dist/umd/tencent-classroom-sdk.js`
2. 将文件上传至你自己的 CDN 或静态资源服务
3. 在页面中引用自有 CDN 地址

这样可以获得更稳定的加载速度，并且完全不依赖第三方服务的可用性。

## 课堂生命周期概览

```mermaid
flowchart TD
    A["① new TencentClassroom()"] --> B["② .init()"]
    B --> C["③ .joinClass()"]
    C --> D{"④ 课堂互动阶段"}
    D --> G["⑤ .leaveClass()"]
    G --> H["⑥ .destroy()"]

    S1["老师调用 .startClass()"] -.-> D
    D -.-> S2["老师调用 .endClass()"]
```

## 基本使用流程

### Step 1：导入 SDK

```typescript
import {
  TencentClassroom,
  TEvent,
  StreamType,
  JoinProgress,
} from '@tencent-classroom/sdk';
```

### Step 2：创建实例

```typescript
const classroom = new TencentClassroom({
  language: 'zh-CN',            // UI 语言：zh-CN | zh-TW | en | ja | ko | vi | ar | id | es
  debug: true,                  // 开启调试日志
  board: {
    domId: 'board-container',   // 白板挂载容器 DOM ID
  },
  behavior: {
    autoLoadDefaultDocument: true,  // 进房后自动加载默认课件
  },
});
```

> **提示**：`new TencentClassroom()` 后即可通过 `TencentClassroom.instance` 在任意位置访问实例。

### Step 3：初始化引擎

```typescript
const initResult = await classroom.init();
if (!initResult.ok) {
  console.error('SDK 初始化失败:', initResult.message);
  return;
}
```

### Step 4：加入课堂

```typescript
const joinResult = await classroom.joinClass({
  classId: 123456,           // 课堂 ID（必填）
  userId: 'user_001',        // 用户 ID（必填）
  token: 'biz-token-xxx',    // 业务 token（必填，由服务端签发）
});

if (!joinResult.ok) {
  console.error('进房失败:', joinResult.message);
  return;
}
```

### Step 5：课堂互动（音视频 / 远端流）

```typescript
// 开启本地摄像头（传入渲染容器 DOM）
await classroom.startCamera(document.getElementById('local-video')!);

// 开启麦克风
await classroom.startMicrophone();

// 绑定远端用户摄像头流到 DOM
const binding = classroom.bindRemoteView(
  'teacher_001',
  document.getElementById('remote-video')!,
  StreamType.Camera,
);
```

### Step 6：离开课堂与销毁

```typescript
// 解绑远端流
classroom.unbindRemoteView(binding);

// 主动离开课堂
await classroom.leaveClass();

// 完全销毁实例（释放所有资源）
await classroom.destroy();
```

## 完整最小示例

```typescript
import { TencentClassroom, TEvent, StreamType } from '@tencent-classroom/sdk';

async function main() {
  // 1. 创建实例
  const classroom = new TencentClassroom({
    language: 'zh-CN',
    debug: true,
    board: { domId: 'board-container' },
  });

  // 2. 初始化
  const initResult = await classroom.init();
  if (!initResult.ok) return console.error(initResult.message);

  // 3. 监听关键事件（在进房前设置好）
  classroom.on(TEvent.KICK_OUT, ({ message }) => alert(message));

  // 4. 进房
  const joinResult = await classroom.joinClass({
    classId: 123456,
    userId: 'user_001',
    token: 'your-token',
  });
  if (!joinResult.ok) return console.error(joinResult.message);

  // 5. 开启本地音视频
  await classroom.startCamera(document.getElementById('local-video')!);
  await classroom.startMicrophone();

  // 6. 渲染远端流
  const binding = classroom.bindRemoteView(
    'teacher_001',
    document.getElementById('remote-video')!,
    StreamType.Camera,
  );

  // 7. 页面卸载时离房
  window.addEventListener('beforeunload', async () => {
    classroom.unbindRemoteView(binding);
    await classroom.leaveClass();
    await classroom.destroy();
  });
}

main();
```

## 进阶：进房阶段详解（JoinProgress）

进房时 SDK 内部按顺序执行 10 个阶段，可通过 `joinProgress$` 驱动 Loading UI：

```typescript
classroom.state.joinProgress$.subscribe((progress) => {
  updateLoadingUI(progress);
});
```

| 阶段 | 值 | 说明 |
|------|---|------|
| Idle | `idle` | 初始状态 |
| FetchingSchoolInfo | `fetchingSchoolInfo` | 获取学校信息（含套餐、水印配置） |
| FetchingClassInfo | `fetchingClassInfo` | 获取课堂详情（类型、配置、成员） |
| JoiningMember | `joiningMember` | 注册成员（member/join） |
| LoginIM | `loginIM` | 登录 IM 消息通道 |
| JoinIMGroup | `joinIMGroup` | 加入 IM 群组（信令+聊天） |
| JoinTRTC | `joinTRTC` | 加入 TRTC 房间（音视频通道） |
| InitBoard | `initBoard` | 初始化白板 |
| InitPermission | `initPermission` | 拉取权限列表 |
| FetchingHistory | `fetchingHistory` | 拉取历史消息 |
| Completed | `completed` | 进房完成 |

## 进阶：运行环境检测

`checkEnvironment()` 一次性校验课堂运行所需的全部核心能力。建议在 `init()` 之后、`joinClass()` 之前调用。

```typescript
const env = await classroom.checkEnvironment();
if (!env.ok) {
  alert(env.message);
  return;
}
if (!env.data.isSupported) {
  // 根据失败原因给出更精确的提示
  if (env.data.reasons?.includes('InsecureContext')) {
    alert('请使用 HTTPS 访问本页面');
  } else if (env.data.reasons?.includes('WebRTCUnsupported')) {
    alert('当前浏览器不支持音视频，请使用 Chrome 85+ 或 Edge 86+');
  } else if (env.data.reasons?.includes('NoMediaDevices')) {
    alert('当前环境缺少 mediaDevices 能力，无法采集音视频');
  } else {
    alert('当前环境不支持课堂运行');
  }
  return;
}

// env.data.checks 给出分项结果，便于排障
// { browser: true, secureContext: true, mediaDevices: true, webrtc: true }
```

## 进阶：状态订阅与事件监听

### 响应式状态

```typescript
// 订阅课堂状态
classroom.state.classStatus$.subscribe(status => {
  console.log('课堂状态:', status); // 'notStarted' | 'started' | 'ended' | 'expired'
});

// 监听被踢出
classroom.on(TEvent.KICK_OUT, ({ reason, message }) => {
  alert(message);
});

// 监听成员加入
classroom.on(TEvent.MEMBER_JOIN, (member) => {
  console.log('成员加入:', member.userId, member.nickName);
});
```

### 事件系统高级用法

```typescript
// on 返回取消函数
const off = classroom.on(TEvent.CLASS_START, () => console.log('课堂开始'));
off(); // 取消监听

// once — 一次性监听，触发后自动取消
classroom.once(TEvent.JOIN_CLASS, (classInfo) => {
  console.log('进房成功，课堂名：', classInfo.className);
});

// waitFor — Promise 风格，等待事件触发（只等一次）
const classInfo = await classroom.waitFor(TEvent.JOIN_CLASS);

// waitFor 带超时
try {
  await classroom.waitFor(TEvent.BOARD_READY, 10_000);
} catch {
  console.error('白板就绪等待超时');
}
```

## 进阶：各角色使用流程

### 老师（Teacher）

```mermaid
flowchart TD
    A["joinClass()<br/>加入课堂"] --> B["startCamera() + startMicrophone()<br/>自动上台，开启音视频"]
    B --> C["startClass()<br/>开始上课"]
    C --> D["课中管理"]
    D --> D1["setSilenceMode / muteAudioAll<br/>全员管理等操作"]
    D --> D2["memberAction / approveHandUp<br/>成员管理/上下台"]
    D --> E["endClass()<br/>结束上课"]
    E --> F["leaveClass() → destroy()<br/>离房并释放资源"]
```

### 学生（Student）

```mermaid
flowchart TD
    A["joinClass()<br/>加入课堂"] --> B["classStatus$.subscribe()<br/>等待老师开课"]
    B --> C["bindRemoteView(teacherId, dom)<br/>观看远端流"]
    C --> D["handUp()<br/>举手连麦"]
    D -->|"老师同意"| E["stageStatus$ = 'active'<br/>上台成功"]
    E --> F["startCamera() + startMicrophone()<br/>开启音视频"]
    F --> G["课堂互动中"]
    G --> H["on(TEvent.CLASS_END)<br/>监听下课"]
    H --> I["leaveClass() → destroy()<br/>离房并释放资源"]
```

### 助教（Assistant）

- 与老师拥有**相同的管理权限**
- 进房后**默认在台上**，可直接开启音视频
- 不建议默认调用 startCamera() + startMicrophone() 开启音视频
- 可执行所有成员管理操作（踢人、邀请上台等）

### 巡课（Supervisor）

- **只读模式**：可观看音视频、查看白板、浏览花名册
- 不可发送消息、不可操作成员
- **不出现在成员列表中**（对其他人不可见）

## 进阶：平台检测

通过 `classroom.platform` 获取运行环境信息：

```typescript
classroom.platform.isMobile     // 移动端（Native + Web）
classroom.platform.isDesktop    // 桌面端（Electron + Web 桌面）
classroom.platform.isElectron   // Electron 桌面应用
classroom.platform.isAndroid    // Android
classroom.platform.isIOS        // iOS
classroom.platform.isPad        // 平板（iPad / Android Tablet）
classroom.platform.isWeb        // 纯 Web 浏览器
classroom.platform.isNative     // 有 Bridge 注入（Electron / Android / iOS）
classroom.platform.supportTouch // 支持触摸屏

// 高层分类
classroom.platform.platform     // 'web' | 'electron' | 'android' | 'ios' | 'mobile-web' | 'server'

// 示例：根据平台决策
if (classroom.platform.isMobile) {
  // 使用移动端布局
} else {
  // 使用桌面端布局
}
```

## 下一步

- [音视频指南](/sdk/guide/audio-video) — 设备管理、远端流渲染、连麦上台
- [IM 聊天指南](/sdk/guide/im-chat) — 消息收发与管理
- [白板指南](/sdk/guide/whiteboard) — 白板与课件操作
- [国际化](/sdk/guide/i18n) — 多语言与词条覆盖
- [错误处理](/sdk/guide/error-handling) — TResult 模式详解
- [API 参考](/sdk/api/lifecycle) — 完整 API 文档