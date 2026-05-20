<!--
  @generated from docs/.generated/sdk/groups/board.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->

## 目录

- [boardInitTime](#boardinittime)
- [boardReady](#boardready)
- [addBoardElement()](#addboardelement)
- [addBoardImagesFile()](#addboardimagesfile)
- [addBoardPage()](#addboardpage)
- [addBoardSignalForwardReceiver()](#addboardsignalforwardreceiver)
- [addBoardSyncData()](#addboardsyncdata)
- [addBoardTranscodeFile()](#addboardtranscodefile)
- [addBoardVideoFile()](#addboardvideofile)
- [addOnlineCourseware()](#addonlinecourseware)
- [batchGetDocumentInfo()](#batchgetdocumentinfo)
- [bindDocumentToClass()](#binddocumenttoclass)
- [boardPauseAudio()](#boardpauseaudio)
- [boardPlayAudio()](#boardplayaudio)
- [boardRefresh()](#boardrefresh)
- [boardShowVideoControl()](#boardshowvideocontrol)
- [boardSyncAndReload()](#boardsyncandreload)
- [cancelUploadCourseware()](#canceluploadcourseware)
- [clearBoard()](#clearboard)
- [deleteBoardFile()](#deleteboardfile)
- [deleteDocument()](#deletedocument)
- [destroyBoard()](#destroyboard)
- [enableBoardPermissionChecker()](#enableboardpermissionchecker)
- [getBoard()](#getboard)
- [getBoardCurrentBoard()](#getboardcurrentboard)
- [getBoardCurrentFile()](#getboardcurrentfile)
- [getBoardCurrentPage()](#getboardcurrentpage)
- [getBoardFileInfo()](#getboardfileinfo)
- [getBoardFileInfoList()](#getboardfileinfolist)
- [getBoardScale()](#getboardscale)
- [getBoardScroll()](#getboardscroll)
- [getBoardSignalForwardReceivers()](#getboardsignalforwardreceivers)
- [getBoardTotalPages()](#getboardtotalpages)
- [getClassCoursewares()](#getclasscoursewares)
- [getDocumentInfo()](#getdocumentinfo)
- [getSchoolCoursewares()](#getschoolcoursewares)
- [getUploadingFiles()](#getuploadingfiles)
- [getUploadTrack()](#getuploadtrack)
- [gotoBoard()](#gotoboard)
- [gotoBoardPage()](#gotoboardpage)
- [hasUploadingFiles()](#hasuploadingfiles)
- [initBoard()](#initboard)
- [isBoardAudioPlaying()](#isboardaudioplaying)
- [isBoardVideoPlaying()](#isboardvideoplaying)
- [isWebForbidDocType()](#iswebforbiddoctype)
- [loadCourseware()](#loadcourseware)
- [nextBoard()](#nextboard)
- [nextBoardPage()](#nextboardpage)
- [prevBoard()](#prevboard)
- [prevBoardPage()](#prevboardpage)
- [processDoc()](#processdoc)
- [redoBoard()](#redoboard)
- [saveBoardSnapshot()](#saveboardsnapshot)
- [setBoardBackgroundColor()](#setboardbackgroundcolor)
- [setBoardBackgroundImage()](#setboardbackgroundimage)
- [setBoardContentFitMode()](#setboardcontentfitmode)
- [setBoardDataSyncEnable()](#setboarddatasyncenable)
- [setBoardDrawEnable()](#setboarddrawenable)
- [setBoardPPTVideoSyncMaster()](#setboardpptvideosyncmaster)
- [setBoardScale()](#setboardscale)
- [setBoardSignalForwardReceivers()](#setboardsignalforwardreceivers)
- [setBoardSpeakerDevice()](#setboardspeakerdevice)
- [setBoardSpeakerDeviceForPPT()](#setboardspeakerdeviceforppt)
- [setBoardToolType()](#setboardtooltype)
- [setBrushColor()](#setbrushcolor)
- [setBrushThin()](#setbrushthin)
- [setCursorIcon()](#setcursoricon)
- [setHandwritingEnable()](#sethandwritingenable)
- [setMouseToolBehavior()](#setmousetoolbehavior)
- [setScaleAnchor()](#setscaleanchor)
- [setSystemCursorEnable()](#setsystemcursorenable)
- [setTextColor()](#settextcolor)
- [setTextSize()](#settextsize)
- [setTextStyle()](#settextstyle)
- [setToolTypeTitle()](#settooltypetitle)
- [switchBoardFile()](#switchboardfile)
- [unbindDocumentFromClass()](#unbinddocumentfromclass)
- [undoBoard()](#undoboard)
- [uploadCourseware()](#uploadcourseware)
- [validateUploadFile()](#validateuploadfile)

---
### boardInitTime

白板初始化耗时（ms）。

---

### boardReady

白板是否就绪。

---

### addBoardElement()

添加自定义元素（H5等）。

| 参数 | 类型 | 说明 |
|------|------|------|
| type | `number` | 元素类型 |
| url | `string` | 资源地址 |
| options? | `any` | 可选配置 |

**返回值**: `string`

---

### addBoardImagesFile()

添加图片文件。

| 参数 | 类型 | 说明 |
|------|------|------|
| urls | `string`[] | 图片 URL 列表 |
| title | `string` | 文件标题 |

**返回值**: `void`

---

### addBoardPage()

新增白板页。

**返回值**: `string`

---

### addBoardSignalForwardReceiver()

添加信令转发接收者。

| 参数 | 类型 | 说明 |
|------|------|------|
| userId | `string` | 接收者 userId |

**返回值**: `void`

---

### addBoardSyncData()

接收对端白板信令（由 CommandModule 调用，外部一般无需使用）。

| 参数 | 类型 | 说明 |
|------|------|------|
| data | [`BoardSyncData`](/sdk/types/BoardSyncData) | 同步数据 |

**返回值**: `void`

---

### addBoardTranscodeFile()

添加转码文件（课件），返回 fileId。

| 参数 | 类型 | 说明 |
|------|------|------|
| result | [`BoardTranscodeResult`](/sdk/types/BoardTranscodeResult) | 转码结果 |

**返回值**: `string`

---

### addBoardVideoFile()

添加视频文件。

| 参数 | 类型 | 说明 |
|------|------|------|
| url | `string` | 视频地址 |
| title | `string` | 文件标题 |

**返回值**: `void`

---

### addOnlineCourseware()

添加在线 H5 课件。

| 参数 | 类型 | 说明 |
|------|------|------|
| param | [`AddOnlineCoursewareParam`](/sdk/types/AddOnlineCoursewareParam) | H5 课件参数 |

**返回值**: `void`

---

### batchGetDocumentInfo()

批量获取课件简要信息（转码进度查询用）。

| 参数 | 类型 | 说明 |
|------|------|------|
| docIds | `string`[] | 课件 ID 列表 |

**返回值**: `Promise<TResult<BatchGetCoursewareInfoResult>>`

---

### bindDocumentToClass()

关联课件到当前课堂。

| 参数 | 类型 | 说明 |
|------|------|------|
| docId | `string` | 课件 ID |

**返回值**: `Promise<TResult<void>>`

---

### boardPauseAudio()

暂停白板内嵌音频。

| 参数 | 类型 | 说明 |
|------|------|------|
| elementId | `string` | 音频元素 ID |

**返回值**: `void`

---

### boardPlayAudio()

播放白板内嵌音频。

| 参数 | 类型 | 说明 |
|------|------|------|
| elementId | `string` | 音频元素 ID |

**返回值**: `void`

---

### boardRefresh()

刷新白板。

**返回值**: `void`

---

### boardShowVideoControl()

显示/隐藏视频控制条。

| 参数 | 类型 | 说明 |
|------|------|------|
| show | `boolean` | 是否显示 |

**返回值**: `void`

---

### boardSyncAndReload()

同步历史数据并刷新白板。

**返回值**: `void`

---

### cancelUploadCourseware()

取消 COS 上传任务。

| 参数 | 类型 | 说明 |
|------|------|------|
| taskId | `string` | onReady 回调中获得的 taskId |

**返回值**: `void`

---

### clearBoard()

清空当前页内容。

**返回值**: `void`

---

### deleteBoardFile()

删除文件。

| 参数 | 类型 | 说明 |
|------|------|------|
| fileId? | `string` | 文件 ID（不传则删除当前文件） |

**返回值**: `void`

---

### deleteDocument()

删除课件（仅老师/助教可操作）。

| 参数 | 类型 | 说明 |
|------|------|------|
| docId | `string` | 课件 ID |

**返回值**: `Promise<TResult<void>>`

---

### destroyBoard()

销毁白板实例（离房时自动调用）。

**返回值**: `void`

---

### enableBoardPermissionChecker()

启用权限检查器。

| 参数 | 类型 | 说明 |
|------|------|------|
| actions | `string`[] | 需要检查权限的操作列表 |
| operators | `string`[] | 允许操作的用户列表 |

**返回值**: `void`

---

### getBoard()

获取 Proxy 包装的 TEduBoard 原始实例（高级用法）。

**返回值**: `any`

---

### getBoardCurrentBoard()

获取当前白板 ID。

**返回值**: `string`

---

### getBoardCurrentFile()

获取当前文件 ID。

**返回值**: `string`

---

### getBoardCurrentPage()

获取当前页码。

**返回值**: `number`

---

### getBoardFileInfo()

获取指定文件信息。

| 参数 | 类型 | 说明 |
|------|------|------|
| fileId | `string` | 文件 ID |

**返回值**: `any`

---

### getBoardFileInfoList()

获取文件列表。

**返回值**: `any`[]

---

### getBoardScale()

获取当前缩放系数。

**返回值**: `number`

---

### getBoardScroll()

获取当前滚动位置。

**返回值**: `object`

---

### getBoardSignalForwardReceivers()

获取信令转发接收者列表。

**返回值**: `string`[]

---

### getBoardTotalPages()

获取总页数。

**返回值**: `number`

---

### getClassCoursewares()

获取当前课堂的课件列表。

进房后自动调用，外部可主动刷新。
返回的 CoursewareInfo 已包含运行时字段（forbid / type）。

| 参数 | 类型 | 说明 |
|------|------|------|
| param? |  |  |
| docIds? | `string`[] |  |
| keyword? | `string` |  |
| limit? | `number` |  |
| page? | `number` |  |

**返回值**: `Promise<TResult<GetCoursewareListResult>>`

---

### getDocumentInfo()

获取单个课件信息。

| 参数 | 类型 | 说明 |
|------|------|------|
| docId | `string` | 课件 ID |

**返回值**: `Promise<TResult<CoursewareInfo>>`

---

### getSchoolCoursewares()

获取当前学校的全部课件列表（课件库搜索/管理场景）。

| 参数 | 类型 | 说明 |
|------|------|------|
| param? |  |  |
| keyword? | `string` |  |
| limit? | `number` |  |
| owner? | `string` |  |
| page? | `number` |  |
| permission? | `number`[] |  |

**返回值**: `Promise<TResult<GetCoursewareListResult>>`

---

### getUploadingFiles()

获取所有正在上传/转码中的文件跟踪列表。

UIKit 层也可监听 DOC_UPLOAD_PROGRESS 事件获取实时更新。

**返回值**: `UploadTrackInfo[]`

---

### getUploadTrack()

根据 docId 获取上传跟踪信息。

| 参数 | 类型 | 说明 |
|------|------|------|
| docId | `string` | 课件 ID |

**返回值**: `UploadTrackInfo | undefined`

---

### gotoBoard()

跳转到指定白板页。

| 参数 | 类型 | 说明 |
|------|------|------|
| boardId | `string` | 白板页 ID |

**返回值**: `void`

---

### gotoBoardPage()

跳转到指定步骤页码。

| 参数 | 类型 | 说明 |
|------|------|------|
| page | `number` | 页码（0-based） |

**返回值**: `void`

---

### hasUploadingFiles()

是否有正在上传/转码中的文件。

**返回值**: `boolean`

---

### initBoard()

手动初始化白板（仅在构造时未配置 board.domId 时使用）。

通常无需调用：构造时传 `{ board: { domId: 'xxx' } }` 后进房时会自动初始化白板。

| 参数 | 类型 | 说明 |
|------|------|------|
| params | [`BoardInitParams`](/sdk/types/BoardInitParams) | 白板初始化参数 |

**返回值**: `Promise<TResult<void>>`

**示例**:

```typescript
// 延迟初始化白板（DOM 元素动态创建场景）
const result = await classroom.initBoard({ domId: 'whiteboard-container' });
if (!result.ok) { console.error('Board init failed:', result.message); }
```

---

### isBoardAudioPlaying()

白板文档音频是否播放中。

**返回值**: `boolean`

---

### isBoardVideoPlaying()

白板文档视频是否播放中。

**返回值**: `boolean`

---

### isWebForbidDocType()

判断是否为 Web 端不支持的音视频格式。

| 参数 | 类型 | 说明 |
|------|------|------|
| docType | `string` | 文档类型 |

**返回值**: `boolean`

---

### loadCourseware()

使用课件（加载到白板）。

根据课件类型自动分发：图片 / 视频 / 音频 / 转码文档 / H5。
不直接操作白板，通过 TEvent.DOC_LOAD_COURSEWARE 事件解耦。

| 参数 | 类型 | 说明 |
|------|------|------|
| docInfo | [`CoursewareInfo`](/sdk/types/CoursewareInfo) | 课件信息 |
| refresh? | `boolean = false` | 是否强制刷新（开课时重新加载同一课件） |

**返回值**: `void`

**示例**:

```typescript
const res = await classroom.getClassCoursewares();
if (res.ok && res.data.list.length > 0) {
  classroom.loadCourseware(res.data.list[0]);
}
```

---

### nextBoard()

下一页白板。

**返回值**: `void`

---

### nextBoardPage()

下一页（nextBoard 别名）。

**返回值**: `void`

---

### prevBoard()

上一页白板。

**返回值**: `void`

---

### prevBoardPage()

上一页（prevBoard 别名）。

**返回值**: `void`

---

### processDoc()

处理课件信息，填充运行时字段（forbid / type）。

外部获取到课件列表后，调用此方法处理每个 CoursewareInfo，
填充 UI 渲染所需的 forbid（Web 端是否禁用）和 type（图标类型）字段。
with UI-required fields: forbid (disabled on Web) and type (icon type).

| 参数 | 类型 | 说明 |
|------|------|------|
| docInfo | [`CoursewareInfo`](/sdk/types/CoursewareInfo) | 课件信息 |

**返回值**: [`CoursewareInfo`](/sdk/types/CoursewareInfo)

---

### redoBoard()

重做。

**返回值**: `void`

---

### saveBoardSnapshot()

保存白板截图（多端适配：Web / Electron / Native Mobile）。

| 参数 | 类型 | 说明 |
|------|------|------|
| snapId | `string` | 截图 ID |
| base64Data | `string` | 截图 base64 数据 |
| snapName? | `string` | 截图文件名 |
| sliceUnit? | `number` | 分片大小 |
| dialog? | `boolean` | 是否弹出保存对话框 |

**返回值**: `Promise<TResult<unknown>>`

---

### setBoardBackgroundColor()

设置白板背景色。

| 参数 | 类型 | 说明 |
|------|------|------|
| color | `string` | 背景色 |

**返回值**: `void`

---

### setBoardBackgroundImage()

设置白板背景图。

| 参数 | 类型 | 说明 |
|------|------|------|
| url | `string` | 图片地址 |
| mode? | [`BoardFitMode`](/sdk/types/BoardFitMode) | 适配模式 |

**返回值**: `void`

---

### setBoardContentFitMode()

设置内容适配模式。

| 参数 | 类型 | 说明 |
|------|------|------|
| mode | [`BoardFitMode`](/sdk/types/BoardFitMode) | 适配模式 |

**返回值**: `void`

---

### setBoardDataSyncEnable()

启用/禁用数据同步。

| 参数 | 类型 | 说明 |
|------|------|------|
| enable | `boolean` | 是否启用 |

**返回值**: `void`

---

### setBoardDrawEnable()

启用/禁用涂鸦。

| 参数 | 类型 | 说明 |
|------|------|------|
| enable | `boolean` | 是否启用 |

**返回值**: `void`

---

### setBoardPPTVideoSyncMaster()

设置 PPT 视频同步主控。

| 参数 | 类型 | 说明 |
|------|------|------|
| enable | `boolean` | 是否启用 |

**返回值**: `void`

---

### setBoardScale()

设置缩放系数。

| 参数 | 类型 | 说明 |
|------|------|------|
| scale | `number` | 缩放系数 |

**返回值**: `void`

---

### setBoardSignalForwardReceivers()

设置信令转发接收者列表。

| 参数 | 类型 | 说明 |
|------|------|------|
| userIds | `string`[] | 接收者 userId 列表 |

**返回值**: `void`

---

### setBoardSpeakerDevice()

设置白板扬声器设备。

| 参数 | 类型 | 说明 |
|------|------|------|
| deviceLabel | `string` | 设备标签 |

**返回值**: `void`

---

### setBoardSpeakerDeviceForPPT()

设置 PPT 音频扬声器设备。

| 参数 | 类型 | 说明 |
|------|------|------|
| deviceLabel | `string` | 设备标签 |

**返回值**: `void`

---

### setBoardToolType()

设置白板工具类型。

| 参数 | 类型 | 说明 |
|------|------|------|
| type | [`BoardToolType`](/sdk/types/BoardToolType) | 工具类型 |

**返回值**: `void`

---

### setBrushColor()

设置画笔颜色。

| 参数 | 类型 | 说明 |
|------|------|------|
| color | `string` | 颜色值（如 '#FF0000'） |

**返回值**: `void`

---

### setBrushThin()

设置画笔粗细。

| 参数 | 类型 | 说明 |
|------|------|------|
| thin | `number` | 粗细值 |

**返回值**: `void`

---

### setCursorIcon()

设置自定义光标图标。

| 参数 | 类型 | 说明 |
|------|------|------|
| toolType | [`BoardToolType`](/sdk/types/BoardToolType) | 工具类型 |
| icon |  |  |
| cursor | `string` |  |
| offsetX | `number` |  |
| offsetY | `number` |  |
| url | `string` |  |

**返回值**: `void`

---

### setHandwritingEnable()

启用/禁用笔锋效果。

| 参数 | 类型 | 说明 |
|------|------|------|
| enable | `boolean` | 是否启用 |

**返回值**: `void`

---

### setMouseToolBehavior()

设置鼠标工具行为。

| 参数 | 类型 | 说明 |
|------|------|------|
| behavior | [`MouseToolBehavior`](/sdk/types/MouseToolBehavior) | 鼠标行为模式 |

**返回值**: `void`

---

### setScaleAnchor()

设置缩放锚点。

| 参数 | 类型 | 说明 |
|------|------|------|
| x | `number` | 锚点 X 坐标 |
| y | `number` | 锚点 Y 坐标 |

**返回值**: `void`

---

### setSystemCursorEnable()

启用/禁用系统光标。

| 参数 | 类型 | 说明 |
|------|------|------|
| enable | `boolean` | 是否启用 |

**返回值**: `void`

---

### setTextColor()

设置文本颜色。

| 参数 | 类型 | 说明 |
|------|------|------|
| color | `string` | 颜色值 |

**返回值**: `void`

---

### setTextSize()

设置文本大小。

| 参数 | 类型 | 说明 |
|------|------|------|
| size | `number` | 字号 |

**返回值**: `void`

---

### setTextStyle()

设置文本样式。

| 参数 | 类型 | 说明 |
|------|------|------|
| style | `0 \| 1 \| 2 \| 3` | 0=常规 1=粗体 2=斜体 3=粗斜体 / 0=normal 1=bold 2=italic 3=bold-italic |

**返回值**: `void`

---

### setToolTypeTitle()

设置工具类型标题（显示操作者昵称）。

| 参数 | 类型 | 说明 |
|------|------|------|
| title | `string` | 标题文本 |
| config |  |  |
| color | `string` |  |
| displaySelf | `boolean` |  |
| position | `number` |  |
| size | `number` |  |
| style | `number` |  |
| toolType | [`BoardToolType`](/sdk/types/BoardToolType) | 工具类型 |

**返回值**: `void`

---

### switchBoardFile()

切换到指定文件。

| 参数 | 类型 | 说明 |
|------|------|------|
| fileId | `string` | 文件 ID |

**返回值**: `void`

---

### unbindDocumentFromClass()

取消关联课件。

| 参数 | 类型 | 说明 |
|------|------|------|
| docId | `string` | 课件 ID |

**返回值**: `Promise<TResult<void>>`

---

### undoBoard()

撤销。

**返回值**: `void`

---

### uploadCourseware()

上传课件到 COS 并创建文档记录（完整流程）。

进度通过 onReady / onProgress 回调通知（axios 风格）。
最终结果通过 Promise&lt;TResult&gt; 返回。

| 参数 | 类型 | 说明 |
|------|------|------|
| param | [`UploadCoursewareParam`](/sdk/types/UploadCoursewareParam) | 上传参数 |

**返回值**: `Promise<TResult<UploadCoursewareResult>>`

**示例**:

```typescript
const result = await classroom.uploadCourseware({
  file,
  schoolId: 100,
  permission: CoursewarePermission.Private,
  docType: 'pptx',
  onReady: (taskId) => { this.uploadTaskId = taskId; },
  onProgress: (loaded, total, speed, percent) => {
    this.progress = Math.round(percent * 100);
  },
});
if (!result.ok) { toast.error(result.message); return; }
console.log('上传成功，docId:', result.data.docId);
```

---

### validateUploadFile()

校验上传文件的格式和大小。

在触发文件选择框后、开始上传前调用，快速给出错误提示。
不需要网络请求，同步返回。

| 参数 | 类型 | 说明 |
|------|------|------|
| file | `File` | 待上传的文件 |

**返回值**: `TResult<void>`

---