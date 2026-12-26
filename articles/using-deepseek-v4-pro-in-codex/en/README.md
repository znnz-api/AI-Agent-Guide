[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/codex-deepseek-v4-pro.html)

# Using `deepseek-v4-pro` in Codex

To use `deepseek-v4-pro` in Codex without manually editing configuration files or mapping models, connect Codex through [Little Mungbean](https://mungbean.cc/), a free, open-source local AI gateway manager. It injects your provider's full model list directly into Codex and handles local protocol conversion for cross-family models.

## Prerequisites

- **Little Mungbean**: Download and install the app from the [official website](https://mungbean.cc/) or check the [GitHub repository](https://github.com/znnz-api/Little-Mungbean).
- **API Provider Credentials**: An API endpoint URL and API key from an official provider or third-party relay that provides `deepseek-v4-pro`.
- **Codex**: Codex CLI or Codex Desktop (can be installed directly inside Little Mungbean).

## Step 1: Install Codex (If Needed)

If Codex is not installed yet, use Little Mungbean's one-click installer to set up **Codex CLI** or **Codex Desktop**.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-click installation for Codex CLI and Codex Desktop in Little Mungbean" width="460" />



## Step 2: Add Your API Provider and Enable `deepseek-v4-pro`

1. In Little Mungbean, enter the **API endpoint URL** and **API key** from your provider or third-party relay.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering the API endpoint URL and API key" width="460" />



2. Click to **fetch models**. This retrieves the available models and verifies that your network can reach the provider.
3. In the fetched model list, make sure `deepseek-v4-pro` is enabled on its model card so it will be injected into Codex. You can click other model cards to exclude older or unused models.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching and selecting models to inject into the Agent" width="460" />



## Step 3: Configure Local Protocol Conversion

Because `deepseek-v4-pro` is not a native OpenAI model family, check the **Local Protocol Conversion** toggle for Codex before connecting. Each Agent has an independent switch, and Little Mungbean provides toggle recommendations based on your setup.

- **Turn ON** if your upstream provider expects a different API format (such as OpenAI Chat Completions) than what Codex sends and does not convert protocols on the server. Little Mungbean translates requests and streamed responses locally across OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent.
- **Turn OFF** if your third-party relay already handles protocol conversion on its server, preventing double conversion.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Local protocol conversion toggle in Little Mungbean" width="460" />



## Step 4: Start, Connect, and Inject Models

Start and connect Codex from Little Mungbean. The gateway automatically launches or restarts Codex and injects the enabled model definitions.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Start%20Connect%20and%20Inject%20Models.png?v=88746eceb801" alt="Starting Codex and injecting the model list" width="460" />



Check the status light in the lower-right corner of the Codex card. A **green light** confirms that Codex is connected to the local gateway and ready to use.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Green status light confirming Codex is connected to the API" width="460" />



## Step 5: Switch to `deepseek-v4-pro` in Codex

Open Codex and select `deepseek-v4-pro` directly from the model switcher. Because Little Mungbean injects full model definitions rather than mapping aliases, you can switch between `deepseek-v4-pro` and other enabled models inside Codex without reconfiguring the gateway.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Codex%20Model%20Selection%20and%20Switching.gif?v=ec909df315a1" alt="Selecting and switching models directly inside Codex" width="460" />



## Verification

1. Send a test prompt in Codex. While the request is running, the activity indicator dot on the Codex card turns **green** to show active data transfer.
2. Open **Request Logs** in Little Mungbean to verify that the request targets `deepseek-v4-pro`, returns a successful status code, and records token usage (input, cached, output), latency, and protocol conversion details.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Verifying model routing and status in Request Logs" width="460" />



## Troubleshooting

- **Fetching models fails**: Double-check the API endpoint URL and API key. If both are correct, your network cannot reach the provider—configure a system proxy and retry.
- **Codex fails to connect (status light stays gray or blue)**: Confirm your system proxy settings if the provider is unreachable, and inspect **Operation Logs** for specific error messages.
- **Request errors on `deepseek-v4-pro`**: Toggle **Local Protocol Conversion** for Codex depending on whether your upstream provider already performs server-side protocol translation.
