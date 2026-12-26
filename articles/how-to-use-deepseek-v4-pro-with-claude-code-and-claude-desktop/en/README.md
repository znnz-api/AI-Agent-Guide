[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/claude-code-desktop-deepseek-v4-pro.html)

# How to Use deepseek-v4-pro with Claude Code and Claude Desktop

Use **Little Mungbean** ([Project website](https://mungbean.cc/) | [GitHub repository](https://github.com/znnz-api/Little-Mungbean)), an open-source local AI gateway manager, to add `deepseek-v4-pro` from the official API or a third-party provider to Claude Code and Claude Desktop. The gateway can automatically translate between API protocols locally when needed.

## Prerequisites

Before you start, make sure you have the following:

- Download **Little Mungbean** from the project website or GitHub repository above and run it.
- Get an **API endpoint URL** and **API key** from the official API provider or a third-party relay that supports `deepseek-v4-pro`. Replace `<API 接口地址>` and `<API KEY>` in the steps below with your actual values.
- If network access to your provider’s endpoint is restricted, set up a working local proxy before continuing.

## Setup

### 1. Install Claude Code and Claude Desktop

If either Claude Code or Claude Desktop is missing, use the one-click installer in Little Mungbean to install it. If both are already installed, skip this step.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-click installation of Claude Code and Claude Desktop in Little Mungbean" width="460" />



### 2. Enter the API endpoint URL and API key

In the API provider settings, select a provider that offers `deepseek-v4-pro` and enter its `<API 接口地址>` and `<API KEY>`. Little Mungbean automatically saves configurations for multiple providers so you can switch between them later.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering the API endpoint URL and API key" width="460" />



### 3. Fetch the model list and enable `deepseek-v4-pro`

Fetch the model list, confirm that `deepseek-v4-pro` appears, and leave its model card enabled. To keep older or rarely used models out of Claude, click their cards to disable them.

Fetching the model list also checks whether your machine can reach the provider’s API. If the fetch fails, verify the endpoint URL and API key first, then check your local proxy settings.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching the model list and choosing which models to add to Claude" width="460" />



### 4. Configure local protocol conversion if needed

Claude Code and Claude Desktop use the Anthropic Messages protocol by default. Providers for models outside the Claude family, such as `deepseek-v4-pro`, typically use a format like OpenAI Chat Completions. Set the **local protocol conversion** toggle based on what your provider supports:

- **Turn it on** if the provider does not handle protocol conversion on its servers. The gateway translates requests and responses between Anthropic Messages and the upstream format, such as OpenAI Chat Completions or OpenAI Responses, including streaming responses.
- **Turn it off** if the provider already supports Anthropic Messages and handles conversion on its servers. This avoids converting requests and responses twice.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Turning local protocol conversion on or off for the Claude agent" width="460" />



### 5. Connect the provider and add the models

Connect the configured API provider to Claude Code or Claude Desktop. Little Mungbean automatically starts or restarts the selected agent and adds all enabled models to it. A **green light** in the lower-right corner of the agent card confirms that the API is connected.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Green light on the agent card after a successful API connection" width="460" />



### 6. Select `deepseek-v4-pro` in Claude

Once connected, select `deepseek-v4-pro` from the model picker in Claude Code or Claude Desktop and start a conversation.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Claude%20Model%20Selection%20and%20Switching.gif?v=8b063feb90cd" alt="Selecting a model added to Claude from the model picker" width="460" />



## Verification and troubleshooting

### Verify the connection

Send a test prompt in Claude Code or Claude Desktop. As the request goes out, the animated dots turn **green**, indicating that the API request and data transfer are in progress. Then open Little Mungbean’s **request log** and check the agent, provider, model (`deepseek-v4-pro`), status code, token usage, and protocol conversion status for the request.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png?v=27d072ad9560" alt="Checking the model, status code, and protocol conversion status in the request log" width="460" />



### Common issues

- **Startup or model fetch fails**: Verify `<API 接口地址>` and `<API KEY>`. If both are correct and the operation still fails, your machine cannot reach the provider’s endpoint. Configure a local proxy and try again.
- **The status light does not turn green**: Gray means the agent is not installed or is not running. Blue means it is running but not connected to the API. Try connecting again and check the **runtime log** for the specific error.
- **The request returns a protocol or format error**: Check the local protocol conversion toggle from step 4. Turn it off if the provider handles conversion on its servers. Otherwise, turn it on.
