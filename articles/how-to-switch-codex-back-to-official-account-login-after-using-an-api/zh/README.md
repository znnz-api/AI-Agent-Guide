[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/codex-switch-back-to-account-login.html)

# Codex 接入 API 后如何切回官方账号登录

通过 [小绿豆 · Little Mungbean](https://mungbean.cc/) 接入第三方或官方 API 后，无需手动编辑配置文件，直接在小绿豆的 **Agent 账号管理** 中将 Codex 切换为已添加或导入的 OpenAI 账号即可切回账号登录模式。本指南适用于使用 Codex CLI 或 Codex Desktop 的开发者查阅与操作。

## 前提条件

- 本机已安装并运行小绿豆（Little Mungbean）以及 Codex CLI 或 Codex Desktop。
- 已准备好可正常使用的 OpenAI / ChatGPT 官方账号，且本机网络或代理环境可正常访问 OpenAI 服务。

## 两种连接模式的区别

在切换前，可以通过小绿豆的网关机制与状态指示区分当前所处的模式：

| 连接模式 | 路由方式 | Agent 状态灯 | 流动光点 | 用量/额度查看位置 |
| :--- | :--- | :--- | :--- | :--- |
| **API 网关转发** | 请求经小绿豆本地网关路由转发至所选 API 供应商，并由网关注入模型列表 | **绿灯**（已连接 API） | **绿点**（API 请求进行中） | 悬停 API 供应商卡片或 API 用量统计环，或查看请求日志 |
| **官方账号直连** | 直接使用已登录的 OpenAI 账号连接，不走第三方 API 供应商路由 | **黄灯**（已登录账号） | **黄点**（已登录账号） | 悬停账号卡片或查看账号额度环（显示剩余额度与重置倒计时） |

## 切换操作步骤

### 1. 添加或导入 OpenAI 账号（如尚未添加）

如果此前只配置过 API 供应商、尚未在小绿豆中保存过 OpenAI 账号，先完成账号导入：

1. 打开小绿豆主界面，进入 **Agent 账号管理** 区域。
2. 点击添加或导入账号，选择 **OpenAI** 类型并完成账号添加或导入（支持添加多个账号，卡片支持备注重命名与拖动排序）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E8%B4%A6%E5%8F%B7%E6%B7%BB%E5%8A%A0%E4%B8%8E%E5%AF%BC%E5%85%A5.png?v=8dd2117247ea" alt="小绿豆 Agent 账号添加与导入入口" width="460" />



> **未登录用户的补充入口**：如果本地 Codex CLI 尚未登录过任何官方账号，也可以先通过 Codex CLI 自带的 ChatGPT / OpenAI 账号登录入口完成登录，再交由小绿豆统一管理与切换（注：小绿豆官方公开文档未列出具体的 CLI 登录子命令及底层配置文件自动恢复机制，请以当前安装的 Codex CLI 实际提示为准）。

### 2. 将 Codex 切换至目标 OpenAI 账号

1. 在 **Agent 账号管理** 中找到已添加的 OpenAI 账号卡片。
2. 将目标 Agent（Codex CLI 或 Codex Desktop）切换登录到该 OpenAI 账号。
3. 切换完成后，账号卡片上的状态灯会实时更新，显示该账号当前的登录状态以及已关联的 Agent。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E8%B4%A6%E5%8F%B7%E7%AE%A1%E7%90%86.png?v=adb4fe55c5ee" alt="在 Agent 账号管理中切换 Codex 登录账号" width="460" />



## 结果验证

完成切换后，可通过以下界面状态确认是否已成功切回账号登录模式：

1. **查看 Agent 状态灯**：Codex 卡片右下角的状态灯由**绿灯（已连接 API）**变为**黄灯（已登录账号）**。
2. **查看流动光点状态**：状态指示由黑点或绿点变为**黄点（已登录账号）**。
3. **核对账号额度**：将鼠标悬停在对应的 OpenAI 账号卡片上，或查看**账号额度环**，确认能正常显示剩余额度及重置倒计时。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E8%B4%A6%E5%8F%B7%E9%A2%9D%E5%BA%A6%E6%9F%A5%E8%AF%A2%20%E2%80%A2%20%E8%B4%A6%E5%8F%B7%E9%A2%9D%E5%BA%A6%E7%8E%AF.png?v=81f2c611f920" alt="通过账号额度环确认账号登录状态与剩余额度" width="460" />



## 常见排错（现象 → 检查项）

- **现象：切换后 Agent 状态灯仍为绿灯或蓝灯**
  - 检查是否在 **Agent 账号管理** 中正确选中了与 Codex 匹配的 **OpenAI** 账号并完成切换。
  - 打开小绿豆的 **运行日志**，查看切换步骤是否报错。
- **现象：Agent 状态灯显示为灰灯**
  - 检查 Codex CLI 或 Codex Desktop 是否已正确安装并处于运行状态（灰灯表示未安装或未运行）。
- **现象：已显示黄灯，但发起对话时请求失败**
  - 检查本机网络代理设置，确认当前网络环境可以正常连通 OpenAI 官方服务。

---

## 项目地址

- 小绿豆官网：[https://mungbean.cc/](https://mungbean.cc/)
- GitHub 开源仓库：[https://github.com/znnz-api/Little-Mungbean](https://github.com/znnz-api/Little-Mungbean)
