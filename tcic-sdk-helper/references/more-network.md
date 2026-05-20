<!--
  @generated from docs/.generated/sdk/groups/network.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
### checkBusinessServerConnection()

检测业务服务器连通性。

向课堂 API 活跃域名发送 HEAD 请求，记录往返时延。

**返回值**: `Promise<TResult<{ latency: number; }>>`

---

### checkMediaServerConnection()

检测媒体服务器（TRTC）连通性。

调用 TRTC SDK 测速，需在 joinClass() 之后调用。

**返回值**: `Promise<TResult<{ latency: number; lost: number; }>>`

---

### checkNetworkConnection()

检测基础网络联通性。

向公共测速地址发送 HEAD 请求，超时 5s。

**返回值**: `Promise<TResult<boolean>>`

---