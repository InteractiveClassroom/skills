# 远端流响应式绑定（stageList$ 驱动）

这是接入 SDK 最核心的模式——基于台上成员列表动态绑定/解绑远端视频流。

## 核心模式

```typescript
import { TencentClassroom, StreamType } from '@tencent-classroom/sdk';
import type { MemberInfo, ViewBinding } from '@tencent-classroom/sdk';

const classroom = TencentClassroom.instance;
const bindings = new Map<string, ViewBinding>();
const myUserId = classroom.state.userId$.get();

// 订阅台上成员列表变化 → 动态 bind/unbind
const unsubscribe = classroom.state.stageList$.subscribe(
  (stageMembers: MemberInfo[]) => {
    const currentIds = new Set(stageMembers.map(m => m.userId));

    // 1. unbind 已下台的成员
    for (const [userId, binding] of bindings) {
      if (!currentIds.has(userId)) {
        classroom.unbindRemoteView(binding);
        removeVideoDom(userId); // 你的 DOM 清理逻辑
        bindings.delete(userId);
      }
    }

    // 2. bind 新上台的成员（排除自己——自己用 startCamera 本地渲染）
    for (const member of stageMembers) {
      if (member.userId === myUserId) continue; // 自己不 bind
      if (bindings.has(member.userId)) continue; // 已经绑定的跳过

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
```

## 清理逻辑（离开页面/组件卸载时必须调用）

```typescript
function cleanupBindings() {
  for (const [, binding] of bindings) {
    classroom.unbindRemoteView(binding);
  }
  bindings.clear();
  unsubscribe(); // 取消 stageList$ 订阅
}
```

## 屏幕共享流（可选）

同一用户可能同时推摄像头 + 屏幕共享两路流：

```typescript
// 监听屏幕共享状态
let screenBinding: ViewBinding | null = null;

classroom.state.screenShareStatus$.subscribe((status) => {
  if (status === 'receiving') {
    // 有人在共享屏幕，获取共享者 userId
    const screenUserId = classroom.state.screenShareUserId$.get();
    if (screenUserId && !screenBinding) {
      const screenDom = createScreenDom();
      screenBinding = classroom.bindRemoteView(
        screenUserId,
        screenDom,
        StreamType.Screen,
      );
    }
  } else {
    // 共享结束，解绑
    if (screenBinding) {
      classroom.unbindRemoteView(screenBinding);
      screenBinding = null;
      removeScreenDom();
    }
  }
});
```

## 注意事项

- `bindRemoteView` 对所有班型统一，SDK 内部自动选择 RTC 或 Live
- 不要写死 userId 直接 bind，必须响应式跟随 stageList$
- 自己（myUserId）不需要 bindRemoteView，用 startCamera(dom) 渲染本地预览
- 组件卸载时务必调用 cleanupBindings()
