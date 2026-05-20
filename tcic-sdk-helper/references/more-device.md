<!--
  @generated from docs/.generated/sdk/groups/device.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
### getCameraList()

获取可用摄像头列表。

必须在 `init()` 之后调用，否则返回 `TResultCode.NOT_INITIALIZED`。

**返回值**: `Promise<TResult<TDeviceInfo[]>>`

---

### getCurrentDeviceId()

获取当前正在使用的设备 ID（同步）。

| 参数 | 类型 | 说明 |
|------|------|------|
| type | [`DeviceType`](/sdk/types/DeviceType) | 设备类型 |

**返回值**: `string | undefined`

---

### getMicrophoneList()

获取可用麦克风列表。

必须在 `init()` 之后调用。

**返回值**: `Promise<TResult<TDeviceInfo[]>>`

---

### getSpeakerList()

获取可用扬声器列表。

必须在 `init()` 之后调用。

**返回值**: `Promise<TResult<TDeviceInfo[]>>`

---

### refreshDeviceLists()

刷新所有设备列表（设备插拔后手动调用）。

**返回值**: `Promise<TResult<void>>`

---

### switchDevice()

切换正在使用的设备（支持推流中热切换，不会中断音视频流）。

| 参数 | 类型 | 说明 |
|------|------|------|
| type | [`DeviceType`](/sdk/types/DeviceType) | 设备类型（DeviceType.Camera |
| deviceId | `string` | 目标设备 ID |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
// 切换摄像头 / Switch camera
const cams = await classroom.getCameraList();
if (cams.ok) await classroom.switchDevice(DeviceType.Camera, cams.data[1].deviceId);

// 切换麦克风 / Switch microphone
const mics = await classroom.getMicrophoneList();
if (mics.ok) await classroom.switchDevice(DeviceType.Microphone, mics.data[0].deviceId);
```

---