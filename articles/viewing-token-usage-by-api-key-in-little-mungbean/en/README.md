[All guides](../../../README.md) · [简体中文](../zh/README.md) · [Website edition](https://mungbean.cc/en/blog/mungbean-token-usage-by-api-key.html)

# Viewing Token Usage by API Key in Little Mungbean

This guide explains how to view request counts, token usage, and cache hits separately by API provider and by individual API Key under the same provider in Little Mungbean. It is intended for developers managing multiple relay or official endpoints who want to track consumption per key.

## Prerequisites

- [Little Mungbean](https://mungbean.cc/) is installed and running (see the [GitHub repository](https://github.com/znnz-api/Little-Mungbean) for source code and version details).
- The endpoints you want to track separately (different providers, or different API Keys under the same provider) are saved as separate API provider cards in the compute pool.
- Target agents such as Codex, Claude, or Antigravity are connected to the corresponding provider card and have sent at least one chat request through the local gateway.

## Steps

1. **Keep a separate card for each API Key and rename with notes**
   In the API provider management area, add different providers or different API Keys under the same provider as separate cards (avoid overwriting the key directly in the same card). Right-click or use the card actions to **rename with a note**, such as the account or purpose of the key, to tell them apart easily.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Provider%20Management.png?v=73e2d7bfc421" alt="API provider management card list" width="460" />



2. **Confirm the target Agent is connected via the local gateway**
   Select the Agent you want to use and the corresponding API provider card, then click to start the connection. A **green light** in the bottom-right corner of the Agent card indicates that the API is connected and requests are routed through the local gateway.

3. **Hover over a provider card to view its usage**
   Hover your cursor directly over an API provider record card to view its **request count**, **token usage**, and **cache hits**.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Provider%20Usage%20on%20Hover.png?v=996aff832a1d" alt="Hover over an API provider card to view request count, token usage, and cache hits" width="460" />



4. **Use the API usage ring to view the currently selected item**
   If an API provider card is currently selected, you can also hover over the **API usage ring** to quickly view the request count, token usage, and cache hits for that selected record.

   

<img src="https://mungbean.cc/imgs/doc/imgs/EN/API%20Usage%20Ring.png?v=419b921c9ecb" alt="Hover over the API usage ring to view usage for the currently selected provider" width="460" />



## Counting Rules and Verification

- **Independent counting dimensions**: Little Mungbean accumulates statistics separately by "different API providers" and "different API Keys under the same API provider." Switching connections between multiple providers or keys will not mix their request counts, token usage, or cache hits.
- **Single-request verification**: To check whether a specific call was counted, open the **request logs** and verify the recorded Agent, provider, model, status code, and input/cache/output token breakdown.
- **Scope of statistics**: The cards and usage ring display request counts, token usage, and cache hits observed by the local gateway. **They are not equivalent to the actual bill on the provider's dashboard**; refer to the corresponding provider console for actual charges and settlement.

## Troubleshooting

- **Symptom: Stats show 0 or do not update when hovering over a card** → **Check**: Confirm the Agent card status light is **green** (API connected) and requests are routed through the Little Mungbean local gateway; open the **request logs** to verify that requests return a normal status code.
- **Symptom: Usage from multiple keys of the same provider is mixed together** → **Check**: Confirm that a separate provider card was created for each API Key. If you previously replaced the API Key directly inside the same card, split them into separate cards and rename each with a note.
