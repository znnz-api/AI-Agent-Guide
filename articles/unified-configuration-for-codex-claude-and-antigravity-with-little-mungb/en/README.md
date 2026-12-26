[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/codex-claude-antigravity-api-setup.html)

# Unified Configuration for Codex, Claude, and Antigravity with Little Mungbean

Little Mungbean is a free, open-source local AI gateway and route manager. It lets Codex, Claude, and Antigravity share a single local gateway for centralized third-party API integration, model list injection, local protocol conversion, and MCP & Skills configuration.

## Prerequisites

- Download and install Little Mungbean from the [official website](https://mungbean.cc/) or the [GitHub repository](https://github.com/znnz-api/Little-Mungbean).
- Prepare at least one official or third-party relay API base URL and API key, or an active OpenAI, Claude Code, Claude Desktop, or Google account.
- If you need to connect to network-restricted upstream endpoints, configure your local network proxy first.

## Quick Setup

1. **Install or Prepare Target Agents**
   You can install Codex CLI, Codex Desktop, Claude Code, and Claude Desktop in one click inside the app. For Antigravity, ensure the client is already installed locally.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-click Agent installation screen" width="460" />



2. **Enter API Base URL and API Key**
   Go to API Provider settings and enter the base URL and API key provided by your vendor (supports both official endpoints and third-party relays). Multiple providers are saved automatically, and cards can be renamed, reordered via drag-and-drop, or deleted.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering API base URL and API key" width="460" />



3. **Fetch and Filter Models for Injection**
   Click Fetch Models to retrieve the provider's model list and verify local network connectivity and credentials. Click any model card to toggle injection on or off, filtering out legacy or unused models beforehand.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching and managing injected models" width="460" />



4. **Enable Local Protocol Conversion as Needed**
   To use cross-family models inside an Agent, enable the dedicated **Local Protocol Conversion** toggle for that Agent. The app automatically performs bidirectional translation for requests and streaming responses across four formats: OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent.
   - **Recommended ON**: Calling Claude or Gemini models in Codex, or calling GPT, Grok, or Gemini models in Claude.
   - **Recommended OFF**: Using only same-family models, or when your provider already handles protocol conversion server-side (to avoid double translation). Grok natively supports OpenAI Responses, so using Grok in Codex usually does not require enabling this.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local Protocol Conversion toggle" width="460" />



5. **Start Connection and Inject Models**
   Select your target Agent, pick a configured API provider or matching account from the compute pool, and click **Start Connection**. The app automatically launches or restarts the Agent with the enabled model list injected.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Connection started with models injected" width="460" />



6. **Verify Connection and Switch Models**
   - **Check status indicators**: Look at the status light at the bottom-right of the Agent card: **Green** means API connected, **Yellow** means account logged in, **Blue** means running without connection/login, and **Gray** means not installed or not running. During a chat, the flowing dot turns **green** to indicate active API request transmission.
   - **Switch models & inspect logs**: Switch directly between injected models inside Codex, Claude, or Antigravity to start working. Open **Request Logs** to verify each request's Agent, provider, model, status code, input/cache/output tokens, duration, time to first token (TTFT), and protocol conversion status.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Real-time request logs monitoring" width="460" />



## Advanced Management & Reuse

- **Usage & quota tracking**: Hover over an API provider card or API usage ring to view request counts, token usage, and cache hits per provider and API key. Hover over an account card or account quota ring to check remaining quota and reset countdowns. Right-click the model invocation heatmap to switch between 24h, 7d, 30d, or all-time ranges.
- **Sync MCP Servers and Skills Across Agents**:
  - **MCP Servers**: Supports local toggling and editing. Add servers manually via JSON or TOML, or install from the MCP Marketplace. Select one or more target Agents from the dropdown when saving to sync immediately.
  - **Skills**: Supports local toggling and editing. Import from a directory containing `SKILL.md` or a ZIP archive, create from an editable template, or install from the Skills Marketplace, with multi-Agent distribution via checkboxes.

  

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Add%20an%20MCP%20Server%20with%20JSON%20or%20TOML.png?v=f3137551446d" alt="Adding an MCP Server manually via JSON or TOML" width="460" />



- **Export Local API & Quick-Connect Third-Party Tools**: The app exposes a local API endpoint and token for configured Agents. Use the action buttons to copy the endpoint URL, copy the access token, open the config directory, or click **Test Local API Connection** to verify availability and available model counts. Right-click Codex CLI, Claude Code, or Antigravity CLI to open the quick-connect dialog and wire the local API into T3-Code, Paseo, or Orca in one click (Green: connected, Blue: running/not connected, Gray: not running).

  

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Agent%20Connection%20Token.png?v=5b0bc781bf01" alt="Agent access token and local API test" width="460" />



## Troubleshooting

- **Failed to fetch models** → Check that the API base URL and API key are entered correctly. If credentials are valid, your local machine cannot reach the provider endpoint—configure a local network proxy.
- **Failed to start connection** → Verify that your local proxy can reach the provider endpoint and check **Runtime Logs** for detailed error messages.
- **Cross-family model unresponsive or returning errors** → Verify that the **Local Protocol Conversion** toggle for that Agent is properly enabled or disabled for your use case, and check the status code, endpoint, and conversion status in **Request Logs**.
