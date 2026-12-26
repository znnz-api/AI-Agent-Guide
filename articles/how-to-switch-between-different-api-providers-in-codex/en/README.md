[All guides](../../../README.md) · [简体中文](../zh/README.md)

# How to Switch Between Different API Providers in Codex

Use **Little Mungbean**, an open-source, lightweight local AI gateway router ([Website](https://mungbean.cc/) · [GitHub](https://github.com/znnz-api/Little-Mungbean)), to store multiple official or third-party relay API providers in one place, switch connections and inject model lists directly into **Codex CLI** and **Codex Desktop**, and monitor request status and usage centrally.

## Prerequisites

- **Little Mungbean** is installed on your machine.
- Codex CLI or Codex Desktop is installed (if not, you can install it with one click inside Little Mungbean).
- Valid **API base URL** and **API key** from each target provider.
- Network access to the target provider endpoints; if direct access is unavailable, configure a local network proxy first.

## Steps

### 1. Add an API provider and fetch models

1. Enter the official or third-party relay **API base URL** and **API key** in Little Mungbean.
   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering API base URL and API key" width="460" />


2. Click Fetch Models to verify connectivity. Each API provider's model list is managed independently—click a model card to toggle whether it is injected into the Agent (you can turn off outdated or rarely used models here).
   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching and managing API provider models" width="460" />



### 2. Manage multiple API providers

Little Mungbean automatically saves all added API providers. You can perform the following actions on each provider card to organize and switch them easily:

- **Rename notes**: Distinguish between different providers or separate keys from the same provider.
- **Drag to reorder**: Move frequently used providers to the front.
- **Delete**: Remove provider configurations you no longer need.
- **Status indicator**: The indicator light on each card shows the provider's real-time connection status and which Agents are currently connected.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Provider%20Management.png?v=73e2d7bfc421" alt="Managing API providers" width="460" />



### 3. Switch the target API provider for Codex

1. Select the target Agent (Codex CLI or Codex Desktop).
2. Choose the target **API provider** from the provider pool.
3. Click **Start Connection**.

Little Mungbean automatically starts or restarts the Agent and injects the provider's enabled model list into Codex.



<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20API%20%E4%B8%8E%E8%B4%A6%E5%8F%B7%E5%88%87%E6%8D%A2%20%E2%80%A2%20%E9%80%89%E6%8B%A9%20API%20%E4%BE%9B%E5%BA%94%E5%95%86.png?v=f405de1cbdbd" alt="Selecting an API provider for the Agent" width="460" />





<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Connection started and models injected successfully, Agent indicator turns green" width="460" />



### 4. Configure local protocol conversion as needed

If the selected provider requires Codex to use cross-family models, toggle the Agent's independent **Local Protocol Conversion** switch as prompted by Little Mungbean (supports bidirectional conversion among OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent):

- **Enable**: When using Claude, Gemini, or other non-native model families in Codex.
- **Disable**:
  - When cross-family models are not needed.
  - When the provider already handles protocol conversion server-side, to avoid double conversion.
  - When using Grok in Codex (Grok natively supports OpenAI Responses, so conversion is usually unnecessary).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local Protocol Conversion toggle" width="460" />



### 5. Switch models in Codex

Instead of simple mapping, Little Mungbean injects all enabled models directly into the Agent. Once connected, select and switch models directly inside Codex.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Codex%20Model%20Selection%20and%20Switching.gif?v=ec909df315a1" alt="Selecting and switching models in Codex" width="460" />



## Verification

After switching, verify the setup with the following indicators:

- **Agent card indicator (bottom-right)**: **Green** means connected to an API; blue means running without an API connection; gray means not installed or not running; yellow means signed in with an account.
- **Flowing dot**: A **green dot** indicates active API request transmission (a black dot means disconnected or not signed in, not active transfer).
- **API provider card indicator**: Confirm the target provider card shows it is connected to Codex.
- **Request logs**: Send a test message and check the request logs for Agent, provider, model, status code, tokens (input/cache/output), latency, TTFT, request endpoint, and protocol conversion details.
- **Usage stats**: Hover over an API provider card or the API usage ring to check independent request counts, token usage, and cache hits for that provider or key.

## Troubleshooting

- **Failed to fetch models** → Check that the API base URL and API key are correct. If they are valid, your machine cannot reach the provider endpoint—configure a local network proxy.
- **Failed to start connection** → Verify that your network can reach the target provider endpoint, configure a local network proxy if needed, and retry.
- **Errors with cross-family models** → Confirm that Local Protocol Conversion is enabled for Codex. If the provider already converts protocols server-side, try disabling it to avoid double conversion.
- **Unclear failure cause** → Check the **Runtime Logs** for step-by-step action logs and error messages.
