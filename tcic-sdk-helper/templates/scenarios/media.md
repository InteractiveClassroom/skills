# 本地音视频推流

## 开启摄像头 + 麦克风

```typescript
import { TencentClassroom } from '@tencent-classroom/sdk';

const classroom = TencentClassroom.instance;

// 开启摄像头（需要传入 DOM 容器作为本地预览）
const camResult = await classroom.startCamera(
  document.getElementById('local-video')!
);
if (!camResult.ok) {
  console.warn('摄像头开启失败:', camResult.message);
}

// 开启麦克风（无需 DOM）
const micResult = await classroom.startMicrophone();
if (!micResult.ok) {
  console.warn('麦克风开启失败:', micResult.message);
}
```

## 关闭音视频

```typescript
await classroom.stopCamera();
await classroom.stopMicrophone();
```

## 设备切换

```typescript
import { DeviceType } from '@tencent-classroom/sdk';

// 获取设备列表
const devices = await classroom.getDeviceList(DeviceType.Camera);
if (devices.ok) {
  const cameraList = devices.data;
  // 切换到指定设备
  await classroom.switchDevice(DeviceType.Camera, cameraList[1].deviceId);
}
```

## 权限前置条件

- 老师/助教：进房后即可直接调用（默认在台上）
- 学生：**必须上台后**才能调用，否则返回 `NO_PERMISSION(1010)` 错误

```typescript
// 学生端：等待上台成功后再开启音视频
classroom.state.stageStatus$.subscribe((status) => {
  if (status === 'active') {
    // 上台成功，可以开启音视频
    classroom.startCamera(localVideoDom);
    classroom.startMicrophone();
  } else {
    // 下台了，SDK 自动关闭推流，UI 层需隐藏本地预览
    hideLocalVideo();
  }
});
```

## 音量回调（用于音量动画）

```typescript
// 开启音量回调，每 200ms 触发一次
classroom.enableVolumeEvaluation(200);

// 监听音量变化
classroom.on(TEvent.AUDIO_VOLUME, (volumes) => {
  // volumes: Array<{ userId: string; volume: number }>
  updateVolumeUI(volumes);
});

// 关闭
classroom.enableVolumeEvaluation(0);
```
