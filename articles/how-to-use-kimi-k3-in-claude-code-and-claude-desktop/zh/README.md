[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/claude-code-desktop-kimi-k3.html)

# Claude Code 与 Claude 桌面版接入 kimi-k3 模型指南

要在 Claude Code 或 Claude 桌面版（Claude Desktop）中使用 `kimi-k3` 模型，可以通过免费开源的本地 AI 网关管理器 **小绿豆 · Little Mungbean**（[项目官网](https://mungbean.cc/)｜[GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)）来完成。它支持将第三方 API 的模型列表直接注入 Claude，并在本地处理跨模型族的协议转换。

## 适用范围与前置准备

- **适用工具**：Claude Code（CLI）、Claude 桌面版（Claude Desktop）。
- **工具准备**：已安装 **小绿豆 · Little Mungbean**（可从上述 GitHub 仓库或官网获取）。
- **接口准备**：一个支持 `kimi-k3` 模型的官方或第三方中转接口地址与对应的 API KEY。

## 配置与接入步骤

### 1. 安装目标 Agent（如已安装可跳过）

如果本机尚未安装 Claude Code 或 Claude 桌面版，打开小绿豆，直接点击对应卡片的一键安装即可完成部署。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="小绿豆支持一键安装 Claude Code 与 Claude Desktop" width="460" />



### 2. 添加支持 kimi-k3 的 API 供应商

在小绿豆的 API 供应商配置界面中新增供应商，填入你准备好的接口地址与密钥（以下为示例占位符，请替换为实际值）：

- **接口地址**：`<提供 kimi-k3 的接口地址>`
- **API KEY**：`<你的 API KEY>`



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写第三方或官方接口地址与 API KEY" width="460" />



### 3. 拉取并开启 kimi-k3 模型注入

保存配置后执行**拉取模型**操作，确认模型列表中已出现 `kimi-k3`。

小绿豆支持对单个模型卡片独立开关注入权限。保持 `kimi-k3` 处于开启状态，不需要的老旧或不常用模型可以点击关闭，避免模型列表过于冗长。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取模型列表并开启目标模型注入" width="460" />



> **提示**：拉取模型同时可以测试本机网络与该 API 供应商是否联通。如果拉取失败，说明接口地址或 API KEY 填写有误，或当前网络无法直连该接口，此时需要检查参数或配置本机网络代理。

### 4. 按需开启本地协议转换

Claude 默认使用 `Anthropic Messages` 协议格式。接入 `kimi-k3` 这类跨族模型时，需要根据上游接口的协议类型决定是否开启该 Agent 的**本地协议转换**开关：

- **建议开启**：上游接口提供的是 OpenAI Chat Completions、OpenAI Responses 等非 Anthropic 格式时，开启本地协议转换。小绿豆会在本地网关中将 Claude 的请求与流式响应进行双向协议翻译。
- **建议关闭**：如果所使用的中转或供应商已经在服务端完成了 Anthropic 协议适配，请保持关闭，避免请求被重复转换。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="按需开启 Claude 的本地协议转换开关" width="460" />



### 5. 启动连接并切换模型

为 Claude Code 或 Claude 桌面版选中刚才配置好的 API 供应商，点击启动或连接。小绿豆会自动启动（或重启）Agent，并将已开启的模型列表完整注入其中。

当 Agent 卡片右下角状态灯变为**绿灯**时，表示已成功连接本地网关与 API。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接成功且 Agent 卡片右下角显示绿灯" width="460" />



不同于映射模型的方案，小绿豆直接将模型定义注入 Agent。连接成功后，直接在 Claude Code 或 Claude 桌面版的模型选择菜单中切换到 `kimi-k3` 即可开始对话。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Claude%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=8b063feb90cd" alt="在 Claude 中直接选择并切换已注入的模型" width="460" />



## 验证与常见排错

### 验证请求是否走通

在 Claude 中发送一条测试指令，随后回到小绿豆界面观察两处反馈：

1. **状态灯与流动光点**：请求发送时，Agent 的流动光点会显示为**绿点**（表示 API 请求正在传输）；卡片右下角保持**绿灯**（已连接 API）。
2. **请求日志**：打开请求日志面板，可实时查看当前请求命中的 Agent、供应商、模型名称（确认是否为 `kimi-k3`）、HTTP 状态码、协议转换状态以及输入/输出/缓存 Token 统计。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="通过请求日志确认模型、状态码与协议转换情况" width="460" />



### 常见排错

- **启动或连接失败 / 状态灯未变绿**：灰灯表示 Agent 未安装或未运行，蓝灯表示运行中但未连接 API。若连接失败，请核对本机网络代理设置，确保本机能访问所填的 API 供应商地址。
- **对话报错或无法解析响应**：检查请求日志中的状态码与协议转换状态。若上游接口为 OpenAI 格式但未开启本地协议转换，请开启后再试；若供应商已提供服务端转换，请关闭本地转换。
