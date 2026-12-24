[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/article-18be403639044eada535aa8aee1ce732.html)

# How to Install Codex and Claude in China: One-Click Setup and Configuration with Little Mungbean

This guide explains how to use **Little Mungbean**, a free, open-source local AI gateway and route manager, to install Codex and Claude clients in one click and connect third-party APIs—solving download and configuration issues under restricted network environments in mainland China.

## Prerequisites

Before you begin, prepare the following:
- **Little Mungbean** installed: Download it from the [official website](https://mungbean.cc/) or get the source code and releases from the [GitHub repository](https://github.com/znnz-api/Little-Mungbean).
- A valid **Endpoint URL and API Key**: Obtained from an official provider or a third-party relay service.
- **Local network proxy (as needed)**: If your API provider's endpoint cannot be reached directly due to network restrictions, configure a local proxy in advance.

## 1. One-Click Install for Codex and Claude

Little Mungbean supports one-click installation for **Codex CLI**, **Codex Desktop**, **Claude Code**, and **Claude Desktop**.

1. Open the Little Mungbean client and locate the target client in the Agent list (e.g., `Codex CLI`, `Claude Code`).
2. Click the one-click install button for the corresponding Agent and wait for the download and installation to complete automatically.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="Little Mungbean Agent one-click install interface" width="460" />



**Verification**: Once installed, the status indicator in the bottom-right corner of the Agent card changes from "Gray with a cross (Not installed)" to "Gray (Not running)" or "Blue (Running • API not connected)".

## 2. Enter Endpoint URL and API Key

1. In the API Provider management section, enter the **Endpoint URL** and **API Key** provided by your official or third-party relay provider.
2. Little Mungbean automatically saves multiple API provider configurations so you can switch between them across different Agents.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Enter Endpoint URL and API Key" width="460" />



## 3. Fetch and Filter Models to Inject

1. Click Fetch Models to retrieve the list of models supported by that API provider.
2. Click a model card to toggle whether it is injected into the Agent. Disable older or rarely used models to keep the client's model list clean.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetch and manage models to inject" width="460" />



> **Tip**: Fetching models also verifies connectivity between your local machine and the API provider. If fetching fails, double-check your Endpoint URL and API Key first, then check your local network proxy settings.

## 4. Start Connection and Inject Models

1. Select the target Agent (such as Codex or Claude), then choose a configured API provider from the compute pool.
2. Click **Start Connection**. Little Mungbean will automatically launch or restart the Agent and inject the selected model list into the client.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Start%20Connect%20and%20Inject%20Models.png?v=88746eceb801" alt="Start connection and inject models" width="460" />



**Verification**: A **green light** in the bottom-right corner of the Agent card indicates a successful API connection. You can now switch models and start chatting directly in Codex or Claude; during a request, the flowing dot turns green to indicate active data transfer.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Green Agent status light indicating successful API connection" width="460" />



## 5. Cross-Family Model Configuration (Enable Local Protocol Conversion as Needed)

To use Claude/Gemini models in Codex, or cross-family models like GPT/Grok/Gemini in Claude, enable **Local Protocol Conversion** in the corresponding Agent's settings (supports bidirectional conversion across OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local Protocol Conversion toggle" width="460" />



- **Recommended ON**: When using cross-family models and the provider does not offer server-side protocol conversion.
- **Recommended OFF**: When using same-family models only, when the provider already handles protocol conversion server-side (to avoid redundant conversion), or when using Grok in Codex with native OpenAI Responses support.

## Troubleshooting

| Symptom | Check |
| :--- | :--- |
| Failed to fetch models | 1. Verify that the Endpoint URL and API Key are entered correctly.<br>2. If the credentials are correct but fetching still fails, your machine cannot reach the provider's endpoint—check and configure your local network proxy. |
| Failed to start connection | Check network connectivity between your machine and the provider, and confirm that your system proxy is enabled properly. |
| Unable to determine current status | Check the status indicator in the bottom-right corner of the Agent card: **Gray with cross** = Not installed; **Gray** = Not running; **Blue** = Running, API not connected / not logged in; **Green** = API connected; **Yellow** = Account logged in. |
| No response or request error | Check **Request Logs** and **Runtime Logs** for status codes, request endpoints, protocol conversion status, and specific error messages. |
