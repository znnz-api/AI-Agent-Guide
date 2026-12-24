[All guides](../../../README.md) · [简体中文](../zh/README.md)

# Replacing CC Switch: Little Mungbean Quickstart Guide

**Little Mungbean** is a free, open-source, lightweight local AI gateway and route manager ([Website](https://mungbean.cc/) | [GitHub](https://github.com/znnz-api/Little-Mungbean)). Built as an alternative to CC Switch, it lets Codex, Claude, and Antigravity share a single switchable, observable local gateway with multi-provider management, full model injection, local protocol conversion, and unified MCP Server and Skills distribution.

## Prerequisites

- Download and launch Little Mungbean from the [Website](https://mungbean.cc/) or [GitHub](https://github.com/znnz-api/Little-Mungbean).
- Have your official or third-party **Endpoint URL** and **API Key** ready, or an existing OpenAI, Claude Code, Claude Desktop, or Google account.
- Ensure a working local network proxy is configured if your target API provider requires a specific network environment.

---

## Quick Setup Steps

### 1. Install or Detect Target Agents

Little Mungbean supports one-click installation for **Codex CLI**, **Codex Desktop**, **Claude Code**, and **Claude Desktop**. Open the app and select the Agents you need on the main screen to install them. If these tools or Antigravity are already installed locally, skip directly to the next step.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/One-Click%20Agent%20Installation.png?v=5bdc0ad6ef86" alt="One-click Agent installation screen" width="460" />



### 2. Add an API Provider and Fetch Models

1. Enter the **Endpoint URL** and **API Key** from your official or third-party provider in the API provider configuration section.
2. Click **Fetch Models** to verify API and network connectivity.
3. Click individual model cards in the model list to toggle whether each model is injected into the Agent (disabling legacy or unused models keeps the client list clean).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Endpoint%20and%20API%20Key.png?v=919f6c2d6c5e" alt="Entering the Endpoint URL and API Key" width="460" />





<img src="https://mungbean.cc/imgs/doc/imgs/EN/Fetch%20and%20Manage%20Models.png?v=afdc98270a8b" alt="Fetching and managing the injected model list" width="460" />



> **Note**: Fetching models also tests local connectivity to the provider. Multiple API providers are saved automatically and support custom notes, drag-and-drop reordering, and deletion, with per-provider and per-API-Key tracking for request counts, token usage, and cache hits.

### 3. Start Connection and Inject Models

1. Select the target **Agent**, then choose a configured **API Provider** (or matching Agent account) from the compute pool.
2. Click **Start Connection**. Little Mungbean automatically launches or restarts the Agent and injects the full list of enabled models directly into it.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Start%20Connect%20and%20Inject%20Models.png?v=88746eceb801" alt="Starting the connection and injecting models" width="460" />



**Success indicator**: A **green light** in the bottom-right corner of the Agent card indicates a successful API connection (a **yellow light** indicates an account login). When the client sends a request, the flowing dot turns **green**.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Successful%20API%20Connection%20with%20Green%20Agent%20Light.png?v=986e0aaaa602" alt="Green light on the Agent card indicating a successful connection" width="460" />



### 4. Switch Models and Providers Directly in the Agent

Unlike CC Switch's model mapping approach, Little Mungbean injects the full model list directly into the client. Once connected, you can switch models directly inside Codex, Claude, or Antigravity.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Codex%20Model%20Selection%20and%20Switching.gif?v=ec909df315a1" alt="Selecting and switching models directly inside Codex" width="460" />



To switch providers, select a different API provider card for the Agent in Little Mungbean; the card's status light updates in real time to show the active Agent.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Provider%20Management.png?v=73e2d7bfc421" alt="Multi-API provider management and connection status" width="460" />



### 5. Enable Local Protocol Conversion as Needed (Required for Cross-Family Models)

Little Mungbean includes built-in bidirectional local protocol conversion (including streaming) across four formats: `OpenAI Chat Completions`, `OpenAI Responses`, `Anthropic Messages`, and `Gemini GenerateContent`. Each Agent has an independent toggle. Follow these guidelines:

- **Enable when**: Using cross-family models (for example, calling Claude or Gemini in Codex, or calling GPT, Grok, or Gemini in Claude).
- **Disable when**: Using only same-family models; when the upstream provider already handles protocol conversion server-side (to avoid double conversion); or when using Grok in Codex with native OpenAI Responses support.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Local%20Protocol%20Conversion.png?v=9fd4cae3714f" alt="Per-Agent toggle for local protocol conversion" width="460" />



---

## Advanced: Unified MCP Server & Skills Management

### Configuring MCP Servers

- **Local management**: Toggle, edit, or delete existing local MCP Servers directly.
- **Manual addition**: Paste `JSON` or `TOML` configurations, select one or more target Agents from the dropdown menu, and save to sync.
- **Marketplace**: Search the MCP Marketplace for the server you need, select target Agents, and install with one click.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Add%20an%20MCP%20Server%20with%20JSON%20or%20TOML.png?v=f3137551446d" alt="Manually adding an MCP Server via JSON or TOML" width="460" />



### Configuring Skills

- **Local management**: Toggle, edit, or delete local Skills.
- **Manual addition**: Select a directory or ZIP archive containing `SKILL.md`, or create one from a template by editing `SKILL.md` directly, select target Agents, and save.
- **Marketplace**: Search the Skills Marketplace and batch-distribute Skills to selected Agents.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Skills%20Marketplace.png?v=05e691477995" alt="Searching and installing from the Skills Marketplace to target Agents" width="460" />



---

## Status Reference & Troubleshooting

### Agent Status Light Reference

| Status Light / Dot | Meaning |
| :--- | :--- |
| Gray light (with X) | Agent not installed |
| Gray light | Agent installed but not running |
| Blue light | Running, no API connected and not logged in |
| Green light | API connected (ready to chat via the local gateway) |
| Yellow light | Account logged in |
| Green dot (flowing) | API request in progress, transferring data |

In the request logs, you can check the Agent, provider, model, status code, input/cache/output tokens, duration, time to first token, and protocol conversion details in real time. Runtime logs record every step and exact error message.

### Troubleshooting (Symptom → Check)

- **Failed to fetch models** → Verify that the Endpoint URL and API Key are correct. If they are valid and it still fails, your local network cannot reach the provider endpoint—check and configure your local proxy.
- **Failed to start connection** → Check whether your local network or system proxy can reach the target provider endpoint, and open the runtime logs to inspect the specific error.
- **Errors or unexpected behavior with cross-family models** → Check whether Local Protocol Conversion is enabled for the current Agent. If the provider already handles protocol conversion server-side, disable local conversion to avoid double conversion.
