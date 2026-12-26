[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/claude-code-desktop-kimi-k3.html)

# How to Use kimi-k3 in Claude Code and Claude Desktop

To use `kimi-k3` in Claude Code or Claude Desktop, you can use **Little Mungbean** ([Website](https://mungbean.cc/) | [GitHub](https://github.com/znnz-api/Little-Mungbean)), a free, open-source local AI gateway manager. It injects third-party API model lists directly into Claude and handles cross-family protocol translation locally.

## Scope & Prerequisites

- **Supported tools**: Claude Code (CLI), Claude Desktop.
- **Required software**: **Little Mungbean** installed (download from the GitHub repo or website above).
- **API access**: An official or third-party proxy endpoint that supports `kimi-k3`, along with your API key.

## Setup Steps

### 1. Install the target Agent (skip if already installed)

If Claude Code or Claude Desktop isn't installed yet, open Little Mungbean and click the one-click install button on the corresponding card.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-click installation for Claude Code and Claude Desktop in Little Mungbean" width="460" />



### 2. Add an API provider supporting kimi-k3

In Little Mungbean's API provider settings, add a new provider and enter your endpoint URL and API key (replace the placeholders below with your actual values):

- **Endpoint URL**: `<提供 kimi-k3 的接口地址>`
- **API Key**: `<你的 API KEY>`



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering the official or third-party endpoint URL and API key" width="460" />



### 3. Fetch models and enable kimi-k3 injection

After saving, click **Fetch Models** and confirm that `kimi-k3` appears in the list.

Little Mungbean lets you toggle injection per model. Keep `kimi-k3` enabled, and turn off any older or unused models to keep your model list clean.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching the model list and enabling injection for the target model" width="460" />



> **Tip**: Fetching models also tests your local connection to the API provider. If it fails, your endpoint URL or API key may be incorrect, or your network cannot reach the endpoint directly—check your settings or configure a local proxy.

### 4. Enable local protocol translation if needed

Claude uses the `Anthropic Messages` protocol by default. When connecting to cross-family models like `kimi-k3`, decide whether to enable **Local Protocol Translation** for the Agent based on your upstream API's format:

- **Enable**: If the upstream API uses OpenAI Chat Completions, OpenAI Responses, or another non-Anthropic format, turn on local protocol translation. Little Mungbean will translate Claude's requests and streaming responses bidirectionally in the local gateway.
- **Keep off**: If your proxy or provider already handles Anthropic protocol adaptation on the server side, leave this off to avoid double translation.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Toggling local protocol translation for Claude as needed" width="460" />



### 5. Connect and switch models

Select the API provider you just configured for Claude Code or Claude Desktop, then click Start or Connect. Little Mungbean will launch (or restart) the Agent and inject all enabled models.

When the status light in the bottom-right corner of the Agent card turns **green**, the Agent is connected to the local gateway and API.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Connection succeeded with a green status light on the Agent card" width="460" />



Unlike model-mapping workarounds, Little Mungbean injects model definitions directly into the Agent. Once connected, simply select `kimi-k3` from the model menu in Claude Code or Claude Desktop to start chatting.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Claude%20Model%20Selection%20and%20Switching.gif?v=8b063feb90cd" alt="Selecting the injected model directly in Claude" width="460" />



## Verification & Troubleshooting

### Verify that requests are going through

Send a test prompt in Claude, then check two indicators in Little Mungbean:

1. **Status light & flowing dot**: While a request is in flight, the Agent's flowing dot turns **green** (API request transmitting), and the bottom-right corner stays **green** (API connected).
2. **Request logs**: Open the Request Logs panel to inspect the matched Agent, provider, model name (confirm it is `kimi-k3`), HTTP status code, protocol translation status, and input/output/cached token counts in real time.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Checking model name, status code, and protocol translation in Request Logs" width="460" />



### Troubleshooting

- **Failed to start/connect or status light isn't green**: A gray light means the Agent is not installed or not running; a blue light means it is running without an API connection. If connection fails, check your local network proxy settings to ensure your machine can reach the configured API endpoint.
- **Chat errors or unparseable responses**: Check the status code and protocol translation status in Request Logs. If the upstream API uses an OpenAI format and local protocol translation is off, enable it and try again. If the provider already handles translation server-side, turn local translation off.
