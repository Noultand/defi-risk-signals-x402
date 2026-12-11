# Autonomous DeFi Risk & Alpha Signal Engine (x402 & MCP)

Low-latency, pay-per-request DeFi security, DEX liquidity depth, whale distribution, MEV sandwich risk, and perpetual funding arbitrage API on **Base**.

Powered by the **x402 HTTP Payment Protocol** (EIP-3009 USDC on Base) and **Model Context Protocol (MCP)**. No API keys, accounts, or subscriptions required.

## Live Endpoints

* **Base URL:** [https://defi-x402-v1.signal-node.workers.dev](https://defi-x402-v1.signal-node.workers.dev)
* **x402 Discovery Manifest:** [https://defi-x402-v1.signal-node.workers.dev/.well-known/x402](https://defi-x402-v1.signal-node.workers.dev/.well-known/x402)
* **MCP Server (HTTP / JSON-RPC 2.0):** [https://defi-x402-v1.signal-node.workers.dev/mcp](https://defi-x402-v1.signal-node.workers.dev/mcp)

## Paid Tools & Pricing (Base USDC)

* **GET /v1/rug-check?token=0x...** (`rug_check` — **$0.01 USDC**): Deep bytecode selector audit, Uniswap V2 / Aerodrome WETH pool depth, and rug-pull risk score.
* **GET /v1/whale-exit?pool=0x...** (`whale_exit` — **$0.02 USDC**): Supply-weighted large holder distribution and outflow velocity alert over 150 blocks.
* **GET /v1/funding-arb** (`funding_arb` — **$0.01 USDC**): Open-interest filtered annualized perpetual funding rate arbitrage spreads.
* **GET /v1/mev-window** (`mev_window` — **$0.005 USDC**): Real-time Base gas congestion, block utilization, and sandwich attack risk window.
* **GET /v1/history?token=0x...** (`token_history` — **$0.05 USDC**): Historical risk score and liquidity trajectory time-series.

## MCP Connection URL

Add `[https://defi-x402-v1.signal-node.workers.dev/mcp](https://defi-x402-v1.signal-node.workers.dev/mcp)` as an HTTP MCP server in your autonomous agent or MCP client configuration.
