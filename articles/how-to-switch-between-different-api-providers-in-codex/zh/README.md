[返回目录](../../../README_ZH.md) · [English](../en/README.md)

# Codex 怎么在不同 API 供应商之间切换？

使用开源、轻量的本地 AI 网关路由管理器 **小绿豆 · Little Mungbean**（[项目官网](https://mungbean.cc/) · [开源地址](https://github.com/znnz-api/Little-Mungbean)），可以在同一界面保存多个官方或第三方中转 API 供应商，并在 **Codex CLI** 与 **Codex Desktop** 中直接切换连接、注入模型列表，同时统一查看调用状态与用量。

## 前提条件

- 本机已安装 **小绿豆 · Little Mungbean**。
- 已安装 Codex CLI 或 Codex Desktop（若尚未安装，可在小绿豆内一键安装）。
- 已从各目标供应商处获取有效的 **接口地址** 与 **API KEY**。
- 本机网络可访问目标供应商接口；如无法直连，需先配置本机网络代理。

## 操作步骤

### 1. 添加 API 供应商并拉取模型

1. 在小绿豆中填写官方或第三方中转的 **接口地址** 与 **API KEY**。
   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />


2. 点击拉取模型，校验接口是否连通。各 API 供应商的模型列表独立管理，点击对应模型卡片可开启或关闭该模型是否注入 Agent（老旧或不常用模型可在此关闭）。
   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理 API 供应商模型" width="460" />



### 2. 管理多个 API 供应商

小绿豆会自动保存添加的多个 API 供应商。你可以在供应商卡片上进行以下操作，方便日常区分与切换：

- **备注重命名**：区分不同供应商或同一供应商的不同 Key。
- **拖动排序**：把常用供应商放在前面。
- **删除**：移除不再使用的供应商配置。
- **状态识别**：卡片上的状态灯会实时显示该供应商的连接状态，以及当前连接了哪些 Agent。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/API%20%E4%BE%9B%E5%BA%94%E5%95%86%E7%AE%A1%E7%90%86.png?v=00201772959e" alt="API 供应商管理" width="460" />



### 3. 为 Codex 切换目标 API 供应商

1. 先选中要切换的 Agent（Codex CLI 或 Codex Desktop）。
2. 从算力池中选择目标 **API 供应商**。
3. 点击 **启动连接** 按钮。

小绿豆会自动启动或重启 Agent，并将该供应商已开启的模型列表注入 Codex。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20API%20%E4%B8%8E%E8%B4%A6%E5%8F%B7%E5%88%87%E6%8D%A2%20%E2%80%A2%20%E9%80%89%E6%8B%A9%20API%20%E4%BE%9B%E5%BA%94%E5%95%86.png?v=f405de1cbdbd" alt="选择 Agent 对应的 API 供应商" width="460" />





<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接并注入模型成功，Agent 绿灯亮起" width="460" />



### 4. 按需设置本地协议转换

如果切换后的供应商需要让 Codex 使用跨族模型，需按小绿豆的提示开启或关闭该 Agent 独立的 **本地协议转换** 开关（支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini GenerateContent 四种格式双向转换）：

- **建议开启**：在 Codex 中使用 Claude、Gemini 或其他非同族模型时。
- **建议关闭**：
  - 不需要使用跨族模型时。
  - 供应商已经提供服务端协议转换时，避免重复转换。
  - 在 Codex 中使用 Grok 时（Grok 原生支持 OpenAI Responses，通常无需开启）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="本地协议转换开关" width="460" />



### 5. 在 Codex 中切换模型

不同于仅做映射的方式，小绿豆会把已开启的模型完整注入 Agent。连接成功后，直接在 Codex 内部选择并切换模型即可。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Codex%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=ec909df315a1" alt="Codex 模型选择与切换" width="460" />



## 结果验证

切换完成后，可通过以下状态核对是否生效：

- **Agent 卡片右下角状态灯**：亮起 **绿灯** 表示已连接 API；若为蓝灯表示运行中但未连接 API；灰灯表示未安装或未运行；黄灯表示已登录账号。
- **流动光点**：出现 **绿点** 表示 API 请求正在传输中（黑点表示未连接或未登录，不表示数据传输）。
- **API 供应商卡片状态灯**：确认目标供应商卡片显示已连接至 Codex。
- **请求日志**：发起一次对话后，在请求日志中核对 Agent、供应商、模型、状态码、Token（输入/缓存/输出）、耗时、首字延迟、请求端点和协议转换信息。
- **用量统计**：鼠标悬停 API 供应商卡片或 API 用量统计环，可确认对应供应商或 Key 的独立请求数、Token 用量与缓存命中。

## 常见问题排查

- **拉取模型失败** → 检查接口地址与 API KEY 是否填写有误；若确认无误仍失败，说明本机网络与该供应商接口不通，需配置本机网络代理。
- **启动连接失败** → 检查本机网络是否能访问目标供应商接口，必要时配置本机网络代理后重试。
- **使用跨族模型异常** → 检查 Codex 对应的「本地协议转换」开关是否已开启；若供应商本身已在服务端做协议转换，则尝试关闭该开关以避免重复转换。
- **不确定具体失败原因** → 查看 **运行日志**，里面会记录每一步操作日志与错误提示。
