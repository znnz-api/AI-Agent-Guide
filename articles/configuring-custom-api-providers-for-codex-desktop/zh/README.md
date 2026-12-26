[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/codex-desktop-api-provider.html)

# Codex Desktop 配置自定义 API 供应商指南

通过开源、轻量的本地 AI 网关管理器 **小绿豆 · Little Mungbean**，可以直接为 Codex Desktop 接入官方或第三方中转 API 供应商，并将模型列表完整注入客户端。可前往[小绿豆官网](https://mungbean.cc/)或 [GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)获取工具。

## 前提条件

- 已安装 **小绿豆 · Little Mungbean**。
- 已获取目标 API 供应商的**接口地址（Endpoint URL）**和 **API KEY**（支持官方接口或第三方中转接口）。
- 如供应商接口需要代理访问，请先在本机配置好网络代理。

## 操作步骤

### 1. 安装或确认 Codex Desktop 状态

如果本机尚未安装 Codex Desktop，可在小绿豆中直接通过 **Agent 一键安装** 功能完成安装；如已安装，可跳过此步。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="Agent 一键安装界面" width="460" />



### 2. 添加 API 供应商并填写密钥

打开小绿豆的 API 供应商配置界面，填入供应商提供的**接口地址**与 **API KEY**。系统会自动保存已添加的供应商，后续支持卡片重命名、拖动排序和删除，方便管理多个供应商或不同 Key。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />



### 3. 拉取并筛选要注入的模型

点击**拉取模型**获取该供应商下的可用模型列表。点击单个模型卡片，可以开启或关闭该模型注入到 Agent（建议关闭老旧或不常用的模型，保持客户端模型列表精简）。

> **说明**：拉取模型同时用于测试本机网络与该 API 供应商是否联通。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理模型列表" width="460" />



### 4. 按需设置本地协议转换

在小绿豆中，每个 Agent 都有独立的**本地协议转换**开关（支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini GenerateContent 四种格式之间的双向流式转换）。请根据要使用的模型类型决定是否开启：

- **建议开启**：需要在 Codex Desktop 中使用跨模型族的模型时（例如在 Codex 中调用 Claude、Gemini 或其他非 OpenAI 系列的模型）。
- **建议关闭**：仅使用同族模型，或供应商服务端已自行完成协议转换时（关闭可避免重复转换）。例如 Grok 原生支持 OpenAI Responses，在 Codex 中使用 Grok 通常无需开启。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="本地协议转换开关设置" width="460" />



### 5. 选择 Codex Desktop 并启动连接

1. 在 Agent 列表中选中 **Codex Desktop**。
2. 从算力池中选择刚才配置好的 API 供应商。
3. 点击 **启动连接** 按钮，小绿豆会自动启动或重启 Codex Desktop，并将已启用的模型完整注入其中。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接并成功注入模型" width="460" />



## 验证连接与模型切换

连接完成后，可通过以下状态确认配置是否生效：

- **Agent 状态灯**：查看 Codex Desktop 卡片右下角的状态灯，显示为**绿灯**表示已成功连接 API（灰灯表示未安装或未运行，蓝灯表示运行中但未连接 API）。
- **流动光点状态**：在 Codex Desktop 中发送对话请求时，流动光点变为**绿点**，表示 API 请求正在传输数据。
- **切换模型**：直接在 Codex Desktop 界面内切换已注入的模型即可，无需在网关中重复配置映射。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Codex%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=ec909df315a1" alt="在 Codex 中选择与切换已注入的模型" width="460" />



- **查看请求日志**：在小绿豆的**请求日志**页面，可实时核对 Agent、供应商、模型、HTTP 状态码、Token 用量（输入/缓存/输出）、耗时、首字延迟、请求端点及协议转换情况。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="请求日志查看界面" width="460" />



## 常见问题排查

- **现象：拉取模型失败**
  → **检查项**：核对接口地址和 API KEY 是否填写正确；若参数无误仍失败，说明本机网络与该供应商接口不通，请检查并配置本机网络代理。
- **现象：点击“启动连接”失败**
  → **检查项**：通常是本机网络无法直连该 API 供应商，配置或切换可用的本机网络代理后重试。
- **现象：使用跨族模型时请求报错或无响应**
  → **检查项**：检查 Codex Desktop 对应的**本地协议转换**开关状态。使用 Claude、Gemini 等跨族模型时应开启；若供应商服务端已提供协议转换，则需关闭本地转换避免重复转换，同时可打开小绿豆的**运行日志**和**请求日志**定位具体错误提示。
