[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/codex-claude-antigravity-api-setup.html)

# 使用小绿豆（Little Mungbean）统一配置 Codex、Claude 与 Antigravity

小绿豆（Little Mungbean）是一款免费开源的本地 AI 网关路由管理器，可让 Codex、Claude 和 Antigravity 共享同一个本地网关，集中完成第三方 API 接入、模型列表注入、本地协议转换及 MCP 与 Skills 配置。

## 使用前提

- 从[项目官网](https://mungbean.cc/)或[GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)获取并安装小绿豆（Little Mungbean）。
- 准备至少一组官方或第三方中转的接口地址与 API Key，或准备可登录的 OpenAI、Claude Code、Claude Desktop、Google 账号。
- 若需连接受网络环境限制的上游接口，先配置好本机网络代理。

## 快速配置步骤

1. **安装或准备目标 Agent**
   在应用内可一键安装 Codex CLI、Codex Desktop、Claude Code 与 Claude Desktop；若使用 Antigravity，请确保本地已安装对应客户端。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="Agent 一键安装界面" width="460" />



2. **填写接口地址与 API Key**
   进入 API 供应商配置，填入供应商实际提供的接口地址与 API Key（支持官方接口与第三方中转）。应用会自动保存多组供应商，卡片支持重命名、拖动排序与删除。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API Key" width="460" />



3. **拉取并筛选注入模型**
   点击拉取模型以获取该供应商的模型列表，并同时验证本机网络与凭证是否连通。点击模型卡片可开启或关闭注入开关，提前屏蔽老旧或不常用的模型。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取与管理注入模型" width="460" />



4. **按需开启本地协议转换**
   当需要在 Agent 中使用跨族模型时，打开对应 Agent 的 **本地协议转换** 独立开关，应用会自动对请求与流式响应进行双向格式翻译（支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini GenerateContent 四种格式）。
   - **建议开启**：在 Codex 中调用 Claude、Gemini 等模型，或在 Claude 中调用 GPT、Grok、Gemini 等模型。
   - **建议关闭**：仅调用同族模型，或供应商服务端已提供协议转换（避免重复转换）；Grok 原生支持 OpenAI Responses，在 Codex 中使用 Grok 通常无需开启。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="本地协议转换开关" width="460" />



5. **启动连接并注入模型**
   先选择目标 Agent，再从算力池选取已配置的 API 供应商或匹配的登录账号，点击 **启动连接**。应用会自动启动或重启该 Agent，并将已启用的模型列表完整注入。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接并成功注入模型" width="460" />



6. **验证连接与切换模型**
   - **核对状态指示**：查看 Agent 卡片右下角状态灯，**绿灯**表示已连接 API，**黄灯**表示已登录账号，**蓝灯**表示运行中但未连接/未登录，**灰灯**表示未安装或未运行。发起对话时，流动光点变为**绿点**表示 API 请求正在传输。
   - **切换模型与查日志**：直接在 Codex、Claude 或 Antigravity 内部切换已注入的模型即可开始使用。打开 **请求日志**，可核对每次请求的 Agent、供应商、模型、状态码、输入/缓存/输出 Token、耗时、首字延迟及协议转换情况。

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="请求日志实时监控" width="460" />



## 进阶管理与复用

- **用量与额度查看**：鼠标悬停在 API 供应商卡片或 API 用量统计环上，可按供应商和 API Key 独立查看请求数、Token 用量与缓存命中；悬停账号卡片或账号额度环，可查看剩余额度及重置倒计时。右击模型调用热力图可切换 24 小时、7 天、30 天或全部周期。
- **跨 Agent 同步 MCP Server 与 Skills**：
  - **MCP Server**：支持本地开关与编辑，可通过 JSON 或 TOML 手动添加，或从 MCP 市场搜索安装，保存时下拉勾选一个或多个目标 Agent 即可同步生效。
  - **Skills**：支持本地开关与编辑，可选择包含 `SKILL.md` 的目录、ZIP 包、编辑模板新建或从 Skills 市场安装，同样支持多 Agent 勾选分发。

  

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/MCP%20Server%20%E2%80%A2%20%E9%80%9A%E8%BF%87%20JSON%20%E6%88%96%20TOML%20%E6%89%8B%E5%8A%A8%E6%B7%BB%E5%8A%A0%20MCP.png?v=c69ccf9f16eb" alt="通过 JSON 或 TOML 手动添加 MCP Server" width="460" />



- **导出本机 API 与快捷接入第三方工具**：应用会为已配置的 Agent 暴露本机 API 地址与令牌，点击对应按钮即可复制连接地址、复制连接令牌、打开配置目录或点击 **测试本机 API 连接** 检查可用性与可用模型数。右击 Codex CLI、Claude Code 或 Antigravity CLI，可在快捷接入窗口一键将本机 API 接入 T3-Code、Paseo 或 Orca（绿灯已接入、蓝灯运行中未接入、灰灯未运行）。

  

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E8%BF%9E%E6%8E%A5%E4%BB%A4%E7%89%8C.png?v=c12abe675952" alt="Agent 连接令牌与本机 API 测试" width="460" />



## 常见问题排查

- **拉取模型失败** → 检查接口地址和 API Key 是否填写错误；若凭证无误仍无法拉取，说明本机网络与供应商接口不通，需配置本机网络代理。
- **启动连接失败** → 检查本机网络代理是否正常连通对应供应商接口，并查看 **运行日志** 中的错误提示。
- **跨族模型无响应或报错** → 检查对应 Agent 的 **本地协议转换** 开关是否按实际场景正确开启或关闭，并在 **请求日志** 中核对状态码、请求端点与协议转换状态。
