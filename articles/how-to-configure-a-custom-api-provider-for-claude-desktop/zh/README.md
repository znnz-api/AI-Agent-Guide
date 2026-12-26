[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/claude-desktop-api-provider.html)

# Claude Desktop 怎么配置自己的 API 供应商？

可以通过开源本地 AI 网关管理器 **小绿豆 · Little Mungbean**（[项目官网](https://mungbean.cc/) | [GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)）为 Claude Desktop 接入官方或第三方中转 API 供应商，并将完整模型列表直接注入客户端进行切换与对话。

## 前提条件

- 已安装 **小绿豆 · Little Mungbean**。
- 已获取目标 API 供应商提供的**接口地址（Endpoint URL）**与 **API KEY**（支持官方接口或第三方中转接口，具体参数以供应商实际提供为准）。
- 本机网络可访问目标 API 供应商；若无法直连，需提前配置本机网络代理。

## 配置步骤

1. **安装或确认 Claude Desktop**
   打开小绿豆，若本机尚未安装 Claude Desktop，可直接在界面中使用 **Agent 一键安装** 功能完成安装。

2. **添加 API 供应商并填写接口信息**
   在 API 供应商配置区域，填入供应商提供的**接口地址**与 **API KEY**。如果需要管理多个渠道，小绿豆会自动保存多个 API 供应商卡片，支持备注重命名与排序。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />



3. **拉取并筛选要注入的模型**
   保存或填写信息后，执行**拉取模型**。小绿豆会获取该供应商的可用模型列表；点击模型卡片可以单独开启或关闭将该模型注入 Agent（可关闭老旧或不常用的模型）。
   *注：“拉取模型”同时也是测试本机网络与 API 供应商是否联通的直接依据。*

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理模型列表" width="460" />



4. **按需开关本地协议转换**
   小绿豆支持在本地对 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 和 Gemini GenerateContent 四种格式进行双向转换（含流式响应），每个 Agent 拥有独立开关：
   - **建议开启**：需要在 Claude Desktop 中使用跨族模型（如 GPT、Grok、Gemini 等非 Claude 模型族）时。
   - **建议关闭**：仅使用 Claude 同族模型，或上游 API 供应商已经在服务端提供协议转换时（避免重复转换）。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="按需开关本地协议转换" width="460" />



5. **选择供应商并启动连接**
   在 Agent 列表中选中 **Claude Desktop**，再从算力池中选择刚刚配置好的 **API 供应商**，点击**启动连接**按钮。小绿豆会自动启动或重启 Claude Desktop，并将勾选的模型完整注入客户端。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20API%20%E4%B8%8E%E8%B4%A6%E5%8F%B7%E5%88%87%E6%8D%A2%20%E2%80%A2%20%E9%80%89%E6%8B%A9%20API%20%E4%BE%9B%E5%BA%94%E5%95%86.png?v=f405de1cbdbd" alt="选择 Claude Desktop 与目标 API 供应商" width="460" />



## 验证结果

- **核对 Agent 状态灯**：查看 Claude Desktop 卡片右下角的状态灯，亮起**绿灯**即表示 API 连接成功（蓝灯表示运行中但未连接 API 或未登录账号，灰灯表示未运行，灰灯带叉表示未安装）。

  

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="连接成功后 Agent 绿灯亮起" width="460" />



- **在客户端切换模型**：打开 Claude Desktop，直接在模型选择菜单中即可看到并切换已注入的第三方模型。

  

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Claude%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=8b063feb90cd" alt="在 Claude 中直接切换已注入的模型" width="460" />



- **查看实时请求与光点状态**：在 Claude Desktop 中发起对话时，Agent 卡片上的流动光点变为**绿点**表示 API 请求与数据传输进行中；同时可在小绿豆的**请求日志**中核对模型名称、状态码、Token 用量（输入/缓存/输出）、首字延迟及协议转换情况。

  

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="在请求日志中核对调用状态与用量" width="460" />



## 常见问题排查（现象 → 检查项）

- **拉取模型失败** → 检查接口地址与 API KEY 是否填写有误；若参数无误仍失败，说明本机网络与该供应商接口不通，请配置本机网络代理后重试。
- **启动连接失败或未亮绿灯** → 检查本机网络代理是否已正确联通目标供应商，并打开小绿豆的**运行日志**查看具体错误提示。
- **使用跨族模型时报错或无响应** → 检查是否为 Claude Desktop 开启了**本地协议转换**；若供应商服务端已自带协议转换，则尝试关闭本地转换以避免重复转换。
