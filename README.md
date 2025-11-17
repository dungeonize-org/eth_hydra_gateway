# ETH Hydra Gateway

**ETH Hydra Gateway** is a multi-headed Ethereum RPC gateway  
designed to provide a single, stable, browser-friendly RPC endpoint.

Ethereum RPC providers frequently suffer from  
congestion, rate limits, temporary outages, and CORS restrictions.  
ETH Hydra Gateway absorbs these issues and exposes  
**one consistent RPC endpoint** to the frontend.

---

## Features (English)

### 🐍 Multi-RPC Failover
The gateway queries multiple Ethereum RPC providers  
(Infura, Alchemy, Cloudflare RPC, etc.) in priority order  
and returns the first successful response.

### 🌐 Full CORS Support
Automatically adds CORS headers, enabling  
**direct RPC calls from any browser environment**.

### 🔒 API Key Protection
API keys are stored on the gateway side,  
keeping them hidden from the frontend.

### ⚡ Stable Transaction Broadcasting
Reduces failures in `eth_sendRawTransaction`  
by broadcasting through multiple RPC providers.

### 🌀 Dungeonize-oriented Design
Inspired by Hydra — the guardian with multiple heads —  
representing multiple paths to the Ethereum network  
and Dungeonize’s “explore the labyrinth” philosophy.

---

## Use Cases (English)

- Lightweight browser wallets (Burner / Temporary Wallets)  
- Smart contract reads  
- Reliable ETH and ERC20 transfers  
- Avoiding CORS issues  
- Shielding frontend from RPC rate limits and downtime  
- Decentralized payment systems in Dungeonize

---
