[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/claude-code-third-party-api.html)

# Claude Code 接入第三方 API 中转站指南

使用开源本地 AI 网关管理器 **小绿豆 · Little Mungbean**，无需手动修改配置文件，即可为 Claude Code 接入第三方 API 中转站、筛选注入模型并统一观测请求用量。

## 准备条件

- 已获取第三方 API 中转站提供的**接口地址**与 **API KEY**（具体地址格式与可用模型以供应商实际提供为准）。
- 本机已安装小绿豆 · Little Mungbean（可前往[小绿豆官网](https://mungbean.cc/)或 [GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)获取）。
- 若第三方中转站接口需要代理才能访问，需提前配置好本机网络代理。

## 接入步骤

1. **安装 Claude Code（如本机尚未安装）**
   打开小绿豆，使用 **Agent 一键安装** 功能安装 Claude Code（同界面也支持安装 Claude Desktop、Codex CLI 与 Codex Desktop）。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="小绿豆 Agent 一键安装界面" width="460" />



2. **填写第三方中转站接口地址与 API KEY**
   添加 API 供应商，填入第三方中转站提供的接口地址与 API KEY。小绿豆会自动保存多个 API 供应商配置，后续可按需对供应商卡片重命名备注、拖动排序或删除。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写第三方中转站接口地址与 API KEY" width="460" />



3. **拉取并筛选要注入的模型**
   执行拉取模型操作，获取该中转站当前可用的模型列表。点击模型卡片可独立开启或关闭该模型是否注入 Agent，建议关闭老旧或不常用模型以保持列表精简。此步骤同时可验证本机网络与中转站接口是否连通。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理供应商模型列表" width="460" />



4. **选择 Claude Code 并启动连接**
   先选择 **Claude Code**，再从算力池中选中刚添加的第三方 API 供应商，点击 **启动连接** 按钮。小绿豆会自动启动或重启 Claude Code，并将已开启的模型完整注入其中，由本地网关路由后续对话请求。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接成功且 Agent 绿灯亮起" width="460" />



5. **按需设置本地协议转换**
   当上游模型与 Agent 默认协议不一致时，本地协议转换会在网关层自动完成请求与流式响应的双向翻译（支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini GenerateContent 四种格式）。该开关按 Agent 独立控制，小绿豆也会给出开关建议：
   - **建议开启**：需要在 Claude Code 中通过中转站调用跨模型族的模型（如 GPT、Grok、Gemini 等）。
   - **建议关闭**：仅使用 Claude 系列模型，或中转站已在服务端完成协议转换（避免重复转换）。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="本地协议转换开关设置" width="460" />



## 验证与模型切换

- **核对连接状态**：查看 Claude Code 卡片右下角状态灯，**绿灯**表示已成功连接 API；在 Claude Code 中发起对话时，流动光点变为**绿点**，表示 API 请求正在进行且数据正常传输。
- **切换模型**：由于模型定义已完整注入，直接在 Claude Code 内切换模型即可使用，无需额外做模型映射。
- **查看请求与用量**：打开**请求日志**，可实时核对 Agent、供应商、模型、状态码、输入/缓存/输出 Token、耗时、首字延迟、请求端点与协议转换信息；将鼠标悬停在 API 供应商卡片或 API 用量统计环上，可单独查看对应供应商与 API KEY 的请求数、Token 用量及缓存命中情况。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Claude%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=8b063feb90cd" alt="在 Claude 中直接切换已注入的模型" width="460" />



## 常见排错（现象 → 检查项）

- **拉取模型失败** → 核对接口地址与 API KEY 是否填写有误；若信息确认无误仍失败，说明本机网络与该中转站接口不通，需配置本机网络代理。
- **启动连接失败** → 检查本机网络代理设置，确认本机可访问目标供应商接口；同时查看**运行日志**中的详细错误提示定位原因。
- **Agent 状态灯未变绿** → 对照状态灯判断当前状态：带叉灰灯为未安装、灰灯为未运行、蓝灯为运行中但未连接 API、黄灯为已登录账号（未走第三方 API）。确认已在算力池选中目标供应商并点击**启动连接**。
- **调用跨族模型报错或异常** → 检查 Claude Code 的**本地协议转换**开关状态；若中转站已在服务端做过转换，关闭本地转换后再试，并结合**请求日志**中的状态码与请求端点核查。
