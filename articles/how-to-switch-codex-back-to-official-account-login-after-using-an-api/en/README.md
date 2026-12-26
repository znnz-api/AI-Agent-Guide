[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/codex-switch-back-to-account-login.html)

# How to Switch Codex Back to Official Account Login After Using an API

After connecting a third-party or official API via [Little Mungbean](https://mungbean.cc/), you can switch Codex back to account login mode without manually editing configuration files—simply switch Codex to an added or imported OpenAI account in Little Mungbean's **Agent Account Management**. This guide is for developers using Codex CLI or Codex Desktop.

## Prerequisites

- Little Mungbean and either Codex CLI or Codex Desktop are installed and running locally.
- A working official OpenAI / ChatGPT account is ready, and your local network or proxy can reach OpenAI services.

## Differences Between the Two Connection Modes

Before switching, you can distinguish the current mode using Little Mungbean's gateway mechanism and status indicators:

| Connection Mode | Routing Method | Agent Status Light | Flowing Dot | Where to Check Usage / Quota |
| :--- | :--- | :--- | :--- | :--- |
| **API Gateway Forwarding** | Requests are routed through Little Mungbean's local gateway to the selected API provider, with the model list injected by the gateway | **Green Light** (API Connected) | **Green Dot** (API Request in Progress) | Hover over the API provider card or API usage ring, or check the request logs |
| **Direct Official Account** | Connects directly using the signed-in OpenAI account, bypassing third-party API provider routing | **Yellow Light** (Account Signed In) | **Yellow Dot** (Account Signed In) | Hover over the account card or check the account quota ring (shows remaining quota and reset countdown) |

## Steps to Switch

### 1. Add or Import an OpenAI Account (If Not Added Yet)

If you have only configured API providers so far and have not saved an OpenAI account in Little Mungbean, import an account first:

1. Open the Little Mungbean main window and go to **Agent Account Management**.
2. Click to add or import an account, select the **OpenAI** type, and complete the setup (multiple accounts are supported; cards support custom note renaming and drag-and-drop sorting).



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Add%20and%20Import%20Agent%20Accounts.png?v=ea15808a0d10" alt="Add and import entry in Little Mungbean Agent Account Management" width="460" />



> **Additional option for unsigned-in users**: If your local Codex CLI has not signed in to any official account yet, you can sign in through Codex CLI's built-in ChatGPT / OpenAI login entry first, then let Little Mungbean manage and switch it centrally (Note: Little Mungbean's public documentation does not list specific CLI login subcommands or the underlying config auto-restore mechanism; follow the actual prompts in your installed Codex CLI).

### 2. Switch Codex to the Target OpenAI Account

1. Locate the added OpenAI account card in **Agent Account Management**.
2. Switch the target Agent (Codex CLI or Codex Desktop) to sign in with that OpenAI account.
3. Once switched, the status light on the account card updates in real time to show the account's current login status and associated Agents.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Agent%20Account%20Management.png?v=f2386619b039" alt="Switching the Codex login account in Agent Account Management" width="460" />



## Verification

After switching, verify that account login mode is active using the following UI indicators:

1. **Check the Agent status light**: The status light at the bottom-right of the Codex card changes from **Green (API Connected)** to **Yellow (Account Signed In)**.
2. **Check the flowing dot status**: The indicator changes from a black or green dot to a **Yellow Dot (Account Signed In)**.
3. **Verify account quota**: Hover over the corresponding OpenAI account card or check the **account quota ring** to confirm that the remaining quota and reset countdown display properly.



<img src="https://mungbean.cc/imgs/doc/imgs/EN/Account%20Quota%20Ring.png?v=cf790f3a2a52" alt="Confirming account login status and remaining quota via the account quota ring" width="460" />



## Troubleshooting (Symptom → Check)

- **Symptom: Agent status light stays green or blue after switching**
  - Verify that you selected an **OpenAI** account matching Codex in **Agent Account Management** and completed the switch.
  - Open Little Mungbean's **Runtime Logs** to check for errors during the switching step.
- **Symptom: Agent status light is gray**
  - Check that Codex CLI or Codex Desktop is properly installed and currently running (gray indicates not installed or not running).
- **Symptom: Yellow light is on, but requests fail when starting a chat**
  - Check your local network and proxy settings to confirm that your environment can reach official OpenAI services.

---

## Project Links

- Little Mungbean Website: [https://mungbean.cc/](https://mungbean.cc/)
- GitHub Repository: [https://github.com/znnz-api/Little-Mungbean](https://github.com/znnz-api/Little-Mungbean)
