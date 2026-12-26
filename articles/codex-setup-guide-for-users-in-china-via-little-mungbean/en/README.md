[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/codex-setup-in-china.html)

# Codex Setup Guide for Users in China (via Little Mungbean)

To use Codex (both Codex CLI and Codex Desktop) in China, use **Little Mungbean**, a local AI gateway manager, to install the client in one click and connect third-party relay APIs or official endpoints/accounts without manual environment variable or config file edits.

## Prerequisites

* **Get the tool**: Download and install Little Mungbean (a free, open-source, lightweight local gateway) from the [Little Mungbean Official Site](https://mungbean.cc/) or [GitHub Repository](https://github.com/znnz-api/Little-Mungbean).
* **API / Account Source (choose one)**:
  * An **API Endpoint** and **`API KEY`** from an official or third-party relay provider.
  * An active **OpenAI account** (if using official account quota).
* **Network**: Your machine must be able to reach the target provider or official endpoint. Configure a local proxy beforehand if direct connection fails.

---

## Setup Steps

### 1. One-Click Install Codex

Select the client you need in Little Mungbean. Both **Codex CLI** and **Codex Desktop** support one-click installation with no manual runtime setup.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-click install Codex client" width="460" />



### 2. Configure Provider or Account

Choose one of the following options based on your source:

#### Option A: Connect Official or Third-Party API (Recommended for Relay Users)

1. In API Provider Management, enter the **API Endpoint** and **`API KEY`** provided by your vendor.

```text
接口地址：<替换为官方或第三方中转提供的 Endpoint URL>
API KEY ：<替换为对应的密钥>
```



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Enter API Endpoint and API KEY" width="460" />



2. Run **Fetch Models**. Once fetched, click any model card to toggle whether it is injected into the Agent (you can disable legacy or unused models).
   * **Connectivity note**: Fetching models also verifies that your local network can reach the provider's endpoint.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetch and filter models to inject" width="460" />



#### Option B: Add or Import an OpenAI Account

If you use official account quota, add or import multiple **OpenAI accounts** in Account Management. Hover over an account card or check its quota ring to view remaining quota and reset countdown.

### 3. Start Connection and Inject Models

1. Select the target **Codex** Agent (Codex CLI or Codex Desktop).
2. Select the configured **API Provider** or matching **OpenAI Account** from the resource pool.
3. Click **Start Connection**. Little Mungbean automatically launches or restarts Codex and injects the full list of enabled models into the client.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Agent status light turns green after connecting and injecting models" width="460" />



### 4. Verify Connection and Status

After connecting, check the **status light** and **activity dot** at the bottom-right of the Codex Agent card:

| Indicator | State | Meaning |
| :--- | :--- | :--- |
| **Status Light** | Green | API connected; ready to chat via local gateway |
| **Status Light** | Yellow | Account logged in |
| **Status Light** | Blue | Agent running, but no API connected or account logged in |
| **Status Light** | Gray | Not installed or not running |
| **Activity Dot** | Green | API request in progress; transferring data |
| **Activity Dot** | Black / Yellow | No data transfer (disconnected or account-only login) |

### 5. Switch Models and Cross-Family Protocol Translation (Optional)

* **Switch models**: Because the full model list is injected, switch between available models directly inside Codex.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Codex%20Model%20Selection%20and%20Switching.gif?v=ec909df315a1" alt="Select and switch injected models directly in Codex" width="460" />



* **Local protocol translation**: Little Mungbean supports bidirectional local translation across OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini GenerateContent (including streaming), with an independent toggle per Agent.
  * **Enable when**: Using cross-family models such as Claude or Gemini in Codex.
  * **Disable when**: Using same-family models only, Grok models with native OpenAI Responses support, or providers that already handle protocol translation server-side (to avoid double translation issues).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Toggle local protocol translation for Codex as needed" width="460" />



---

## Troubleshooting

| Symptom | What to Check |
| :--- | :--- |
| **Failed to fetch models** | 1. Verify that the API Endpoint and `API KEY` are entered correctly.<br>2. If credentials are correct, your machine cannot reach the provider endpoint—check and configure your local network proxy. |
| **Failed to start connection** | Check your local proxy settings and confirm connectivity to the selected API provider or official endpoint. |
| **Agent card shows a gray or blue light** | Confirm one-click installation is complete, select a provider/account from the resource pool, and click **Start Connection**. |
| **Chat errors or unresponsive model** | Open **Runtime Logs** to inspect error details, and check **Request Logs** to verify that the status code, request endpoint, and protocol translation state match your provider's requirements. |
