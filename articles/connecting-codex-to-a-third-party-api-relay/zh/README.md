[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/codex-third-party-api.html)

# Codex 接入第三方 API 中转站指南

通过开源本地 AI 网关管理器 [小绿豆 · Little Mungbean](https://mungbean.cc/)（[GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)），可以直接将 Codex CLI 或 Codex Desktop 接入第三方 API 中转站，并自动完成模型注入与本地路由。

## 前提条件

- 已从官网或仓库获取并运行 **小绿豆 · Little Mungbean**。
- 已准备好第三方 API 中转站提供的 **接口地址（Endpoint）** 与 **API KEY**。
- 本机网络可访问目标中转站接口（若需要代理，需先在本机配置好网络代理）。

---

## 操作步骤

### 1. 安装或确认 Codex 状态

打开小绿豆界面，查看 Codex CLI 或 Codex Desktop 卡片右下角的状态灯：

- 若显示**带叉灰灯**（未安装），使用小绿豆的一键安装功能安装 Codex CLI 或 Codex Desktop。
- 若显示**灰灯**（未运行）或**蓝灯**（运行中、未连接 API），可继续下一步配置。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="小绿豆一键安装 Codex 界面" width="460" />



### 2. 添加第三方中转站接口与密钥

1. 在 API 供应商管理区域添加供应商配置。
2. 填入中转站提供的**接口地址**（替换为你实际的 Base URL / Endpoint）和 **API KEY**（替换为你自己的密钥）。

> **说明**：小绿豆会自动保存多个 API 供应商配置，后续可随时在卡片间切换。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写第三方中转接口地址与 API KEY" width="460" />



### 3. 拉取并筛选要注入的模型

1. 填写完接口地址和密钥后，执行**拉取模型**操作。
2. 在模型列表中点击单个模型卡片，开启或关闭向 Agent 注入该模型（可关闭老旧或不常用的模型）。

> **说明**：拉取模型同时用于验证本机网络与中转站接口是否联通。若拉取失败，请先排查地址、密钥或本机代理。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理注入 Codex 的模型列表" width="460" />



### 4. 按需设置本地协议转换

如果中转站提供的是跨族模型，需在对应 Agent 下确认**本地协议转换**开关：

| 使用场景 | 本地协议转换开关 | 原因说明 |
| :--- | :--- | :--- |
| 在 Codex 中使用 Claude、Gemini 等跨族模型 | **建议开启** | 将 Codex 的请求格式与上游模型格式进行双向转换（含流式响应） |
| 仅使用同族模型，或使用 Grok | **建议关闭** | Grok 原生支持 OpenAI Responses，无需转换 |
| 中转站服务端已提供协议转换 | **建议关闭** | 避免本地与服务端重复转换引发异常 |



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="按需开启或关闭本地协议转换开关" width="460" />



### 5. 启动连接并注入模型

1. 在界面中先选择目标 Agent（`Codex CLI` 或 `Codex Desktop`）。
2. 从算力池中选择刚添加的第三方 API 供应商。
3. 点击**启动连接**按钮，小绿豆会自动启动或重启 Codex，并将已开启的模型完整注入其中。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B.png?v=09faac7a8d4a" alt="选择 Codex 与 API 供应商并启动连接" width="460" />



---

## 验证接入是否成功

接入完成后，可通过以下三项核对结果：

1. **查看状态灯**：Codex 卡片右下角变为**绿灯**，表示已成功连接 API；发送对话请求时，流动光点变为**绿点**，表示请求正在通过本地网关传输。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="连接成功后 Agent 状态灯变为绿灯" width="460" />



2. **切换模型测试**：直接在 Codex 中切换已注入的模型并发送测试消息（与映射方案不同，完整注入后可直接在 Agent 内切模型）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Codex%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=ec909df315a1" alt="在 Codex 中直接切换已注入的模型" width="460" />



3. **核对请求日志**：打开小绿豆的**请求日志**，确认请求对应的 Agent、供应商、模型、状态码、Token 消耗、耗时、首字延迟及请求端点是否正常。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="通过请求日志核对状态码、Token 与请求端点" width="460" />



---

## 常见问题排查

| 现象 | 检查项 |
| :--- | :--- |
| **拉取模型失败** | 1. 核对填写的接口地址与 API KEY 是否正确。<br>2. 若参数无误，检查本机网络代理设置，确认网络可连通该中转站接口。 |
| **点击启动连接失败** | 检查本机网络代理配置，确认当前网络环境能够正常访问该 API 供应商。 |
| **无法确认 Agent 当前状态** | 对照卡片右下角状态灯：**灰灯**（未安装或未运行）、**蓝灯**（运行中但未连接 API）、**绿灯**（已连接 API）、**黄灯**（已登录账号）。 |
| **跨族模型调用报错或无响应** | 检查对应 Agent 的**本地协议转换**开关：使用 Claude / Gemini 等跨族模型时开启；若中转站已做服务端转换则关闭，避免重复转换；具体报错可查看**运行日志**与**请求日志**。 |
