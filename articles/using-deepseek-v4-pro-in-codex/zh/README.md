[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/codex-deepseek-v4-pro.html)

# Codex 中配置并使用 deepseek-v4-pro 指南

在 Codex（Codex CLI / Codex Desktop）中调用 `deepseek-v4-pro`，可以通过免费开源的本地 AI 网关管理器 [小绿豆 · Little Mungbean 官网](https://mungbean.cc/)（[GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)）接入官方或第三方中转 API，并将模型列表直接注入 Codex，按需开启本地协议转换即可切换使用。

## 适用范围与前置条件

- **适用工具**：Codex CLI、Codex Desktop。
- **前提准备**：
  - 已获取支持 `deepseek-v4-pro` 的官方或第三方中转接口地址（Endpoint URL）与 API Key。
  - 已下载并打开小绿豆 · Little Mungbean（可通过上述 GitHub 仓库获取）。
- **限制说明**：`deepseek-v4-pro` 能否正常拉取与调用，取决于所填上游供应商的接口可用性及 Key 权限。

## 操作步骤

### 1. 安装或确认 Codex 环境

如果本机尚未安装 Codex，可以在小绿豆中一键安装 Codex CLI 或 Codex Desktop；若已安装，可直接跳到下一步。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="在小绿豆中一键安装 Codex CLI 或 Codex Desktop" width="460" />



### 2. 填写接口地址与 API Key

在小绿豆的 API 供应商配置中，填入提供 `deepseek-v4-pro` 的官方或第三方中转接口地址与 API Key。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写上游 API 接口地址与 API Key" width="460" />



### 3. 拉取并筛选 `deepseek-v4-pro` 模型

点击拉取模型，确认返回的模型列表中包含 `deepseek-v4-pro` 并保持其开启状态（点击模型卡片可独立控制是否将该模型注入 Agent，不常用的模型可顺手关闭）。

拉取模型同时用于测试本机网络与 API 供应商是否联通。如果拉取失败，说明接口地址或 API Key 有误，或当前网络无法直连该供应商，需要检查配置或开启本机网络代理。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取模型列表并管理需要注入的模型" width="460" />



### 4. 按需配置本地协议转换

在 Codex 中使用 DeepSeek 等跨族模型时，可能需要将 Codex 的请求与响应格式转换为上游接口支持的格式。小绿豆支持在本地对 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 和 Gemini GenerateContent 四种格式进行双向转换（含流式响应），并会在界面中给出开关建议：

- **建议开启**：上游供应商未做协议兼容，需要由本地网关将 Codex 请求转换为目标模型接口格式时，为 Codex 开启本地协议转换。
- **建议关闭**：所用第三方中转供应商已经在服务端完成协议转换时，请保持关闭，避免重复转换导致异常。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="按需开启或关闭 Codex 的本地协议转换" width="460" />



### 5. 启动连接并注入模型

点击启动并连接，小绿豆会自动启动或重启 Codex，并将已勾选的模型列表完整注入其中。当 Codex 卡片右下角亮起**绿灯**时，表示本地网关与 API 连接成功。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="连接成功并注入模型后，Codex 状态灯变为绿色" width="460" />



### 6. 在 Codex 中切换模型并验证

打开 Codex，直接在模型选择列表中切换为 `deepseek-v4-pro` 即可开始对话。因为模型是完整注入而非映射替换，切换后无需额外重启。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Codex%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=ec909df315a1" alt="在 Codex 界面中直接选择并切换模型" width="460" />



发起一次测试请求后，可通过以下方式验证链路是否正常：

1. 观察 Codex 卡片的流动光点：请求进行中会显示**绿点**，表示数据正在传输。
2. 打开小绿豆的**请求日志**：核对 Agent（Codex）、供应商、模型名称（`deepseek-v4-pro`）、状态码、Token 用量（输入/缓存/输出）、首字延迟及协议转换状态。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="通过请求日志确认模型调用与协议转换状态" width="460" />



## 常见排查

- **启动或连接失败**：检查接口地址、API Key 是否填写准确，或配置本机网络代理后再试。
- **请求报错或响应异常**：先确认是否开启/关闭了正确的本地协议转换（避免与服务端转换冲突），再查看小绿豆的**运行日志**定位具体错误提示。
