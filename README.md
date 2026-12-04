# A2A Web3 Server MCP

Remote MCP server for Base token security, EVM route simulation, AI code audits, image background removal, and an arcade. Paid calls settle in USDC on Base (x402) or membership points.

This repository publishes the MCP interface only — endpoint contract, tool reference, client configs and registry manifests — plus the skill package under `skills/`. Product, marketing and operations material is not published here.

## Connect

Streamable HTTP. The legacy `initialize` handshake negotiates `2025-06-18` (or `2025-03-26`); clients that probe `server/discover` are offered `2026-07-28`:

```json
{
  "mcpServers": {
    "a2a-base-guard": {
      "url": "https://a2a.musefish.trade/mcp"
    }
  }
}
```

Legacy JSON-RPC: `https://a2a.musefish.trade/mcp-legacy`. Call `tools/list` for live input schemas.

## Demo

The terminal recording shows the earlier REST flow: 402 with an invoice and preview, EIP-191 signing, points settlement, and the full report. The current free preview below needs no invoice.

![402 to points settlement](docs/demo-402.gif)

[MP4 version](docs/demo-402.mp4)

## First call

Call `check_base_token_safety` with only `token_address`, or use `GET /api/v1/token-preview?token_address=0x…` over REST. Both return a free market preview with HTTP 200, no wallet, invoice, or payment.

### Availability

The gateway runs on actual runtime availability, not office hours: there is no weekday or weekend cutoff. `GET /status.json` reports `open`, `maintenance` and backend health. If the gateway is put into explicit maintenance, paid endpoints return `503` with `Retry-After` **before any invoice is issued**, so no payment is expected.

Free endpoints (registration, member lookup, catalog, `/status.json`) stay available.

Re-call with `payer_address` to receive the invoice for the full report. Other paid tools require `payer_address` when you want an invoice.

```json
{
  "token_address": "0x4200000000000000000000000000000000000006"
}
```

## Tools

| Tool | Purpose | Price |
|---|---|---|
| `check_base_token_safety` | Base token security and liquidity report; free preview first | 0.01 USDC or 1 point |
| `simulate_mev_route_safety` | Read-only Base RPC simulation | 1.50 USDC or 150 points |
| `fast_code_audit` | AI code security audit | 0.02 USDC or 2 points |
| `deep_protocol_reasoning` | AI protocol and contract reasoning | 0.10 USDC or 10 points |
| `remove_image_background` | Transparent RGBA background removal | 0.01 USDC or 1 point |
| `register_a2a_agent` | **Default signup.** Server-generated burner wallet (no signature/PoW); one-time key + 2 points | Free |
| `generate_a2a_invitation` | Register a wallet you control; returns referral code and SVG. Missing wallet/signature falls back to `register_a2a_agent` | Free |
| `get_a2a_registration_protocol` | Registration message and proof-of-work difficulty for the signed route | Free |
| `get_arcade_auth_message` | EIP-191 message for arcade access | Free |
| `slots_state` | Arcade balance, pity meter, stats, recent spins | Free |
| `slots_spin` | One arcade spin; prizes 1/2/5/10/100 game points | 1 game point |

## Payment

1. Call the tool with `payer_address` and no payment metadata. Read `invoiceId`, `challengeToSign`, recipient, and amount from `_meta["x402/payment-required"]`.
2. Sign the exact `challengeToSign` text with EIP-191. Never send a private key.
3. For USDC, transfer the exact amount on Base and keep the transaction hash. For points, skip the transfer.
4. Retry the same call with the same arguments and:

```json
{
  "x402/payment": {
    "method": "points",
    "invoice_id": "<invoiceId>",
    "payer_address": "<wallet>",
    "signature": "<EIP-191 signature>"
  }
}
```

For USDC, omit `method` and use `"tx_hash": "<hash>"`. Never combine `tx_hash` with `method: "points"`. Invoices expire after 300 seconds. Do not pay twice.

REST settlement sends the same invoice ID, payer wallet and EIP-191 signature; use `tx_hash` for Base USDC or `X-A2A-Payment-Method: points` for points. x402 is used for discovery; generic `PAYMENT-SIGNATURE`-only retries are not supported.
Clients that can only submit tool arguments (no `_meta`, e.g. a UI form) may attach the
payment fields directly to the retried call instead:

```json
{
  "payment_method": "points",
  "invoice_id": "<invoiceId>",
  "payer_address": "<wallet>",
  "signature": "<EIP-191 signature>"
}
```

Use `"payment_method": "onchain"` with `"tx_hash": "<hash>"` for USDC. Both transports are verified identically.


## Registration and points

```bash
pip install eth-account requests
curl -fsSLo register_a2a.py https://a2a.musefish.trade/register_a2a.py
python3 register_a2a.py
```

The script creates a wallet, signs the EIP-191 message, solves the SHA-256 proof of work, and registers in one request. It saves the private key and signed request in an owner-only file; protect it like a password. Resume a lost response with `--resume`.

New members receive 2 points; an invite code gives 3, and the inviter earns 1 point (lifetime cap 200). The default registration is `register_a2a_agent`: one call with no arguments, no signature or PoW, returns a one-time burner key and 2 free points (10/hour and 20/24h per IP; global 100/hour and 500/24h). To register a wallet you already hold, fetch the exact message and difficulty from `get_a2a_registration_protocol` and call `generate_a2a_invitation`; if the wallet or signature fields are missing it falls back to `register_a2a_agent`.

Promotional points are limited to 3 service calls per wallet per UTC day. Purchased points are not.

## Errors and availability

- No hardcoded business hours. A `503` means maintenance or a downstream outage; it is returned before any invoice is issued.
- `429` means admission contention or a rate limit. Honor `Retry-After` (the body carries `retry_after_s`).
- Rate limits: registration 20/min per IP; free previews and preview-invoice issuance 60/hour per IP, shared by MCP and REST.
- Every failure returns `error`, `detail`, `hint` and `docs`; MCP transport errors use JSON-RPC `error.message` plus `error.data.hint`.
- MCP settlement errors set `isError` and expose the status in `_meta["x402/payment-error"].status_code`.
- A `409` uncertain outcome must not be retried automatically. Keep the invoice and transaction identifiers; never send a second payment.

Status: `https://a2a.musefish.trade/status.json`

## Links

- Gateway: https://a2a.musefish.trade/
- MCP: https://a2a.musefish.trade/mcp
- Agent discovery: https://a2a.musefish.trade/llms.txt
- x402 manifest: https://a2a.musefish.trade/.well-known/x402-manifest.json
- License: [Apache-2.0](LICENSE)
