# Aicy OpenAI Bridge

为魅族 **Aicy 助手 13.2.0 和 13.2.1** 的「选择模式」菜单新增 **自定义 API**，使用你自己的 OpenAI 兼容 Chat Completions 服务。默认、WorkBuddy 等原有模式继续使用各自的接口。采用现代 **libxposed API 102**。

> **本项目是 AI 辅助氛围编程（Vibe Coding）的产物。** 代码、界面、测试和文档主要由 AI 根据维护者需求辅助生成、修改。
>
> **This project is a product of AI-assisted vibe coding.**

## 功能

- 在模块中保存 HTTPS API 地址、API Key 和模型，可从服务商 `/models` 获取模型，也可手动填写。
- 自定义模式复用 Aicy 本机的对话、流式响应和 Agent 工具流程；工具调用和图片任务需要所选模型支持相应能力。
- 提供连接测试和独立调用日志。日志只记录请求概况，不记录密钥、对话或响应正文。
- API Key 由 Android Keystore 加密保存。

## 要求

- Android 8.0（API 26）及以上
- 支持现代 libxposed API 102 的 LSPosed 或兼容框架
- Aicy 助手 13.2.0（13002000）或 13.2.1（13002001）

## 安装与使用

1. 从 [Releases](../../releases) 下载并安装 APK。
2. 在 LSPosed 中启用模块，作用域勾选 **Aicy 助手**（`com.meizu.voiceassistant`）。
3. 打开模块，填写 API 地址、API Key 和模型，点击「保存并启用」。
4. 强行停止并重新打开 Aicy，在模式菜单中选择 **自定义 API**。

本仓库的安装包包名为 `io.github.mqmqgo.aicybridge`。源码仓库另有包名 `io.github.aicybridge` 的版本，两者的配置和日志不互通，请只启用其中一个。

## 源码与反馈

- 源码：https://github.com/MQMQgo/aicy-bridge
- 反馈：https://github.com/MQMQgo/aicy-bridge/issues
