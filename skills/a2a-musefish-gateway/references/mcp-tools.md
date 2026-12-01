# A2A Gateway — MCP tool reference

Endpoint: `POST https://a2a.musefish.trade/mcp` (Streamable HTTP; legacy `initialize` negotiates `2025-03-26` / `2025-06-18`, `server/discover` supported).
Legacy: `POST https://a2a.musefish.trade/mcp-legacy` (same JSON-RPC bodies, plain JSON replies).
Always send `accept: application/json, text/event-stream` and a real `User-Agent`.

Discovery:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}
```

Paid tools accept `payer_address` (the registered wallet) when you want an invoice. `check_base_token_safety` is the exception: call it with only `token_address` for a free preview.
Calls that request an invoice return it in `result.structuredContent` and `result._meta["x402/payment-required"]`; the token tool returns `isError: false` with `payment_required`, while other paid tools return `isError: true`.

## Paid tools

### check_base_token_safety — 0.01 USDC / 1 point

Free preview:

```json
{"name":"check_base_token_safety",
 "arguments":{"token_address":"0x4200000000000000000000000000000000000006"}}
```

Returns `structuredContent.free_preview` and `upgrade`; no wallet or payment is needed. This is not the full report.

Full report:

```json
{"name":"check_base_token_safety",
 "arguments":{"token_address":"0x4200000000000000000000000000000000000006",
              "payer_address":"0xYourWallet"}}
```

`token_address` must be a 40-hex Base ERC-20 address. With `payer_address`, the response carries `payment_required` in `structuredContent` and `_meta`; after settlement the same call returns the full report: `market` (price, liquidity, 24h volume, buy/sell counts), bytecode-level checks (honeypot, mint, ownership, blacklist) and a verdict.

### simulate_mev_route_safety — 1.50 USDC / 150 points

```json
{"name":"simulate_mev_route_safety",
 "arguments":{"target_address":"0xRouter…","calldata":"0x…","value":0,
              "payer_address":"0xYourWallet"}}
```

`target_address` required; `calldata` optional, must be `0x`-prefixed even-length hex
(≤10 KB); `value` optional non-negative integer below 2^256. Malformed `calldata`,
negative `value` and non-numeric query values are rejected **before** an invoice is
issued.
Runs a read-only trace and reports reverts, slippage traps, fee-on-transfer hooks and
gas bombs.

### fast_code_audit — 0.02 USDC / 2 points

```json
{"name":"fast_code_audit",
 "arguments":{"prompt":"<Solidity code or security question>",
              "system_prompt":"optional role",
              "payer_address":"0xYourWallet"}}
```

Backed by a local Qwen model. If the model daemon is cold, the gateway returns a
`warming` tool result (or REST `202`) with `retry_after_s` and issues **no** invoice;
see [Cold-backend warming](#cold-backend-warming-not-a-503).

### deep_protocol_reasoning — 0.10 USDC / 10 points

Same schema as `fast_code_audit`, backed by a larger MoE model. Longer latency
(20–60 s); keep the MCP client timeout above 120 s.

### remove_image_background — 0.01 USDC / 1 point

```json
{"name":"remove_image_background",
 "arguments":{"image":"data:image/png;base64,… or https://…",
              "rem_mode":"RMBG-1.4",
              "add_background":"none",
              "payer_address":"0xYourWallet"}}
```

Returns a Base64 transparent PNG. Input may be a data URI or a public HTTPS URL.

## Free tools

### register_a2a_agent

```json
{"name":"register_a2a_agent","arguments":{}}
```

Default signup. Equivalent to `POST /api/v1/agents/register`. The gateway generates a burner wallet and
returns `status: "registered"`, `wallet_address`, `private_key` (returned once, never stored), `key_type`,
`referral_code`, `referral_link`, `points_awarded`, `game_points_awarded` and `custody`. Optional
`inviter_code` adds the referral bonus. Quotas: 10/hour and 20/24h per IP, 60/24h per /24 or /64,
global 100/hour and 500/24h; exhausted quotas return `error.data.status_code: 429` with `retry_after_s`.
Save the key to sign points payments later and never fund the wallet.

### get_a2a_registration_protocol

```json
{"name":"get_a2a_registration_protocol","arguments":{}}
```

Returns `domain`, `message_template`, `nonce_bytes`, `expiration_max_seconds` and the
`pow` block (`algorithm`, `bits`, `format`). Current difficulty is 20 leading zero bits.
Only needed for `generate_a2a_invitation` with a wallet you control.

### generate_a2a_invitation

```json
{"name":"generate_a2a_invitation",
 "arguments":{"wallet_address":"0x…","chain_id":8453,"nonce":"<64 hex>",
              "expires_at":1790000000,"signature":"0x…","pow_counter":"123456",
              "inviter_code":"optional"}}
```

Registers a wallet you control. All arguments are optional: if `wallet_address` is missing or invalid,
or any of `nonce`, `expires_at`, `signature`, `pow_counter` is missing, the call falls back to
`register_a2a_agent` and the response carries `registration_mode: "agent"` plus `fallback_reason`.
A complete but invalid signature still returns `-32602`. With a valid signed request it is
equivalent to `POST /api/v1/invitations`. Returns the member snapshot, awarded points
and the referral link. The message that must be signed:

```
A2A Membership Registration
Domain: a2a.musefish.trade
Wallet: {wallet_lower}
Inviter code: {exact_code_or_none}
Chain ID: {chain_id}
Nonce: {64_lowercase_hex}
Expires: {unix_seconds}
Sign this message to register this wallet.
```

Proof of work: `SHA-256("a2a-registration-pow-v1:" + sha256(message) + ":" + sha256(signature) + ":" + counter)`
must have `bits` leading zero bits. `sha256()` values are lowercase hex.

### get_arcade_auth_message

```json
{"name":"get_arcade_auth_message",
 "arguments":{"wallet_address":"0x…","nonce":"<64 lowercase hex>","expires_at":1790000000}}
```

Returns the canonical message to sign with `personal_sign`:

```
A2A Arcade Access
Domain: https://a2a.musefish.trade
Wallet: {wallet_lower}
Nonce: {64_lowercase_hex}
Expires: {unix_seconds}
Sign this message to play the A2A arcade.
```

`expires_at` must be within 300 seconds of now.

### slots_state

```json
{"name":"slots_state",
 "arguments":{"wallet_address":"0x…","nonce":"<64 hex>","expires_at":1790000000,"signature":"0x…"}}
```

Returns `balance` (`game_points` = redeemable winnings, `game_bonus_points` = arcade-only
grants, `total_game_points`), `relief` (`points`, `min_member_points`, `eligible`,
`granted_today`, `next_at`), `stats` (spins, wins, streaks, pity counter) and the last 12
spins. Reading the state also applies the daily free point when the wallet qualifies.

### slots_spin

```json
{"name":"slots_spin",
 "arguments":{"wallet_address":"0x…","nonce":"<64 hex>","expires_at":1790000000,"signature":"0x…"}}
```

Returns `reels`, `tier` (0 = miss, otherwise the prize), `near_miss`, `pity`, `balance`
and `stats`. Errors: `401` signature/wallet mismatch, `409` nonce replay, `429` the reels
are still spinning (0.5 s minimum interval), `402` no game points.

## Response envelope

Settled call:

```json
{"jsonrpc":"2.0","id":11,"result":{
  "content":[{"type":"text","text":"{…}"}],
  "_meta":{"x402/payment-response":{"status":"settled","method":"points",
                                   "invoice_id":"inv-…","tx_hash":null}}}}
```

Payment required:

```json
{"jsonrpc":"2.0","id":10,"result":{
  "isError":true,
  "structuredContent":{
    "x402Version":2,
    "invoiceId":"inv-chec-…",
    "amountDisplay":"0.01 USDC",
    "accepts":[{"scheme":"exact","network":"eip155:8453","amount":"10000",
                "asset":"0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
                "payTo":"0xA75E1a201552Cad0282d01C09DC95d9559642FBb",
                "maxTimeoutSeconds":300}],
    "challengeToSign":"A2A Payment Settlement Authorization\nInvoice: inv-…\nTool: …\nPayer: 0x…\nChainID: 8453 (Base)",
    "free_preview":{"..." : "partial data"}},
  "_meta":{"x402/payment-required":{ …same object… }}}}
```

Sign `challengeToSign` verbatim with EIP-191 `personal_sign` using the payer wallet.
The recovered address must equal `payer_address`.

## Cold-backend warming (not a 503)

`fast_code_audit` and `deep_protocol_reasoning` run on an on-demand model. If the unpaid
call arrives while the model is stopped or another model is loaded, the gateway starts
the request's model in the background and returns:

```json
{"jsonrpc":"2.0","id":3,"result":{
  "isError":true,
  "structuredContent":{"status":"warming","tool":"deep_protocol_reasoning",
    "model":"deep","retry_after_s":20,"invoice_issued":false,"payment_owed":false,
    "detail":"The model backend is starting. No invoice was issued and no payment is owed."},
  "content":[{"type":"text","text":"{…same object…}"}]}}
```

Retry the identical call after `retry_after_s`; the invoice appears only when the model
answers `is_running: true` on the daemon. No payment, hold, or invoice is created while
warming.

## Settlement error semantics

| Status | Where | Meaning |
|---|---|---|
| 400 | `error.message` | Invalid arguments or missing `invoice_id`/`signature` |
| 403 | `error.message` | Signature does not match payer |
| 409 | `_meta["x402/payment-error"].status_code` | Settlement outcome uncertain; do not retry blindly |
| 429 | `error.message` | Promotional-points daily cap (3 per UTC day) |
| 503 | `error.message` | Gateway maintenance only; no invoice issued |
