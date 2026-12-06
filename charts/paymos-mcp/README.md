# Paymos MCP Server Helm Chart

Deploy the official [Paymos MCP Server](https://paymos.io/docs/mcp) (`@paymos/mcp`) on Kubernetes to connect AI agents and automation workflows to the [Paymos](https://paymos.io) stablecoin payment gateway.

## About Paymos

[Paymos](https://paymos.io) is a B2B custodial crypto payment gateway for accepting **USDT, USDC, USD1, DAI, and gold-backed XAUT** across **13 live mainnet networks** (Ethereum, TRON, BNB Smart Chain, Polygon, Arbitrum, Optimism, Base, TON, Avalanche, Solana, NEAR, Sui, and Plasma) with payouts across 11 networks.

- **Transparent pricing**: 1.0% per settled invoice (0.3% Enterprise on request), 0% Paymos withdrawal fee (network gas only) — see [Paymos Pricing](https://paymos.io/pricing).
- **191 MCP tools**: Create invoices, inspect balances, verify webhooks, manage payment channels, and run Sandbox payment simulations.
- **Documentation & SDKs**: [API Overview](https://paymos.io/docs/overview), [MCP Docs](https://paymos.io/docs/mcp), [Supported Currencies](https://paymos.io/docs/supported-currencies), and [Official Server SDKs](https://paymos.io/docs/server-sdks).

## Prerequisites

- Kubernetes 1.24+
- Helm 3.12+
- A Paymos Sandbox or Production API key pair from [app.paymos.io](https://app.paymos.io)

## Installation

```bash
helm repo add paymos https://paymos-labs.github.io/helm-charts
helm repo update
helm install paymos-mcp paymos/paymos-mcp
```

## Configuration

Create a Kubernetes Secret containing `PAYMOS_API_KEY_ID` and `PAYMOS_API_SECRET`, then pass `env.existingSecret`:

```bash
kubectl create secret generic paymos-credentials \
  --from-literal=PAYMOS_API_KEY_ID=your_key_id \
  --from-literal=PAYMOS_API_SECRET=your_secret

helm upgrade --install paymos-mcp paymos/paymos-mcp \
  --set env.existingSecret=paymos-credentials \
  --set env.PAYMOS_ENV=production
```

## Links

- Website: https://paymos.io
- Documentation: https://paymos.io/docs/overview
- MCP Server Guide: https://paymos.io/docs/mcp
- Source Repository: https://github.com/Paymos-labs/mcp
- Support: support@paymos.io
