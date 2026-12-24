[返回目录](../../../README_ZH.md) · [English](../en/README.md) · [官网图文版](https://mungbean.cc/zh/blog/article-18be403639044eada535aa8aee1ce732.html)

# 国内如何安装 Codex 与 Claude：使用小绿豆一键安装与配置教程

本文介绍如何通过免费开源的本地 AI 网关路由管理器 **小绿豆（Little Mungbean）**，一键安装 Codex 与 Claude 客户端并完成第三方 API 接入，解决国内网络环境下客户端下载与配置繁琐的问题。

## 前提条件

开始前请准备以下内容：
- 已安装 **小绿豆（Little Mungbean）**：可从[项目官网](https://mungbean.cc/)下载，或访问[GitHub 仓库](https://github.com/znnz-api/Little-Mungbean)获取源码与发布版本。
- 可用的 **接口地址（Endpoint）与 API KEY**：来自官方或第三方中转供应商。
- **本机网络代理（按需）**：若所用 API 供应商接口受网络环境限制无法直连，需提前配置好本机网络代理。

## 1. 一键安装 Codex 与 Claude

小绿豆支持一键安装 **Codex CLI**、**Codex Desktop**、**Claude Code** 和 **Claude Desktop**。

1. 打开小绿豆客户端，在 Agent 列表中找到需要安装的客户端（如 `Codex CLI`、`Claude Code` 等）。
2. 点击对应 Agent 的一键安装按钮，等待自动完成下载与安装。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.png?v=8367f60920f2" alt="小绿豆 Agent 一键安装界面" width="460" />



**验证**：安装完成后，Agent 卡片右下角的状态灯会从「灰灯带叉（未安装）」变为「灰灯（未运行）」或「蓝灯（运行中 • 未连接 API）」。

## 2. 填写接口地址与 API KEY

1. 在 API 供应商管理区域，填入官方或第三方中转供应商提供的**接口地址**与 **API KEY**。
2. 小绿豆会自动保存多个 API 供应商配置，方便后续在不同 Agent 间切换。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%A1%AB%E5%86%99%E6%8E%A5%E5%8F%A3%E5%9C%B0%E5%9D%80%E4%B8%8E%20API%20KEY.png?v=d37e1dea1935" alt="填写接口地址与 API KEY" width="460" />



## 3. 拉取并筛选注入模型

1. 点击拉取模型，获取该 API 供应商支持的模型列表。
2. 点击模型卡片可开启或关闭该模型向 Agent 的注入，建议关闭老旧或不常用模型，保持客户端内列表精简。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E6%8B%89%E5%8F%96%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9E%8B.png?v=ff2f513687e3" alt="拉取并管理需要注入的模型" width="460" />



> **提示**：拉取模型同时用于验证本机网络与 API 供应商是否联通。若拉取失败，请先核对接口地址与 API KEY，确认无误后检查本机网络代理设置。

## 4. 启动连接并注入模型

1. 先选中目标 Agent（如 Codex 或 Claude），再从算力池中选择已配置好的 API 供应商。
2. 点击**启动连接**按钮，小绿豆会自动启动或重启该 Agent，并将选定的模型列表完整注入客户端。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B.png?v=09faac7a8d4a" alt="启动连接并注入模型" width="460" />



**验证**：Agent 卡片右下角**绿灯亮起**，表示已成功连接 API。此时即可直接在 Codex 或 Claude 中切换模型并开始对话；发起请求时，流动光点会显示为绿点（表示数据传输中）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%90%AF%E5%8A%A8%20%E2%80%A2%20%E8%BF%9E%E6%8E%A5%20%E2%80%A2%20%E6%B3%A8%E5%85%A5%E6%A8%A1%E5%9E%8B%20%E2%80%A2%20%E6%88%90%E5%8A%9F%20%E2%80%A2%20Agent%20%E7%BB%BF%E7%81%AF%E4%BA%AE%E8%B5%B7.png?v=a84a089caaf0" alt="Agent 绿灯亮起表示 API 连接成功" width="460" />



## 5. 跨族模型配置（按需开启本地协议转换）

如果需要在 Codex 中使用 Claude/Gemini 模型，或在 Claude 中使用 GPT/Grok/Gemini 等跨族模型，可在对应 Agent 的设置中开启**本地协议转换**（支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini GenerateContent 四种格式双向转换）。



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/%E5%BC%80%E5%85%B3%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E5%8D%8F%E8%AE%AE%E8%BD%AC%E6%8D%A2.png?v=f86fbda6c0e2" alt="本地协议转换开关" width="460" />



- **建议开启**：使用跨族模型，且供应商未提供服务端协议转换时。
- **建议关闭**：仅使用同族模型、供应商已在服务端完成协议转换（避免重复转换），或在 Codex 中使用原生支持 OpenAI Responses 的 Grok 时。

## 常见问题排查

| 现象 | 检查项 |
| :--- | :--- |
| 拉取模型失败 | 1. 核对接口地址与 API KEY 是否填写有误。<br>2. 若信息无误仍失败，说明本机与该供应商接口不通，请检查并配置本机网络代理。 |
| 启动连接失败 | 检查本机网络与该供应商的连通性，确认系统代理是否已正确开启。 |
| 无法判断当前运行状态 | 查看 Agent 卡片右下角状态灯：**灰灯带叉**＝未安装；**灰灯**＝未运行；**蓝灯**＝运行中但未连接 API/未登录；**绿灯**＝已连接 API；**黄灯**＝已登录账号。 |
| 请求无响应或报错 | 在**请求日志**与**运行日志**中查看状态码、请求端点、协议转换状态及具体错误提示。 |
