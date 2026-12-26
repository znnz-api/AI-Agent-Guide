[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/claude-code-third-party-api.html)

# Connect Claude Code to Third-Party API Relays

Use the open-source local AI gateway manager **Little Mungbean** to connect Claude Code to third-party API relays, filter injected models, and monitor request usage—without manually editing configuration files.

## Prerequisites

- An **endpoint URL** and **API key** from your third-party API relay (exact URL format and available models depend on the provider).
- **Little Mungbean** installed locally (available on the [Little Mungbean website](https://mungbean.cc/) or [GitHub repository](https://github.com/znnz-api/Little-Mungbean)).
- A local network proxy configured in advance if your relay endpoint requires proxy access.

## Setup Steps

1. **Install Claude Code (if not already installed)**
   Open Little Mungbean and use **One-Click Agent Install** to install Claude Code (Claude Desktop, Codex CLI, and Codex Desktop are also supported in the same view).

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="Little Mungbean One-Click Agent Install interface" width="460" />



2. **Enter the relay endpoint URL and API key**
   Add an API provider and enter the endpoint URL and API key from your relay. Little Mungbean automatically saves multiple provider configurations, allowing you to rename notes, drag to reorder, or delete provider cards as needed.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering the third-party relay endpoint URL and API key" width="460" />



3. **Fetch and filter models to inject**
   Fetch the list of currently available models from the relay. Click individual model cards to toggle whether each model is injected into the Agent; disabling older or unused models keeps the list clean. This step also verifies that your local network can reach the relay endpoint.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching and managing the provider model list" width="460" />



4. **Select Claude Code and start the connection**
   Select **Claude Code**, choose the third-party API provider you just added from the compute pool, and click **Start Connection**. Little Mungbean automatically launches or restarts Claude Code, injects all enabled models, and routes subsequent chat requests through the local gateway.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Connection started successfully with the Agent green indicator lit" width="460" />



5. **Configure local protocol conversion if needed**
   When the upstream model's protocol differs from the Agent's default, local protocol conversion translates requests and streaming responses bidirectionally at the gateway layer (supporting OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent). This toggle is configured per Agent, with built-in recommendations:
   - **Enable**: When calling cross-family models (such as GPT, Grok, or Gemini) through the relay in Claude Code.
   - **Disable**: When using only Claude models, or when the relay already handles protocol conversion on the server side (to avoid duplicate conversion).

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local protocol conversion toggle settings" width="460" />



## Verification & Model Switching

- **Check connection status**: Look at the status light in the bottom-right corner of the Claude Code card. A **green light** indicates a successful API connection. When you send a message in Claude Code, the flowing dot turns **green**, confirming that the API request is active and data is transferring normally.
- **Switch models**: Because model definitions are fully injected, you can switch models directly inside Claude Code without extra model mapping.
- **View requests and usage**: Open **Request Logs** to inspect the Agent, provider, model, status code, input/cache/output tokens, duration, time to first token (TTFT), request endpoint, and protocol conversion details in real time. Hover over an API provider card or the API usage ring to view request counts, token usage, and cache hit rates for that specific provider and API key.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Claude%20Model%20Selection%20and%20Switching.gif?v=8b063feb90cd" alt="Switching injected models directly in Claude Code" width="460" />



## Troubleshooting (Symptom → Check)

- **Failed to fetch models** → Verify that the endpoint URL and API key are correct. If they are accurate and fetching still fails, your local network cannot reach the relay endpoint—configure a local network proxy.
- **Failed to start connection** → Check your local network proxy settings to ensure the target provider endpoint is reachable, and inspect **Runtime Logs** for detailed error messages.
- **Agent status light is not green** → Check the indicator state: gray with an X = not installed, gray = not running, blue = running without an API connection, yellow = signed in with an account (not using a third-party API). Make sure you selected the target provider in the compute pool and clicked **Start Connection**.
- **Errors or unexpected behavior with cross-family models** → Check the **Local Protocol Conversion** toggle for Claude Code. If the relay already converts protocols server-side, disable local conversion and try again, then check the status code and request endpoint in **Request Logs**.
