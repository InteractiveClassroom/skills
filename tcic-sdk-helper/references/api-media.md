<!--
  @generated from docs/.generated/sdk/groups/media.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
### networkLevel

当前网络质量等级（实时读取，0-5，数值越小越好）。

0 = 未知 / unknown, 1 = 极佳 / excellent, 5 = 极差 / very bad

---

### bindRemoteView()

绑定远端流到 DOM 元素（远端流渲染的**唯一入口**）。

绑定一次即可持续渲染，SDK 会自动处理：远端用户开关摄像头/麦克风、网络降级切流等。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 远端用户 ID |
| dom | `HTMLElement` | 渲染目标 DOM 元素 |
| streamType? | [`StreamType`](/sdk/types/StreamType) = `StreamType.Camera` | 流类型（默认 Camera） |

**返回值**: [`ViewBinding`](/sdk/types/ViewBinding)

**示例**:

```ts
const camBinding  = classroom.bindRemoteView('teacher_001', videoDom, StreamType.Camera);
const screenBinding = classroom.bindRemoteView('teacher_001', screenDom, StreamType.Screen);

// 组件卸载时解绑 / Unbind on component unmount
classroom.unbindRemoteView(camBinding);
classroom.unbindRemoteView(screenBinding);
```

---

### enableVolumeEvaluation()

开启/关闭本地音量回调，可用于驱动音量动画 UI。

| 参数 | 类型 | 说明 |
|------|------|------|
| interval | `number` | 回调间隔（ms）；传 0 关闭 |

**返回值**: `void`

**示例**:

```ts
classroom.enableVolumeEvaluation(200); // 每 200ms 回调一次 / callback every 200ms
classroom.on(TEvent.LOCAL_AUDIO_STATS, (stats) => updateVolumeBar(stats));
```

---

### muteAllRemoteAudio()

全局静音/取消静音所有远端音频（本地静音，不影响其他人）。

| 参数 | 类型 | 说明 |
|------|------|------|
| mute | `boolean` | true=静音 / true=mute, false=取消静音 / false=unmute |

**返回值**: `void`

---

### muteRemoteAudio()

静音/取消静音指定远端用户音频（本地静音，不影响其他人）。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 目标用户 ID |
| mute | `boolean` | true=静音 / mute, false=取消静音 / unmute |

**返回值**: `void`

---

### setAvatar()

设置虚拟形象 webAR。

| 参数 | 类型 | 说明 |
|------|------|------|
| params | [`TAvatarParam`](/sdk/types/TAvatarParam) | 虚拟形象参数 |

**返回值**: `Promise<TResult<void>>`

---

### setBeautyParam()

设置美颜参数。

| 参数 | 类型 | 说明 |
|------|------|------|
| params | `Partial<TBeautyParam>` | 美颜参数（Partial，未指定字段默认 0） |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
await classroom.setBeautyParam({ whiten: 30, lift: 20, eye: 20 });
```

---

### setVirtualBackground()

设置虚拟背景。

| 参数 | 类型 | 说明 |
|------|------|------|
| params | [`TVirtualBackgroundParam`](/sdk/types/TVirtualBackgroundParam) | 虚拟背景参数 |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
await classroom.setVirtualBackground({ type: 'blur' });
await classroom.setVirtualBackground({ type: 'image', imageUrl: 'https://...' });
await classroom.setVirtualBackground({ type: 'none' }); // 关闭 / disable
```

---

### startCamera()

开启摄像头，并将本地预览渲染到指定 DOM 元素。

调用后 SDK 自动采集视频并推流到远端，同时在指定容器中显示本地预览画面。

| 参数 | 类型 | 说明 |
|------|------|------|
| element | `HTMLElement` | 渲染本地预览的 DOM 容器 |
| deviceId? | `string` | 可选：指定摄像头设备 ID（不传则使用系统默认） |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
// 基础用法 / Basic usage
const result = await classroom.startCamera(document.getElementById('local-video')!);
if (!result.ok) toast.error(result.message);

// 使用指定摄像头 / Use a specific camera
const cams = await classroom.getCameraList();
if (cams.ok && cams.data.length > 0) {
  await classroom.startCamera(videoDom, cams.data[0].deviceId);
}
```

---

### startMicrophone()

开启麦克风，开始推送本地音频流。

调用后 SDK 自动采集音频并推流到远端，远端用户可立即听到本地声音。

| 参数 | 类型 | 说明 |
|------|------|------|
| deviceId? | `string` | 可选：指定麦克风设备 ID（不传则使用系统默认） |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
const result = await classroom.startMicrophone();
if (!result.ok) toast.error(result.message);

// 使用指定麦克风 / Use a specific microphone
const mics = await classroom.getMicrophoneList();
if (mics.ok && mics.data.length > 0) {
  await classroom.startMicrophone(mics.data[0].deviceId);
}
```

---

### startScreenShare()

开启屏幕共享（会触发浏览器原生选屏弹窗）。

同一时刻只能有一路屏幕共享；如果已在共享，需先调用 `stopScreenShare()`。

若传入 `element`，SDK 会将共享画面同时渲染到该容器中供本地预览。

| 参数 | 类型 | 说明 |
|------|------|------|
| element? | `HTMLElement` | 可选：在此 DOM 元素中渲染本地屏幕共享预览 |

**返回值**: `Promise<TResult<void>>`

**示例**:

```ts
// 基础用法 / Basic usage
const result = await classroom.startScreenShare();
if (!result.ok) toast.error(result.message);

// 带本地预览 / With local preview
const previewDom = document.getElementById('screen-preview')!;
await classroom.startScreenShare(previewDom);
```

---

### stopCamera()

关闭摄像头，停止本地视频推流。

**返回值**: `Promise<TResult<void>>`

---

### stopMicrophone()

关闭麦克风，停止本地音频推流。

**返回值**: `Promise<TResult<void>>`

---

### stopScreenShare()

停止屏幕共享。

**返回值**: `Promise<TResult<void>>`

---

### unbindRemoteView()

解绑远端流（停止渲染并释放订阅资源）。

| 参数 | 类型 | 说明 |
|------|------|------|
| binding | [`ViewBinding`](/sdk/types/ViewBinding) | `bindRemoteView()` 返回的 ViewBinding 句柄 |

**返回值**: `void`

---