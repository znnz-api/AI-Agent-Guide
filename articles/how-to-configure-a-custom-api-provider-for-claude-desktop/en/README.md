[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/claude-desktop-api-provider.html)

# How to Configure a Custom API Provider for Claude Desktop

Use the open-source local AI gateway manager **Little Mungbean** ([Website](https://mungbean.cc/) | [GitHub](https://github.com/znnz-api/Little-Mungbean)) to connect Claude Desktop to official or third-party API providers and inject the full model list directly into the client for switching and chat.

## Prerequisites

- **Little Mungbean** is installed.
- You have the **Endpoint URL** and **API Key** from your target API provider (supports both official and third-party proxy endpoints, depending on what your provider supplies).
- Your local machine can reach the target API provider's network; if direct access is unavailable, configure a local network proxy in advance.

## Setup Steps

1. **Install or verify Claude Desktop**
   Open Little Mungbean. If Claude Desktop is not yet installed on your machine, use the **One-Click Agent Install** feature directly in the UI.

2. **Add an API provider and enter endpoint details**
   In the API provider configuration section, enter the **Endpoint URL** and **API Key** provided by your supplier. To manage multiple channels, Little Mungbean automatically saves multiple API provider cards with support for notes, renaming, and sorting.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Enter Endpoint URL and API Key" width="460" />



3. **Fetch and filter models to inject**
   After saving or entering the details, run **Fetch Models**. Little Mungbean retrieves the list of available models from the provider; click individual model cards to toggle whether each model is injected into the Agent (you can disable legacy or unused models).
   *Note: Running "Fetch Models" also serves as a direct connectivity test between your local network and the API provider.*

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetch and manage the model list" width="460" />



4. **Toggle local protocol conversion as needed**
   Little Mungbean supports bidirectional local conversion among four formats—OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent (including streaming responses)—with an independent toggle per Agent:
   - **Enable when**: You need to use cross-family models (non-Claude families such as GPT, Grok, or Gemini) inside Claude Desktop.
   - **Disable when**: You only use Claude-family models, or the upstream API provider already handles protocol conversion server-side (to avoid double conversion).

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Toggle local protocol conversion as needed" width="460" />



5. **Select the provider and launch the connection**
   Select **Claude Desktop** from the Agent list, choose your configured **API Provider** from the compute pool, and click **Start Connection**. Little Mungbean will automatically launch or restart Claude Desktop and inject all selected models into the client.

   

<img src="https://mungbean.cc/imgs/doc/imgs/ZH/Agent%20API%20%E4%B8%8E%E8%B4%A6%E5%8F%B7%E5%88%87%E6%8D%A2%20%E2%80%A2%20%E9%80%89%E6%8B%A9%20API%20%E4%BE%9B%E5%BA%94%E5%95%86.png?v=f405de1cbdbd" alt="Select Claude Desktop and target API provider" width="460" />



## Verification

- **Check the Agent status light**: Look at the status light at the bottom-right corner of the Claude Desktop card. A **green light** indicates the API connection is active (blue means running without an API connection or not logged in; gray means not running; gray with a cross means not installed).

  

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Green status light on the Agent card after connecting" width="460" />



- **Switch models in the client**: Open Claude Desktop and select or switch among the injected third-party models directly from the model picker menu.

  

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Claude%20Model%20Selection%20and%20Switching.gif?v=8b063feb90cd" alt="Switch injected models directly in Claude Desktop" width="460" />



- **Monitor live requests and indicator dots**: When starting a conversation in Claude Desktop, the flowing dot on the Agent card turns **green** to indicate active API requests and data transfer. You can also check Little Mungbean's **Request Logs** for model name, status code, token usage (input/cache/output), time-to-first-token (TTFT), and protocol conversion details.

  

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Verify request status and usage in Request Logs" width="460" />



## Troubleshooting (Symptom → Check)

- **Failed to fetch models** → Verify that the Endpoint URL and API Key are entered correctly. If the parameters are valid and it still fails, your local network cannot reach the provider's endpoint—configure a local network proxy and retry.
- **Connection failed or status light does not turn green** → Confirm that your local network proxy can reach the target provider, and open Little Mungbean's **Runtime Logs** to inspect the specific error message.
- **Errors or no response when using cross-family models** → Check whether **Local Protocol Conversion** is enabled for Claude Desktop. If the provider already performs protocol conversion server-side, try disabling local conversion to prevent duplicate conversion.
