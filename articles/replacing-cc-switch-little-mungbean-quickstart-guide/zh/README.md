[返回目录](../../../README_ZH.md) · [English](../en/README.md)

# 替代 CC Switch：小绿豆（Little Mungbean）快速配置与接入指南

**小绿豆（Little Mungbean）** 是一款免费、开源的轻量级本地 AI 网关路由管理器（[项目官网](https://mungbean.cc/) | [开源仓库](https://github.com/znnz-api/Little-Mungbean)），用于替代 CC Switch，让 Codex、Claude 和 Antigravity 共享一个可切换、可观测的本地网关，支持多 API 供应商管理、完整模型注入、本地协议转换以及 MCP Server 与 Skills 的统一分发。

## 使用前提

- 已从[项目官网](https://mungbean.cc/)或[开源仓库](https://github.com/znnz-api/Little-Mungbean)下载并运行小绿豆（Little Mungbean）。
- 已准备好官方或第三方中转的 **接口地址（Endpoint URL）** 与 **API Key**，或已有的 OpenAI、Claude Code、Claude Desktop、Google 账号。
- 若目标 API 供应商需要特定网络环境，本机已配置好可用的网络代理。

---

## 快速接入与配置步骤

### 1. 安装或识别目标 Agent

小绿豆支持一键安装 **Codex CLI**、**Codex Desktop**、**Claude Code** 和 **Claude Desktop**。打开应用后，在主界面选择需要使用的 Agent 完成安装；若本机已安装对应工具或 Antigravity，可直接进入下一步连接配置。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="Agent 一键安装界面" width="460" />



### 2. 添加 API 供应商并拉取模型

1. 在 API 供应商配置区填入官方或第三方中转提供的 **接口地址** 与 **API Key**。
2. 点击 **拉取模型**，确认接口与网络连通状态。
3. 在模型列表中点击单个模型卡片，可开启或关闭该模型注入到 Agent（建议关闭老旧或不常用模型，保持客户端模型列表精简）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />





<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理注入的模型列表" width="460" />



> **说明**：拉取模型同时用于验证本机与供应商的连通性。多个 API 供应商会自动保存，支持备注重命名、拖动排序和删除，并按供应商及不同 API Key 独立统计请求数、Token 用量与缓存命中。

### 3. 启动连接并注入模型

1. 先选中目标 **Agent**，再从算力池中选择已配置好的 **API 供应商**（或对应匹配的 Agent 账号）。
2. 点击 **启动连接**，小绿豆会自动启动或重启该 Agent，并将已勾选的完整模型列表直接注入其中。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B.png?v=09faac7a8d4a" alt="启动连接并注入模型" width="460" />



**成功标志**：Agent 卡片右下角亮起**绿灯**，表示已成功连接 API（若通过账号登录，则会亮起**黄灯**）。当客户端发起请求时，流动光点会变为**绿点**。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="Agent 绿灯亮起表示连接成功" width="460" />



### 4. 在 Agent 中直接切换模型与多供应商

不同于 CC Switch 的模型映射方式，小绿豆会将完整模型列表直接注入客户端，因此连接成功后只需在 Codex、Claude 或 Antigravity 内部直接切换模型即可。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Codex%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=ec909df315a1" alt="在 Codex 内直接选择与切换模型" width="460" />



需要更换服务商时，可在小绿豆中为不同 Agent 切换连接的 API 供应商卡片，卡片状态灯会实时显示当前连接的 Agent。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/API%20%E4%BE%9B%E5%BA%94%E5%95%86%E7%AE%A1%E7%90%86.png?v=00201772959e" alt="多 API 供应商管理与连接状态" width="460" />



### 5. 按需开启本地协议转换（跨族模型必看）

小绿豆内置四种格式的双向本地协议转换（含流式响应）：`OpenAI Chat Completions`、`OpenAI Responses`、`Anthropic Messages`、`Gemini GenerateContent`。每个 Agent 均有独立开关，配置原则如下：

- **建议开启**：使用跨族模型时（例如在 Codex 中调用 Claude / Gemini，或在 Claude 中调用 GPT / Grok / Gemini）。
- **建议关闭**：仅使用同族模型时；上游供应商已在服务端提供协议转换时（避免重复转换）；在 Codex 中使用原生支持 OpenAI Responses 的 Grok 时。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="按 Agent 独立开关本地协议转换" width="460" />



---

## 进阶：统一管理 MCP Server 与 Skills

### 配置 MCP Server

- **本地管理**：直接开关、编辑或删除本地已有的 MCP Server。
- **手动添加**：支持粘贴 `JSON` 或 `TOML` 格式的配置内容，在下拉菜单中勾选一个或多个目标 Agent 后保存即可同步生效。
- **市场安装**：从 MCP 市场搜索所需 Server，勾选目标 Agent 一键安装。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/MCP%20Server%20%E2%80%A2%20%E9%80%9A%E8%BF%87%20JSON%20%E6%88%96%20TOML%20%E6%89%8B%E5%8A%A8%E6%B7%BB%E5%8A%A0%20MCP.png?v=c69ccf9f16eb" alt="通过 JSON 或 TOML 手动添加 MCP Server" width="460" />



### 配置 Skills

- **本地管理**：开关、编辑或删除本地 Skills。
- **手动添加**：选择包含 `SKILL.md` 的目录或 ZIP 压缩包，也可基于模板直接编辑 `SKILL.md` 新建，选择目标 Agent 后保存。
- **市场安装**：从 Skills 市场检索并批量分发至选定的 Agent。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Skills%20%E2%80%A2%20%E5%B8%82%E5%9C%BA.png?v=661da3923d03" alt="从 Skills 市场搜索并安装到目标 Agent" width="460" />



---

## 状态核对与常见排错

### Agent 状态灯速查

| 状态灯 / 光点 | 含义 |
| :--- | :--- |
| 灰灯（带叉） | Agent 未安装 |
| 灰灯 | Agent 已安装但未运行 |
| 蓝灯 | 运行中，未连接 API 且未登录账号 |
| 绿灯 | 已连接 API（可正常通过本地网关对话） |
| 黄灯 | 已登录账号 |
| 绿点（流动光点） | API 请求进行中，正在传输数据 |

在请求日志中可实时核对 Agent、供应商、模型、状态码、输入/缓存/输出 Token、耗时、首字延迟以及协议转换详情；运行日志则记录每一步操作与具体报错。

### 常见问题排查（现象 → 检查项）

- **拉取模型失败** → 检查接口地址与 API Key 是否填写正确；若确认无误仍失败，说明本机网络与该供应商接口不通，请检查并配置本机网络代理。
- **启动连接失败** → 检查本机网络或系统代理是否能正常访问目标供应商接口，同时打开运行日志查看具体错误提示。
- **跨族模型调用报错或异常** → 检查当前 Agent 的「本地协议转换」开关是否已开启；若供应商服务端已做协议转换，请关闭本地转换以避免重复转换。
