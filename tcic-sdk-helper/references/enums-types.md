<!--
  @generated from docs/.generated/sdk/groups/enums-types.md
  @sdk-version 2.0.0-alpha.1
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
## 枚举

| 枚举名 | 说明 |
|--------|------|
| [`AskStageStatus`](/sdk/types/AskStageStatus) | 申请上台状态枚举。 |
| [`BoardErrorCode`](/sdk/types/BoardErrorCode) | 白板错误码（非连续值） |
| [`BoardFitMode`](/sdk/types/BoardFitMode) | 白板内容适配模式 |
| [`BoardStatus`](/sdk/types/BoardStatus) | 白板状态枚举。 |
| [`BoardToolType`](/sdk/types/BoardToolType) | 白板工具类型 |
| [`CoursewarePermission`](/sdk/types/CoursewarePermission) | 课件权限 |
| [`DeviceStatus`](/sdk/types/DeviceStatus) | 设备状态枚举。 |
| [`DeviceType`](/sdk/types/DeviceType) | 设备类型枚举（Camera |
| [`JoinProgress`](/sdk/types/JoinProgress) | 进房流程阶段枚举。 |
| [`JoinType`](/sdk/types/JoinType) | 进房类型枚举（CDN |
| [`KickOutReason`](/sdk/types/KickOutReason) | 踢出原因枚举。 |
| [`LiveStreamType`](/sdk/types/LiveStreamType) | 快直播流类型（对齐老项目 business/tbusiness_member.ts:281-284） |
| [`MemberActionType`](/sdk/types/MemberActionType) | Member action types (对齐老项目 tbusiness_member.ts:36-54) |
| [`NetworkModule`](/sdk/types/NetworkModule) | 网络监控模块标识枚举。 |
| [`NetworkQualityLevel`](/sdk/types/NetworkQualityLevel) | 网络质量等级枚举（0-5，数值越低越好）。 |
| [`NetworkSeverity`](/sdk/types/NetworkSeverity) | 网络严重性等级枚举。 |
| [`PackageType`](/sdk/types/PackageType) | 套餐类型枚举。 |
| [`QuestionType`](/sdk/types/QuestionType) | 答题器题目类型（对齐后端 question_type 字段） |
| [`QuizStatus`](/sdk/types/QuizStatus) | 答题器状态（字符串枚举，对齐 VodPlayStatus 等项目内状态类型） |
| [`RtcEvent`](/sdk/types/RtcEvent) | RTC 适配器内部事件枚举。 |
| [`StreamType`](/sdk/types/StreamType) | 流类型枚举（Camera 摄像头 |
| [`TI18nNamespace`](/sdk/types/TI18nNamespace) | 词条命名空间枚举。 |
| [`TranscodeState`](/sdk/types/TranscodeState) | 转码状态 |
| [`TranscodeType`](/sdk/types/TranscodeType) | 转码类型 |
| [`TranscriptionStatus`](/sdk/types/TranscriptionStatus) | 字幕转写任务状态（对齐后端 describeSubtitleTranscriptionTask 返回值）。 |
| [`UploadTrackStatus`](/sdk/types/UploadTrackStatus) | 上传跟踪状态枚举 |

## 接口

| 接口名 | 说明 |
|--------|------|
| [`AddOnlineCoursewareParam`](/sdk/types/AddOnlineCoursewareParam) | 添加在线 H5 课件参数 |
| [`BatchGetCoursewareInfoResult`](/sdk/types/BatchGetCoursewareInfoResult) | 批量获取课件信息结果 |
| [`BoardConfig`](/sdk/types/BoardConfig) | 白板配置。 |
| [`BoardInitParams`](/sdk/types/BoardInitParams) | 白板初始化参数 |
| [`BoardResourceConfig`](/sdk/types/BoardResourceConfig) | 白板资源配置接口，所有字段可选，缺省时使用 DEFAULT_BOARD_RESOURCES |
| [`BoardStyleConfig`](/sdk/types/BoardStyleConfig) | 白板样式配置。 |
| [`BoardSyncData`](/sdk/types/BoardSyncData) | 白板信令数据（TEduBoard TEB_SYNCDATA 事件的回调载荷）。 |
| [`BoardTranscodeResult`](/sdk/types/BoardTranscodeResult) | 白板转码结果 |
| [`ClassInfo`](/sdk/types/ClassInfo) | 课堂完整信息。 |
| [`ClassroomBehavior`](/sdk/types/ClassroomBehavior) | SDK 内部行为开关。 |
| [`ClassroomConfig`](/sdk/types/ClassroomConfig) | SDK 构造参数。 |
| [`ClassroomEvents`](/sdk/types/ClassroomEvents) | 课堂事件类型图谱。 |
| [`ClassTask`](/sdk/types/ClassTask) | 课堂白板任务。 |
| [`COSTokenResult`](/sdk/types/COSTokenResult) | COS 上传凭证 |
| [`CoursewareInfo`](/sdk/types/CoursewareInfo) | 课件完整信息 |
| [`CreateDocumentResult`](/sdk/types/CreateDocumentResult) | 创建文档记录结果 |
| [`CustomMessageContent`](/sdk/types/CustomMessageContent) | 自定义消息内容（Message.type === 'custom' 时用 JSON.parse(content) 获取） |
| [`DeviceInfo`](/sdk/types/DeviceInfo) | 设备信息。 |
| [`DocUploadProgressPayload`](/sdk/types/DocUploadProgressPayload) | 上传进度事件 payload（DOC_UPLOAD_PROGRESS） |
| [`EnvironmentCheckResult`](/sdk/types/EnvironmentCheckResult) | 环境检测结果。 |
| [`FileMessageContent`](/sdk/types/FileMessageContent) | 文件消息内容（Message.type === 'file' 时用 JSON.parse(content) 获取） |
| [`GetCoursewareListParam`](/sdk/types/GetCoursewareListParam) | 获取课件列表参数 |
| [`GetCoursewareListResult`](/sdk/types/GetCoursewareListResult) | 获取课件列表结果 |
| [`GetTaskListResult`](/sdk/types/GetTaskListResult) | getTasks 接口返回结果 |
| [`GlobalNetworkStatus`](/sdk/types/GlobalNetworkStatus) | 全局网络状态聚合。 |
| [`ImgMessageContent`](/sdk/types/ImgMessageContent) | 图片消息内容（Message.type === 'image' 时用 JSON.parse(content) 获取） |
| [`JoinParams`](/sdk/types/JoinParams) | 进房参数。 |
| [`LiveStreamInfo`](/sdk/types/LiveStreamInfo) | 快直播流信息（严格 3 字段，对齐老项目 TStreamInfo，business/tbusiness_member.ts:289-311）。 |
| [`MarqueeConfig`](/sdk/types/MarqueeConfig) | 跑马灯配置。 |
| [`MarqueeParam`](/sdk/types/MarqueeParam) | 跑马灯参数。 |
| [`MemberActionParam`](/sdk/types/MemberActionParam) | Member action parameters |
| [`MemberInfo`](/sdk/types/MemberInfo) | 成员信息（含权限字段）。 |
| [`Message`](/sdk/types/Message) | IM 聊天消息。 |
| [`ModuleNetworkStatus`](/sdk/types/ModuleNetworkStatus) | 模块网络状态。 |
| [`MouseToolBehavior`](/sdk/types/MouseToolBehavior) | 鼠标工具行为配置 |
| [`MusicPlayParam`](/sdk/types/MusicPlayParam) | 背景音乐播放参数 |
| [`NetworkQuality`](/sdk/types/NetworkQuality) | 网络质量信息。 |
| [`PackageFeatureConfig`](/sdk/types/PackageFeatureConfig) | 套餐功能配置。 |
| [`QuizAnswer`](/sdk/types/QuizAnswer) | 单条答题记录 |
| [`QuizStat`](/sdk/types/QuizStat) | 答题统计结果 |
| [`ReadonlySignal`](/sdk/types/ReadonlySignal) | 只读响应式信号接口。 |
| [`RoleCapabilities`](/sdk/types/RoleCapabilities) | 角色能力配置。 |
| [`SchoolCustomContent`](/sdk/types/SchoolCustomContent) | 学校自定义内容。 |
| [`SchoolInfo`](/sdk/types/SchoolInfo) | 学校信息。 |
| [`SimpleCoursewareInfo`](/sdk/types/SimpleCoursewareInfo) | 课件精简信息 |
| [`StageLoopParams`](/sdk/types/StageLoopParams) | Stage loop parameters |
| [`StartQuizParam`](/sdk/types/StartQuizParam) | 发起答题参数 |
| [`SubmitRateParam`](/sdk/types/SubmitRateParam) | 提交课后评价的参数 |
| [`SubtitleData`](/sdk/types/SubtitleData) | 字幕数据。 |
| [`TaskInfo`](/sdk/types/TaskInfo) | 课堂业务任务信息。 |
| [`TAvatarParam`](/sdk/types/TAvatarParam) | 虚拟形象参数。 |
| [`TBeautyParam`](/sdk/types/TBeautyParam) | 美颜参数。 |
| [`TDeviceInfo`](/sdk/types/TDeviceInfo) | 设备信息（TRTC 格式）。 |
| [`TErrorPayload`](/sdk/types/TErrorPayload) | 统一错误事件 payload（TEvent.ERROR） |
| [`TranslateConfig`](/sdk/types/TranslateConfig) | IM 消息翻译功能配置 |
| [`TranslateMsgPayload`](/sdk/types/TranslateMsgPayload) | 翻译消息事件 payload（translateMsg 事件携带） |
| [`TRemoteAVInfo`](/sdk/types/TRemoteAVInfo) | 远端音视频信息。 |
| [`TResultFail`](/sdk/types/TResultFail) | 失败结果（ok=false, code+message+detail）。 |
| [`TResultOk`](/sdk/types/TResultOk) | 成功结果（ok=true, data=T）。 |
| [`TVideoEncoderParam`](/sdk/types/TVideoEncoderParam) | 视频编码参数。 |
| [`TVirtualBackgroundParam`](/sdk/types/TVirtualBackgroundParam) | 虚拟背景参数。 |
| [`TWarnPayload`](/sdk/types/TWarnPayload) | 统一警告事件 payload（TEvent.WARN） |
| [`UpdateTaskParam`](/sdk/types/UpdateTaskParam) | 创建或更新课堂任务的参数（答题器/计时器等） |
| [`UploadCoursewareParam`](/sdk/types/UploadCoursewareParam) | 上传课件参数 |
| [`UploadCoursewareResult`](/sdk/types/UploadCoursewareResult) | uploadCourseware 成功后的返回数据 |
| [`UploadDocumentResult`](/sdk/types/UploadDocumentResult) | COS 上传文件结果= |
| [`UploadTrackInfo`](/sdk/types/UploadTrackInfo) | 上传文件跟踪状态 |
| [`ViewBinding`](/sdk/types/ViewBinding) | 远端视频绑定句柄（不透明对象）。 |
| [`VodPlayParam`](/sdk/types/VodPlayParam) | VOD 播放参数 |
| [`WatermarkConfig`](/sdk/types/WatermarkConfig) | 水印配置。 |
| [`WatermarkPosition`](/sdk/types/WatermarkPosition) | 水印位置。 |
| [`WatermarkTextStyle`](/sdk/types/WatermarkTextStyle) | 水印文字样式。 |
| [`WritableSignal`](/sdk/types/WritableSignal) | 可读写响应式信号接口。 |

## 类型别名

| 类型名 | 说明 |
|--------|------|
| [`ClassLayout`](/sdk/types/ClassLayout) | 课堂布局类型（后端值，通过 setLayout API 同步全端）。 |
| [`ClassroomEventPayload`](/sdk/types/ClassroomEventPayload) | 提取某个事件回调的 payload 类型。 |
| [`ClassStatus`](/sdk/types/ClassStatus) | 课堂状态。 |
| [`Listener`](/sdk/types/Listener) | 信号订阅回调函数类型。 |
| [`MessageFilterType`](/sdk/types/MessageFilterType) | 消息过滤类型。 |
| [`MessageType`](/sdk/types/MessageType) | 消息类型。 |
| [`MusicPlayStatus`](/sdk/types/MusicPlayStatus) | 背景音乐播放状态。 |
| [`Platform`](/sdk/types/Platform) | 平台类型。 |
| [`Role`](/sdk/types/Role) | 课堂角色。 |
| [`ScreenShareStatus`](/sdk/types/ScreenShareStatus) | 屏幕共享状态。 |
| [`ScreenState`](/sdk/types/ScreenState) | 屏幕共享状态。 |
| [`SilenceMode`](/sdk/types/SilenceMode) | 聊天禁言模式。 |
| [`StageStatus`](/sdk/types/StageStatus) | 上台状态。 |
| [`TErrorModule`](/sdk/types/TErrorModule) | 错误/警告事件的来源模块标识。 |
| [`TEventName`](/sdk/types/TEventName) | 事件名类型 — ClassroomEvents 的所有 key 联合类型 |
| [`TI18nMessages`](/sdk/types/TI18nMessages) | 扁平词条表：key → 本地化文案 |
| [`TResult`](/sdk/types/TResult) | SDK 统一方法返回值（成功 TResultOk 或失败 TResultFail）。 |
| [`TResultCode`](/sdk/types/TResultCode) | 统一错误码常量（分段设计：1xxx 框架、10xxx API、20xxx RTC、30xxx IM、40xxx 白板）。 |
| [`Unsubscribe`](/sdk/types/Unsubscribe) | 取消订阅函数类型。 |
| [`UploadProgressCallback`](/sdk/types/UploadProgressCallback) | 上传进度回调：(已上传字节, 总字节, 速度 bytes/s, 百分比 0~1) |
| [`UploadReadyCallback`](/sdk/types/UploadReadyCallback) | COS 上传就绪回调 — 在文件开始传输前触发，携带 taskId。 |
| [`VodPlayStatus`](/sdk/types/VodPlayStatus) | 视频点播播放状态。 |

## 工具函数与常量

| 名称 | 说明 |
|------|------|
| [`BOARD_EXT`](/sdk/types/BOARD_EXT) | 白板信令扩展标识 |
| [`detectSystemLocale`](/sdk/types/detectSystemLocale) | 从浏览器 |
| [`getTResultDomain`](/sdk/types/getTResultDomain) | 根据错误码获取所属模块域名。 |
| [`isTResultCode`](/sdk/types/isTResultCode) | 检查结果的错误码是否匹配。 |
| [`SDK_VERSION`](/sdk/types/SDK_VERSION) | @tencent-classroom/sdk — 常量定义 |
| [`SUPPORTED_LOCALES`](/sdk/types/SUPPORTED_LOCALES) | SDK 内置支持的语言代码集合（与 locales/ 目录保持同步）。 |
| [`TEvent`](/sdk/types/TEvent) | 事件名常量。 |
| [`tfail`](/sdk/types/tfail) | 创建失败结果。 |
| [`tfromError`](/sdk/types/tfromError) | 从 catch 块的 error 创建失败结果。 |
| [`tok`](/sdk/types/tok) | 创建成功结果。 |