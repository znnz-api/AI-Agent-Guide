[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/use-claude-in-china-little-mungbean.html)

# How to Use Claude in China (with Little Mungbean)

This guide is for developers in China and explains how to use **Little Mungbean**, an open-source local AI gateway manager, to configure official or third-party relay APIs, import accounts, inject models, and verify connections for Claude Code and Claude Desktop.

> Download the tool: Visit the [Little Mungbean website](https://mungbean.cc/) or go to the [GitHub repository](https://github.com/znnz-api/Little-Mungbean) to download and install the client (open-source, free, lightweight local gateway).

## Prerequisites

Before you start, make sure you have at least one of the following:

- **API access**: A working official or third-party relay endpoint URL and `API KEY`.
- **Account access**: A valid `Claude Code` or `Claude Desktop` account.
- **Network environment**: If you are accessing official endpoints or certain overseas relay nodes, configure a working local network proxy in advance.

---

## Setup Steps

### 1. One-Click Install for Claude Clients

Open Little Mungbean and select **Claude Code** or **Claude Desktop** directly in the UI for one-click installation (skip this step if already installed).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="Agent one-click installation interface" width="460" />



### 2. Configure an API Provider or Account

Choose the option that matches your available credentials:

#### Option A: Connect an Official or Third-Party Relay API

1. In the API provider management section, enter the endpoint URL and `API KEY` provided by your vendor (multiple providers are saved automatically, with support for renaming notes and drag-and-drop sorting).

```text
接口地址：<替换为官方或第三方中转接口地址>
API KEY：<替换为你的 API 密钥>
```



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Enter endpoint URL and API KEY" width="460" />



2. Click **Fetch Models** to verify the list of models supported by the current provider.
   - **Network connectivity check**: Successfully fetching models confirms that your local network can reach the provider's endpoint.
   - **Filter models as needed**: Click a model card to individually enable or disable injecting that model into the Agent (disabling legacy or unused models is recommended).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetch and manage the model list" width="460" />



#### Option B: Import a Claude Account

Add or import one or more `Claude Code` / `Claude Desktop` accounts in **Agent Account Management**. Hover over an account card or its quota ring to view remaining quota and the reset countdown.

### 3. Start the Connection and Inject Models

1. First, select the target Agent (`Claude Code` or `Claude Desktop`) in the UI.
2. Select a configured API provider (or matching account) from the compute pool.
3. Click **Start Connection**. Little Mungbean will automatically launch or restart the Agent and inject the full model list into the client.

### 4. Verify the Connection and Switch Models

#### Check the Status Indicator

Check the status light and flowing dot in the bottom-right corner of the Agent card to confirm the connection state:

| Indicator Status | Meaning |
| :--- | :--- |
| **Green light** | Connected to API successfully; ready for chat |
| **Yellow light** | Signed in to the corresponding account |
| **Blue light** | Agent is running, but no API is connected or no account is signed in |
| **Gray light** | Agent is not running (a gray light with a cross means not installed) |
| **Flowing green dot** | API request in progress; data is being transmitted |



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Connection started successfully with Agent green light on" width="460" />



#### Switch Models in Claude

Because Little Mungbean injects models directly into the client (rather than just mapping model names), you can switch between injected models directly inside `Claude Code` or `Claude Desktop` once connected.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Claude%20Model%20Selection%20and%20Switching.gif?v=8b063feb90cd" alt="Select and switch models in Claude" width="460" />



---

## Advanced Configuration (Optional)

### Use Cross-Family Models in Claude (Local Protocol Conversion)

If you need to call non-Claude models such as GPT, Grok, or Gemini inside a Claude client, enable **Local Protocol Conversion** for Claude. Little Mungbean supports bidirectional and streaming conversion across four formats:

- `OpenAI Chat Completions`
- `OpenAI Responses`
- `Anthropic Messages`
- `Gemini GenerateContent`

**When to enable or disable**:
- **Enable**: When you need to use cross-family models inside Claude.
- **Disable**: When using only native Claude models, or when your API provider already handles protocol conversion server-side (to avoid duplicate conversion).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local protocol conversion toggle settings" width="460" />



### Connect Third-Party Tools and Local Apps

- **Quick-connect third-party tools**: Right-click `Claude Code`, then click **T3-Code**, **Paseo**, or **Orca** in the quick-connect menu to connect to Little Mungbean's local API (green means connected, blue means running but not connected, gray means not running).
- **Call from other local apps**: In the **Agent Connection Token** panel, use `复制连接地址` and `复制连接令牌` to get the local gateway endpoint for other apps, and use `测试本机 API 连接` to check endpoint availability and the number of available models.

---

## Troubleshooting

| Symptom | Checks and Fixes |
| :--- | :--- |
| **Failed to fetch models / Failed to start connection** | 1. Verify that the endpoint URL and `API KEY` are entered correctly.<br>2. If the credentials are correct and it still fails, your local network cannot reach the provider's endpoint—check and configure your local network proxy. |
| **Agent status light is blue** | The Agent is running but not routed to the gateway. Select the Claude Agent first, choose an API provider or account from the compute pool, and click **Start Connection** again. |
| **Agent status light is gray** | A gray light with a cross means not installed—run the one-click install. A plain gray light means not running—click **Start Connection** to let Little Mungbean launch it. |
| **Chat errors or no response** | Open **Request Logs** to inspect the status code, request endpoint, duration, time to first token, and protocol conversion status; combine this with error messages in **Runtime Logs** to pinpoint provider or configuration issues. |



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Inspect status codes and request endpoints in Request Logs" width="460" />
