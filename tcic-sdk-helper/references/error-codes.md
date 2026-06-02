<!--
  @generated from sdk/src/engine/Result.ts
  @sdk-version 2.0.0-alpha.1
  Do not edit manually.
-->

# 错误码速查（TResultCode）

所有 SDK 方法返回 `TResult<T>`，失败时 `result.code` 为以下枚举值之一。

## 错误码分段

| 范围 | 域 |
|------|-----|
| 1000-1999 | SDK 框架（初始化/生命周期） |
| 10000-19999 | API（网络请求） |
| 20000-29999 | RTC（音视频） |
| 30000-39999 | IM（消息） |
| 40000-49999 | Board（白板） |

## 完整错误码表

| 错误码 | 常量名 | 说明 |
|--------|--------|------|
| 0 | `TResultCode.SUCCESS` |  |
| 1000 | `TResultCode.UNKNOWN` |  |
| 1001 | `TResultCode.PARAM_ERROR` |  |
| 1002 | `TResultCode.TIMEOUT` |  |
| 1003 | `TResultCode.NOT_INITIALIZED` |  |
| 1004 | `TResultCode.ALREADY_INITIALIZED` |  |
| 1005 | `TResultCode.NOT_JOINED_CLASS` |  |
| 1006 | `TResultCode.ALREADY_JOINED_CLASS` |  |
| 1007 | `TResultCode.MODULE_NOT_FOUND` |  |
| 1008 | `TResultCode.MODULE_CIRCULAR_DEPENDENCY` |  |
| 1009 | `TResultCode.MODULE_INIT_FAILED` |  |
| 1010 | `TResultCode.NO_PERMISSION` |  |
| 1011 | `TResultCode.HEARTBEAT_FAILED` | 心跳连续失败超过阈值，网络可能已断开 |
| 1100 | `TResultCode.TRIAL_LIMIT_REACHED` | 试用课堂时长已到，课堂即将结束 |
| 1101 | `TResultCode.SUBTITLE_NOT_ACTIVE` | stopTranscription 调用时字幕转写未由本端启动 |
| 10001 | `TResultCode.API_NETWORK_ERROR` |  |
| 10002 | `TResultCode.API_REQUEST_FAILED` |  |
| 10003 | `TResultCode.API_REQUEST_TIMEOUT` |  |
| 10004 | `TResultCode.API_SERVER_ERROR` |  |
| 10101 | `TResultCode.API_AUTH_FAILED` |  |
| 10102 | `TResultCode.API_TOKEN_EXPIRED` |  |
| 10103 | `TResultCode.API_TOKEN_INVALID` |  |
| 10104 | `TResultCode.API_USER_NOT_FOUND` |  |
| 10201 | `TResultCode.API_CLASS_NOT_FOUND` |  |
| 10202 | `TResultCode.API_CLASS_ENDED` |  |
| 10203 | `TResultCode.API_CLASS_NOT_STARTED` |  |
| 10204 | `TResultCode.API_CLASS_FULL` |  |
| 10205 | `TResultCode.API_CLASS_PLATFORM_NOT_ALLOWED` |  |
| 10622 | `TResultCode.API_NOT_IN_CLASS` |  |
| 10624 | `TResultCode.API_KICKED_REJOINABLE` |  |
| 10625 | `TResultCode.API_KICKED_PERMANENT` |  |
| 20000 | `TResultCode.RTC_ERROR` |  |
| 20001 | `TResultCode.RTC_JOIN_FAILED` |  |
| 20002 | `TResultCode.RTC_LEAVE_FAILED` |  |
| 20003 | `TResultCode.RTC_PUBLISH_FAILED` |  |
| 20004 | `TResultCode.RTC_SWITCH_ROLE_FAILED` |  |
| 20101 | `TResultCode.RTC_CAMERA_OPEN_FAILED` |  |
| 20102 | `TResultCode.RTC_CAMERA_TESTING` |  |
| 20103 | `TResultCode.RTC_CAMERA_NO_ELEMENT` |  |
| 20104 | `TResultCode.RTC_CAMERA_NOT_FOUND` |  |
| 20105 | `TResultCode.RTC_CAMERA_NO_PERMISSION` |  |
| 20106 | `TResultCode.RTC_CAMERA_BUSY` |  |
| 20201 | `TResultCode.RTC_MIC_OPEN_FAILED` |  |
| 20202 | `TResultCode.RTC_MIC_NOT_FOUND` |  |
| 20203 | `TResultCode.RTC_MIC_NO_PERMISSION` |  |
| 20204 | `TResultCode.RTC_MIC_BUSY` |  |
| 20301 | `TResultCode.RTC_SCREEN_SHARE_FAILED` |  |
| 20302 | `TResultCode.RTC_SCREEN_SHARE_CANCELLED` |  |
| 20401 | `TResultCode.RTC_DEVICE_SWITCH_FAILED` |  |
| 20402 | `TResultCode.RTC_DEVICE_LIST_FAILED` |  |
| 30000 | `TResultCode.IM_ERROR` |  |
| 30001 | `TResultCode.IM_LOGIN_FAILED` |  |
| 30002 | `TResultCode.IM_JOIN_GROUP_FAILED` |  |
| 30003 | `TResultCode.IM_SEND_FAILED` |  |
| 30004 | `TResultCode.IM_KICKED` |  |
| 30005 | `TResultCode.IM_SIG_EXPIRED` |  |
| 30006 | `TResultCode.IM_DISCONNECTED` |  |
| 30007 | `TResultCode.IM_LOGIN_TIMEOUT` | IM 登录超时（进房流程中 IM SDK login 超时） |
| 30008 | `TResultCode.IM_NOT_READY` | IM 未就绪（尝试发消息时 IM SDK 尚未完成登录） |
| 30009 | `TResultCode.IM_FETCH_HISTORY_FAILED` | 历史消息拉取失败 |
| 30101 | `TResultCode.SIGNAL_SEND_FAILED` | 信令发送失败 |
| 30102 | `TResultCode.SIGNAL_TIMEOUT` |  |
| 40000 | `TResultCode.BOARD_ERROR` |  |
| 40001 | `TResultCode.BOARD_INIT_FAILED` |  |
| 40002 | `TResultCode.BOARD_LOAD_COURSEWARE_FAILED` |  |
| 40003 | `TResultCode.BOARD_NOT_READY` |  |
| 40101 | `TResultCode.COURSEWARE_UPLOAD_FAILED` |  |
| 40102 | `TResultCode.COURSEWARE_TRANSCODE_FAILED` |  |
| 40103 | `TResultCode.COURSEWARE_DELETE_FAILED` |  |
| 40200 | `TResultCode.DOC_ERROR` |  |
| 40201 | `TResultCode.DOC_FORMAT_FORBIDDEN` |  |
| 40202 | `TResultCode.DOC_UPLOAD_INCOMPLETE` |  |
| 40203 | `TResultCode.DOC_PAGE_LIMIT` |  |
| 40204 | `TResultCode.DOC_FILE_TYPE_UNSUPPORTED` |  |
| 40205 | `TResultCode.DOC_FILENAME_TOO_LONG` |  |
| 40206 | `TResultCode.DOC_AUDIO_SIZE_EXCEEDED` |  |
| 40207 | `TResultCode.DOC_VIDEO_SIZE_EXCEEDED` |  |
| 40208 | `TResultCode.DOC_FILE_SIZE_EXCEEDED` |  |
| 40209 | `TResultCode.DOC_PERMISSION_DENIED` |  |
| 40210 | `TResultCode.DOC_COS_TOKEN_FAILED` |  |
| 40211 | `TResultCode.DOC_COS_UPLOAD_FAILED` |  |
| 40212 | `TResultCode.DOC_LIST_FETCH_FAILED` |  |
| 40213 | `TResultCode.DOC_URL_INVALID` |  |
| 20500 | `TResultCode.LIVE_TCPLAYER_NOT_LOADED` | window.TCPlayer 未加载（web-app 应通过 <script> 引入 TCPlayer Lite） |
| 20501 | `TResultCode.LIVE_START_PLAY_FAILED` | 拉流启动失败（TCPlayer startPlay 异常） |
| 20502 | `TResultCode.LIVE_AUTOPLAY_BLOCKED` | 浏览器自动播放策略阻止 |
| 20503 | `TResultCode.LIVE_INVALID_DOM` | DOM 节点无效（null 或非 HTMLElement） |
| 20504 | `TResultCode.LIVE_INVALID_URL` | 拉流 URL 格式非法 |
| 50000 | `TResultCode.QUIZ_ERROR` | 答题器通用错误 |
| 50001 | `TResultCode.QUIZ_NOT_ACTIVE` | 没有进行中的答题（尝试操作时答题器未激活） |
| 50002 | `TResultCode.QUIZ_ALREADY_ACTIVE` | 答题器已在进行中（重复发起） |
| 50003 | `TResultCode.QUIZ_SEND_FAILED` | 答题器信令发送失败 |
| 51000 | `TResultCode.MEDIA_PLAY_ERROR` | 媒体播放通用错误 |
| 51001 | `TResultCode.MEDIA_PLAY_VOD_NOT_PLAYING` | 没有正在播放的视频（尝试暂停/恢复/停止时视频未在播放） |
| 51002 | `TResultCode.MEDIA_PLAY_MUSIC_NOT_PLAYING` | 没有正在播放的背景音乐 |
| 51003 | `TResultCode.MEDIA_PLAY_SEND_FAILED` | 媒体播放信令发送失败 |
| 52000 | `TResultCode.SUBTITLE_ERROR` | 字幕/实时字幕通用错误 |
| 52001 | `TResultCode.SUBTITLE_NOT_ENABLED` | 字幕未启用（尝试操作时字幕服务未开启） |
| 52002 | `TResultCode.SUBTITLE_ALREADY_ENABLED` | 字幕已启用（重复启动） |
| 52003 | `TResultCode.SUBTITLE_API_FAILED` | 订阅/取消订阅字幕 API 调用失败 |
| 53000 | `TResultCode.WATERMARK_ERROR` | 水印/跑马灯通用错误 |
| 54000 | `TResultCode.STATISTICS_ERROR` | 统计/网络检测通用错误 |
| 54001 | `TResultCode.STATISTICS_SPEED_TEST_FAILED` | TRTC 测速失败 |
| 54002 | `TResultCode.STATISTICS_LATENCY_CHECK_FAILED` | 业务服务器连通性检测失败 |
