[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/use-claude-in-china-little-mungbean.html)

# 国内如何使用 Claude（基于小绿豆 · Little Mungbean）

本指南面向国内开发者，说明如何通过开源本地 AI 网关管理工具 **小绿豆 · Little Mungbean**，为 Claude Code 与 Claude Desktop 配置官方或第三方中转 API、导入账号并完成模型注入与验证。

> 获取工具：访问 [小绿豆官网](https://mungbean.cc/) 或前往 [GitHub 仓库](https://github.com/znnz-api/Little-Mungbean) 下载安装客户端（开源免费，轻量级本地网关）。

## 准备工作

开始配置前，请确认具备以下条件之一：

- **API 接入方式**：已获取可用的官方或第三方中转接口地址（Endpoint）与 `API KEY`。
- **账号接入方式**：拥有可登录的 `Claude Code` 或 `Claude Desktop` 账号。
- **网络环境**：若访问官方接口或部分海外中转节点，本机需提前配置好可用的网络代理。

---

## 操作步骤

### 1. 一键安装 Claude 客户端

打开小绿豆 · Little Mungbean，在界面中直接选择 **Claude Code** 或 **Claude Desktop** 进行一键安装（若本机已安装可跳过此步）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="Agent 一键安装界面" width="460" />



### 2. 配置 API 供应商或账号

根据你手头的资源选择对应方式：

#### 方式 A：接入官方或第三方中转 API

1. 在 API 供应商管理区域，填入供应商提供的接口地址与 `API KEY`（系统会自动保存多个供应商，支持备注重命名与拖动排序）。

```text
接口地址：<替换为官方或第三方中转接口地址>
API KEY：<替换为你的 API 密钥>
```



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />



2. 点击**拉取模型**，确认当前供应商支持的模型列表。
   - **网络连通性验证**：拉取模型成功即说明本机网络与该供应商接口联通。
   - **按需筛选模型**：点击模型卡片，可单独开启或关闭向 Agent 注入该模型（建议关闭老旧或不常用模型）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理模型列表" width="460" />



#### 方式 B：导入 Claude 账号

在 **Agent 账号管理** 中添加或导入一个或多个 `Claude Code` / `Claude Desktop` 账号。鼠标悬停在账号卡片或账号额度环上，可查看剩余额度及重置倒计时。

### 3. 启动连接并注入模型

1. 先在界面中选中目标 Agent（`Claude Code` 或 `Claude Desktop`）。
2. 从算力池中选择已配置好的 API 供应商（或匹配的账号）。
3. 点击 **启动连接** 按钮。小绿豆会自动启动或重启该 Agent，并将模型完整注入客户端。

### 4. 验证连接与切换模型

#### 核对状态灯

观察 Agent 卡片右下角的状态灯与流动光点，确认连接结果：

| 指示灯状态 | 含义说明 |
| :--- | :--- |
| **绿灯** | 已成功连接 API，可正常对话 |
| **黄灯** | 已登录对应账号 |
| **蓝灯** | Agent 运行中，但未连接 API 或未登录账号 |
| **灰灯** | Agent 未运行（带叉灰灯表示未安装） |
| **绿点流动** | API 请求进行中，正在传输数据 |



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接成功且 Agent 绿灯亮起" width="460" />



#### 在 Claude 中切换模型

由于小绿豆将模型完整注入客户端（而非仅做模型映射），连接成功后直接在 `Claude Code` 或 `Claude Desktop` 内切换已注入的模型即可开始使用。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Claude%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=8b063feb90cd" alt="在 Claude 中选择与切换模型" width="460" />



---

## 进阶配置（按需使用）

### 在 Claude 中使用跨族模型（本地协议转换）

如果需要在 Claude 客户端中调用 GPT、Grok、Gemini 等非 Claude 族模型，可为 Claude 单独开启 **本地协议转换**。小绿豆支持四种格式的双向与流式转换：

- `OpenAI Chat Completions`
- `OpenAI Responses`
- `Anthropic Messages`
- `Gemini GenerateContent`

**开关原则**：
- **建议开启**：需要在 Claude 中使用跨族模型时。
- **建议关闭**：仅使用 Claude 原生模型，或你的 API 供应商已在服务端提供协议转换时（避免重复转换）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="本地协议转换开关设置" width="460" />



### 接入第三方工具与本机程序

- **快捷接入第三方工具**：右击 `Claude Code`，在快捷接入窗口中点击 **T3-Code**、**Paseo** 或 **Orca** 即可快速接入小绿豆的本机 API（绿灯表示已接入，蓝灯表示运行中但未接入，灰灯表示未运行）。
- **其他本机程序调用**：在 **Agent 连接令牌** 面板中，可使用 `复制连接地址`、`复制连接令牌` 获取本机网关接口供其他程序调用，并通过 `测试本机 API 连接` 检查接口可用性及可用模型数。

---

## 常见故障排查

| 现象 | 检查项与处理方法 |
| :--- | :--- |
| **拉取模型失败 / 启动连接失败** | 1. 核对接口地址与 `API KEY` 是否填写正确。<br>2. 若参数无误仍失败，说明本机网络与该供应商接口不通，请检查并配置本机网络代理。 |
| **Agent 状态灯显示蓝灯** | Agent 已运行但未路由到网关。请先选中 Claude Agent，再从算力池选中 API 供应商或账号，重新点击 **启动连接**。 |
| **Agent 状态灯显示灰灯** | 带叉灰灯说明未安装，请执行一键安装；普通灰灯说明未运行，点击 **启动连接** 由小绿豆拉起即可。 |
| **对话报错或无响应** | 打开 **请求日志** 查看状态码、请求端点、耗时、首字延迟及协议转换状态；结合 **运行日志** 中的错误提示定位供应商或配置问题。 |



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%AF%B7%E6%B1%82%E6%97%A5%E5%BF%97.png?v=b24005779306" alt="通过请求日志排查状态码与请求端点" width="460" />
