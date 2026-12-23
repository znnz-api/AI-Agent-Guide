[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/article-de5e7577d8ae4d39b7115efb549383df.html)

# 国内使用 Codex 配置指南（基于小绿豆 Little Mungbean）

国内使用 Codex（包括 Codex CLI 与 Codex Desktop），可以通过本地 AI 网关管理器 **小绿豆（Little Mungbean）** 一键安装客户端，并接入第三方中转 API 或官方接口/账号，绕开复杂的手动环境变量与配置文件修改。

## 前提条件

* **获取工具**：前往 [小绿豆官网](https://mungbean.cc/) 或 [GitHub 仓库](https://github.com/znnz-api/Little-Mungbean) 下载并安装小绿豆（免费、开源、轻量级本地网关工具）。
* **算力来源（二选一）**：
  * 官方或第三方中转提供的 **接口地址（API Endpoint）** 与 **`API KEY`**。
  * 可用的 **OpenAI 账号**（如使用官方账号额度）。
* **网络环境**：本机网络需能连通目标供应商或官方接口；若接口直连不通，需提前配置本机网络代理。

---

## 操作步骤

### 1. 一键安装 Codex

在小绿豆界面中选择需要使用的客户端，支持一键安装 **Codex CLI** 与 **Codex Desktop**，无需手动配置运行环境。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="一键安装 Codex 客户端" width="460" />



### 2. 配置算力来源（API 供应商或账号）

根据你的算力来源选择以下任一方式：

#### 方式 A：接入官方或第三方 API（推荐国内中转用户使用）

1. 在 API 供应商管理中填写供应商提供的 **接口地址** 与 **`API KEY`**。

```text
接口地址：<替换为官方或第三方中转提供的 Endpoint URL>
API KEY ：<替换为对应的密钥>
```



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />



2. 执行 **拉取模型**。拉取成功后，点击模型卡片可以单独开启或关闭某个模型是否注入 Agent（可关闭老旧或不常用模型）。
   * **网络连通性说明**：拉取模型动作同时用于测试本机网络与该供应商接口是否联通。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并筛选需要注入的模型" width="460" />



#### 方式 B：添加或导入 OpenAI 账号

如果你使用官方账号额度，可在账号管理中添加或导入多个 **OpenAI 账号**。鼠标悬停账号卡片或查看账号额度环，可查看剩余额度与重置倒计时。

### 3. 启动连接并注入模型

1. 先选中目标 **Codex** Agent（Codex CLI 或 Codex Desktop）。
2. 从算力池中选择刚配置好的 **API 供应商** 或匹配的 **OpenAI 账号**。
3. 点击 **启动连接** 按钮。小绿豆会自动启动或重启 Codex，并将已开启的模型列表完整注入客户端。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="启动连接并成功注入模型后，Agent 状态灯变为绿灯" width="460" />



### 4. 验证连接与状态核对

连接后，通过 Codex Agent 卡片右下角的 **状态灯** 与 **流动光点** 确认状态：

| 指示位置 | 状态表现 | 含义 |
| :--- | :--- | :--- |
| **状态灯** | 绿灯 | 已成功连接 API，可通过本地网关对话 |
| **状态灯** | 黄灯 | 已成功登录账号 |
| **状态灯** | 蓝灯 | Agent 运行中，但未连接 API 或未登录账号 |
| **状态灯** | 灰灯 | 未安装或未运行 |
| **流动光点** | 绿点 | API 请求进行中，正在传输数据 |
| **流动光点** | 黑点 / 黄点 | 无数据传输（未连接或仅已登录账号） |

### 5. 切换模型与跨族协议转换（按需）

* **切换模型**：由于模型列表已完整注入，直接在 Codex 内部切换可用模型即可。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Codex%20%E6%A8%A1%E5%9E%8B%E9%80%89%E6%8B%A9%E4%B8%8E%E5%88%87%E6%8D%A2.gif?v=ec909df315a1" alt="在 Codex 中直接选择与切换已注入的模型" width="460" />



* **本地协议转换**：小绿豆支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini GenerateContent 四种格式的双向本地转换（含流式响应），每个 Agent 拥有独立开关。
  * **建议开启**：在 Codex 中使用 Claude、Gemini 等跨族模型时开启。
  * **建议关闭**：仅使用同族模型、使用原生支持 OpenAI Responses 的 Grok 模型，或供应商已在服务端完成协议转换时关闭，避免重复转换导致异常。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="按需开启或关闭 Codex 的本地协议转换" width="460" />



---

## 常见故障排查

| 现象 | 检查项 |
| :--- | :--- |
| **拉取模型失败** | 1. 核对接口地址与 `API KEY` 是否填写有误。<br>2. 若参数无误仍失败，说明本机网络与该供应商接口不通，请检查并配置本机网络代理。 |
| **启动连接失败** | 检查本机网络代理设置，确认网络能够连通所选 API 供应商或官方接口。 |
| **Agent 卡片显示灰灯或蓝灯** | 确认已完成一键安装，且已选中算力池中的供应商/账号并点击 **启动连接**。 |
| **对话报错或模型无响应** | 打开 **运行日志** 查看具体错误提示；打开 **请求日志** 核对状态码、请求端点及协议转换状态是否与供应商要求一致。 |
