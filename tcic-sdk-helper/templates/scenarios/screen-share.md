# 屏幕共享

## 开启屏幕共享（老师/助教/台上学生）

```typescript
import { TencentClassroom, TEvent } from '@tencent-classroom/sdk';

const classroom = TencentClassroom.instance;

// 开启屏幕共享
const result = await classroom.startScreenShare();
if (!result.ok) {
  console.warn('屏幕共享失败:', result.message);
  // 常见原因：用户取消了浏览器的屏幕选择弹窗
}

// 停止屏幕共享
await classroom.stopScreenShare();
```

## 监听屏幕共享状态

```typescript
// 监听共享状态变化
classroom.state.screenShareStatus$.subscribe((status) => {
  // 'idle' — 无人共享
  // 'sharing' — 自己正在共享
  // 'receiving' — 接收他人共享
  updateScreenShareUI(status);
});
```

## 渲染远端屏幕共享流

```typescript
import { StreamType } from '@tencent-classroom/sdk';
import type { ViewBinding } from '@tencent-classroom/sdk';

let screenBinding: ViewBinding | null = null;

classroom.state.screenShareStatus$.subscribe((status) => {
  if (status === 'receiving') {
    // 有人在共享屏幕
    const screenUserId = classroom.state.screenShareUserId$.get();
    if (screenUserId && !screenBinding) {
      const screenDom = document.getElementById('screen-share-container')!;
      screenBinding = classroom.bindRemoteView(
        screenUserId,
        screenDom,
        StreamType.Screen, // 屏幕共享流
      );
    }
  } else {
    // 共享结束，解绑
    if (screenBinding) {
      classroom.unbindRemoteView(screenBinding);
      screenBinding = null;
    }
  }
});
```

## 权限说明

- 老师/助教：随时可共享
- 学生：必须在台上（stageStatus$ === 'active'）且有屏幕共享权限（screenSharePermission$ > 0）
- SDK 内置权限前置检查，无权限时返回 NO_PERMISSION 错误

## 清理

```typescript
function cleanupScreenShare() {
  if (screenBinding) {
    classroom.unbindRemoteView(screenBinding);
    screenBinding = null;
  }
}
```
