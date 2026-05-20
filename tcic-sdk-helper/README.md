# @tencent-classroom/sdk-helper

让 AI 帮你接入集成腾讯云实时互动-教育版 无UI-SDK 接入代码。安装后在 AI 编码工具中直接对话即可。

## 快速开始

```bash
# 安装 SDK
pnpm add @tencent-classroom/sdk

# 安装 Skill 到你的 AI 工具（自动检测 Cursor / Claude / Copilot / Windsurf / Trae 等）
npx skills add InteractiveClassroom/skills --skill tcic-sdk-helper
```

完成。现在打开你的 AI 工具开始对话。

## 你可以这样问 AI

### 生成代码

> "帮我写一个学生端接入，需要连麦上台和聊天功能"

AI 输出完整可运行代码：生命周期管理、stageList$ 响应式绑定远端流、错误处理、资源释放全部包含。

> "写一个老师端的完整接入代码"

> "我需要屏幕共享的代码片段"

### 查询文档

> "bindRemoteView 的参数是什么？"

> "TResultCode 有哪些错误码？"

> "stageList$ 是什么类型？怎么订阅？"

### 诊断代码

> "这段代码有什么问题？" + 贴你的代码

AI 逐项检查：生命周期顺序、TResult 是否检查、资源是否释放、上台权限、远端流绑定是否响应式。

### 获取接入参数

> "我没有 token 怎么办？"

AI 会引导你通过腾讯云 API 创建用户并获取 token，提供中英文文档链接。

## 更新 Skill

```bash
npx skills update
```
