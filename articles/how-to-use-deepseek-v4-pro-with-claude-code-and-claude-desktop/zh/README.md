[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/claude-code-desktop-deepseek-v4-pro.html)

# Claude Code 与 Claude Desktop 接入 deepseek-v4-pro 配置指南

通过开源本地 AI 网关管理器 **小绿豆 · Little Mungbean**（[项目官网](https://mungbean.cc/) | [GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)），可以直接将第三方或官方提供的 `deepseek-v4-pro` 模型注入 Claude Code 与 Claude Desktop，并在需要时自动完成本地协议转换。

## 前置准备

开始配置前，请确认已准备好以下条件：

- 已从上述官网或 GitHub 仓库获取并运行 **小绿豆 · Little Mungbean**。
- 已获取支持 `deepseek-v4-pro` 模型的官方或第三方中转 **API 接口地址** 与 **API KEY**（下文示例使用 `<API 接口地址>` 和 `<API KEY>` 占位，操作时请替换为实际值）。
- 若目标供应商接口存在网络访问限制，需提前在本机配置可用的网络代理。

## 配置步骤

### 1. 安装 Claude Code 与 Claude Desktop

如果本机尚未安装 Claude Code 或 Claude Desktop，可在小绿豆界面中直接使用一键安装功能完成部署；已安装则跳过此步。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="在界面中一键安装 Claude Code 与 Claude Desktop" width="460" />



### 2. 填写接口地址与 API KEY

在 API 供应商配置区域填入提供 `deepseek-v4-pro` 的 `<API 接口地址>` 与 `<API KEY>`。小绿豆会自动保存多个 API 供应商配置，方便后续在不同供应商之间切换。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写 API 接口地址与 API KEY" width="460" />



### 3. 拉取并筛选 `deepseek-v4-pro` 模型

执行模型拉取操作，确认返回列表中包含 `deepseek-v4-pro` 并保持该模型卡片处于开启状态。如果不需要将其他老旧或不常用模型注入 Claude，可点击对应模型卡片将其关闭。

拉取模型同时用于测试本机网络与供应商接口的连通性；若拉取失败，请先核对接口地址与 API KEY，确认无误后检查本机网络代理。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取模型列表并管理需要注入的模型卡片" width="460" />



### 4. 按需配置本地协议转换

Claude Code 与 Claude Desktop 默认使用 Anthropic Messages 协议，而在 Claude 中调用非 Claude 家族的跨族模型（如 `deepseek-v4-pro`）时，上游接口通常采用 OpenAI Chat Completions 等格式，因此需要根据供应商情况设置**本地协议转换**开关：

- **建议开启**：供应商接口未提供服务端协议转换，需要网关将 Anthropic Messages 与上游模型格式（如 OpenAI Chat Completions / OpenAI Responses）双向转换（含流式响应）。
- **建议关闭**：供应商已在服务端原生兼容并完成 Anthropic Messages 协议转换，关闭本地开关可避免重复转换。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="为 Claude Agent 开启或关闭本地协议转换开关" width="460" />



### 5. 启动连接并注入模型

将配置好的 API 供应商连接到 Claude Code 或 Claude Desktop。小绿豆会自动启动或重启目标 Agent，并将已启用的模型列表完整注入其中；当 Agent 卡片右下角亮起**绿灯**时，表示已成功连接 API。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="Agent 启动连接成功并亮起绿灯" width="460" />



### 6. 在 Claude 中切换至 `deepseek-v4-pro`

连接成功后，直接在 Claude Code 或 Claude Desktop 内的模型选择列表中切换为 `deepseek-v4-pro` 即可开始对话。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Claude%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=8b063feb90cd" alt="在 Claude 中直接选择并切换已注入的模型" width="460" />



## 验证与排错

### 验证接入是否生效

在 Claude Code 或 Claude Desktop 中发送一条测试指令，请求发出时界面上的流动光点会变为**绿点**（表示 API 请求与数据传输中）。随后打开小绿豆的**请求日志**，确认记录中的 Agent、供应商、模型（`deepseek-v4-pro`）、状态码、Token 用量及协议转换状态均正常返回。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="通过请求日志核对模型、状态码与协议转换状态" width="460" />



### 常见问题排查

- **启动或拉取失败**：确认 `<API 接口地址>` 与 `<API KEY>` 无误；若仍失败，说明本机与该供应商接口网络不通，请配置本机网络代理后重试。
- **状态灯未变绿**：灰灯表示 Agent 未安装或未运行，蓝灯表示运行中但未连接 API，需重新执行连接并查看**运行日志**中的具体报错。
- **请求返回协议或格式错误**：核对步骤 4 中的本地协议转换开关，若供应商已做服务端转换请关闭，未做服务端转换请开启。
