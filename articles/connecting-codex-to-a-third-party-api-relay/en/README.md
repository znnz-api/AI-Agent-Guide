[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/article-fd7877c4024c4de9a31005a0939a5d74.html)

# Connecting Codex to a Third-Party API Relay

Use the open-source local AI gateway manager [Little Mungbean](https://mungbean.cc/) ([GitHub Repository](https://github.com/znnz-api/Little-Mungbean)) to connect Codex CLI or Codex Desktop to a third-party API relay with automatic model injection and local routing.

## Prerequisites

- **Little Mungbean** downloaded from the official website or repository and running.
- An **Endpoint URL** and **API Key** provided by your third-party API relay.
- Local network access to the target relay endpoint (if a proxy is required, configure your local network proxy first).

---

## Setup Steps

### 1. Install or Check Codex Status

Open Little Mungbean and check the status light in the bottom-right corner of the Codex CLI or Codex Desktop card:

- If it shows a **gray light with an X** (not installed), use Little Mungbean's one-click install feature to install Codex CLI or Codex Desktop.
- If it shows a **gray light** (not running) or a **blue light** (running, API not connected), proceed to the next step.



![Little Mungbean one-click Codex installation screen](https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png)



### 2. Add the Third-Party Relay Endpoint and Key

1. Add a provider configuration in the API Provider management section.
2. Enter the **Endpoint URL** provided by the relay (replace with your actual Base URL / Endpoint) and your **API Key** (replace with your own key).

> **Note**: Little Mungbean automatically saves multiple API provider configurations so you can switch between cards anytime.



![Entering the third-party relay endpoint URL and API Key](https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png)



### 3. Fetch and Filter Models to Inject

1. After entering the endpoint URL and key, run **Fetch Models**.
2. Click individual model cards in the model list to enable or disable injecting them into the Agent (you can disable older or unused models).

> **Note**: Fetching models also verifies connectivity between your local network and the relay endpoint. If fetching fails, check the URL, key, or local proxy settings first.



![Fetching and managing the model list injected into Codex](https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png)



### 4. Configure Local Protocol Conversion as Needed

If the relay serves cross-family models, check the **Local Protocol Conversion** toggle under the corresponding Agent:

| Use Case | Local Protocol Conversion | Reason |
| :--- | :--- | :--- |
| Using cross-family models such as Claude or Gemini in Codex | **Recommended: On** | Bidirectionally converts between Codex request format and upstream model formats (including streaming responses) |
| Using only same-family models, or using Grok | **Recommended: Off** | Grok natively supports OpenAI Responses and requires no conversion |
| The relay server already handles protocol conversion | **Recommended: Off** | Prevents errors caused by duplicate conversion on both client and server |



![Enabling or disabling Local Protocol Conversion as needed](https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png)



### 5. Start Connection and Inject Models

1. Select the target Agent (`Codex CLI` or `Codex Desktop`) in the interface.
2. Select the newly added third-party API provider from the compute pool.
3. Click **Start Connection**. Little Mungbean will automatically launch or restart Codex and inject all enabled models.



![Selecting Codex and the API provider and starting the connection](https://mungbean.cc/imgs/doc/imgs/EN/Start%20Connect%20and%20Inject%20Models.png)



---

## Verify the Connection

Once connected, verify the setup with these three checks:

1. **Check the status light**: The bottom-right corner of the Codex card turns **green**, indicating the API is connected. When sending a chat request, the flowing dot turns **green**, indicating traffic is routing through the local gateway.



![Agent status light turns green after a successful connection](https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png)



2. **Test switching models**: Switch directly between injected models inside Codex and send a test message (unlike mapping-based setups, full injection lets you switch models directly inside the Agent).



![Switching directly between injected models in Codex](https://mungbean.cc/imgs/doc/imgs/EN/Codex%20Model%20Selection%20and%20Switching.gif)



3. **Inspect request logs**: Open Little Mungbean's **Request Logs** and verify that the Agent, provider, model, status code, token usage, latency, time to first token (TTFT), and request endpoint look normal.



![Verifying status codes, tokens, and request endpoints in Request Logs](https://mungbean.cc/imgs/doc/imgs/EN/Request%20Logs.png)



---

## Troubleshooting

| Symptom | What to Check |
| :--- | :--- |
| **Failed to fetch models** | 1. Verify that the entered endpoint URL and API Key are correct.<br>2. If the credentials are valid, check your local network proxy settings to ensure the machine can reach the relay endpoint. |
| **Failed to start connection** | Check your local network proxy configuration and confirm your current network environment can access the API provider. |
| **Unsure of current Agent status** | Check the status light in the bottom-right corner of the card: **gray** (not installed or not running), **blue** (running, API not connected), **green** (API connected), **yellow** (logged into account). |
| **Errors or no response when calling cross-family models** | Check the **Local Protocol Conversion** toggle for the corresponding Agent: turn it on for cross-family models like Claude or Gemini, and turn it off if the relay already performs server-side conversion to avoid duplicate conversion. Check **Runtime Logs** and **Request Logs** for detailed error messages. |
