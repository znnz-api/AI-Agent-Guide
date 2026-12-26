[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/codex-desktop-api-provider.html)

# Configuring Custom API Providers for Codex Desktop

With **Little Mungbean**, an open-source, lightweight local AI gateway manager, you can connect official or third-party relay API providers directly to Codex Desktop and inject the full model list into the client. Download the tool from the [Little Mungbean website](https://mungbean.cc/) or the [GitHub repository](https://github.com/znnz-api/Little-Mungbean).

## Prerequisites

- **Little Mungbean** is installed.
- You have the **Endpoint URL** and **API Key** for your target API provider (official or third-party relay).
- If the provider's endpoint requires a proxy, configure your local network proxy first.

## Setup Steps

### 1. Install or Verify Codex Desktop

If Codex Desktop is not installed yet, install it directly in Little Mungbean using the **One-Click Agent Install** feature. Skip this step if it is already installed.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-Click Agent Install interface" width="460" />



### 2. Add an API Provider and Enter Your Key

Open the API Provider configuration page in Little Mungbean and enter the **Endpoint URL** and **API Key** provided by your vendor. Added providers are saved automatically, and you can rename, drag to reorder, or delete cards to manage multiple providers or keys.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering the Endpoint URL and API Key" width="460" />



### 3. Fetch and Filter Models to Inject

Click **Fetch Models** to retrieve the available models from the provider. Click individual model cards to toggle whether each model is injected into the Agent (disabling legacy or rarely used models keeps the client's model list clean).

> **Note**: Fetching models also verifies network connectivity between your machine and the API provider.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching and managing the model list" width="460" />



### 4. Configure Local Protocol Conversion as Needed

In Little Mungbean, each Agent has an independent **Local Protocol Conversion** toggle (supporting bidirectional streaming conversion across OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent). Enable or disable it based on the models you use:

- **Enable when**: You want to use cross-family models in Codex Desktop (such as Claude, Gemini, or other non-OpenAI models).
- **Disable when**: You only use same-family models, or the provider already handles protocol conversion on the server side (disabling avoids redundant conversion). For example, Grok natively supports OpenAI Responses, so this toggle is typically unnecessary when using Grok in Codex.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local Protocol Conversion toggle settings" width="460" />



### 5. Select Codex Desktop and Launch Connection

1. Select **Codex Desktop** from the Agent list.
2. Select the API provider you just configured from the compute pool.
3. Click **Launch Connection**. Little Mungbean will automatically launch or restart Codex Desktop and inject all enabled models.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Launching the connection and injecting models" width="460" />



## Verify Connection and Switch Models

Once connected, confirm that the configuration is active using the following indicators:

- **Agent Status Light**: Check the status indicator at the bottom-right corner of the Codex Desktop card. **Green** means the API is connected (gray means not installed or not running; blue means running without an API connection).
- **Flowing Dot Indicator**: When sending a chat request in Codex Desktop, the flowing dot turns **green**, indicating active API data transmission.
- **Switch Models**: Switch between injected models directly inside Codex Desktop without reconfiguring mappings in the gateway.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Codex%20Model%20Selection%20and%20Switching.gif?v=ec909df315a1" alt="Selecting and switching injected models in Codex" width="460" />



- **Inspect Request Logs**: On Little Mungbean's **Request Logs** page, you can inspect the Agent, provider, model, HTTP status code, token usage (input/cached/output), latency, time to first token (TTFT), request endpoint, and protocol conversion status in real time.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Request Logs view" width="460" />



## Troubleshooting

- **Symptom: Failed to fetch models**
  → **Check**: Verify that the Endpoint URL and API Key are entered correctly. If both are correct and fetching still fails, your machine cannot reach the provider's endpoint—check and configure your local network proxy.
- **Symptom: Clicking "Launch Connection" fails**
  → **Check**: This usually means your machine cannot connect directly to the API provider. Configure or switch to a working local network proxy and try again.
- **Symptom: Requests return errors or no response when using cross-family models**
  → **Check**: Check the **Local Protocol Conversion** toggle for Codex Desktop. Enable it for cross-family models like Claude or Gemini; if the provider already performs protocol conversion server-side, disable local conversion to avoid redundant conversion. You can also check Little Mungbean's **Runtime Logs** and **Request Logs** to pinpoint the exact error.
