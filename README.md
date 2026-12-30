# Parcl V4 Perpetual Connector for Hummingbot

A submission-ready [Hummingbot](https://hummingbot.org) perpetual derivative connector for **Parcl V4** — an on-chain real-estate perpetuals CLOB validator with local Ed25519 Agent Key signing.

---

## What is Hummingbot?

[Hummingbot](https://github.com/hummingbot/hummingbot) is an open-source Python framework for building and running automated market-making, arbitrage, and directional trading strategies across centralized and decentralized exchanges. Perpetual venues integrate by subclassing `PerpetualDerivativePyBase`, `PerpetualAPIOrderBookDataSource`, and `UserStreamTrackerDataSource`, making any Parcl V4 market immediately usable by Hummingbot Scripts, Strategy V2 controllers, and Dashboard deployments.

---

## Repository Layout

This repository mirrors the exact directory structure of `hummingbot/hummingbot` so it can be copied directly into a fork for an upstream connector PR:

```text
parcl-v4-hummingbot/
├── hummingbot/
│   └── connector/
│       └── derivative/
│           └── parcl_v4_perpetual/
│               ├── __init__.py
│               ├── parcl_v4_perpetual_constants.py
│               ├── parcl_v4_perpetual_utils.py
│               ├── parcl_v4_perpetual_auth.py
│               ├── parcl_v4_perpetual_web_utils.py
│               ├── parcl_v4_perpetual_api_order_book_data_source.py
│               ├── parcl_v4_perpetual_user_stream_data_source.py
│               └── parcl_v4_perpetual_derivative.py
├── scripts/
│   └── parcl_v4_pure_mm.py
├── test/
│   └── test_parcl_v4_perpetual.py
└── README.md
```

---

## Parcl V4 Protocol Contract Summary

| Item | Mainnet (`parcl_v4_perpetual`) | Devnet (`parcl_v4_perpetual_testnet`) |
| --- | --- | --- |
| Validator REST API | `https://validator.v4.parcl.co` | `https://v4-api.dev.parcllabs.com` |
| Validator WebSocket | `wss://validator.v4.parcl.co/v1/ws` | `wss://v4-api.dev.parcllabs.com/v1/ws` |
| Pinned `chain_id` | `parcl-v4:mainnet:chain-1` | `parcl-v4:devnet:chain-2` |
| Direct Tx Submission | `POST /v1/tx` (Ed25519 Agent Key) | `POST /v1/tx` (Ed25519 Agent Key) |

Key protocol guarantees enforced by this connector:

- **Exact Local Ed25519 Signing**: Serializes `transaction` once with compact JSON (`separators=(",", ":")`), signs the exact UTF-8 bytes of `JSON.stringify([chainId, transaction, nonce, timestamp])`, and embeds that identical `transaction` JSON substring verbatim inside the submitted `POST /v1/tx` envelope so no field-order or whitespace drift can occur.
- **Chain ID Pinning**: Verifies `GET /v1/node/info` against the expected `chain_id` before signing any transaction (fail-closed).
- **Monotonic Millisecond Nonces**: Reads wall-clock Unix milliseconds on every allocation and increments strictly monotonically when multiple transactions are signed in the same millisecond.
- **Fixed-Point Precision**: Uses `Decimal` + integer arithmetic for all protocol scales — `1e8` prices, `1e6` sizes, `1e6` USDC balances/PnL/fees, and `1e9` hourly funding rates.
- **Dynamic Market Resolution**: Dynamically maps `GET /v1/markets` entries (e.g. `NYC-USDC` ↔ `65537`, `MIAMI-USDC` ↔ `65540`) rather than hardcoding market IDs.
- **Full-Snapshot Orderbook Semantics**: Parcl V4's `orderbook` WebSocket channel emits complete `orderbookSnapshot` messages on every book update (no incremental deltas); the data source routes every `orderbookSnapshot` straight to Hummingbot's snapshot queue for atomic local book replacement.
- **Fail-Closed Oracle Health Gating**: Opening orders are blocked unless cached market metadata confirms `oracleStatus == "Active"`, positive `oraclePrice`, and an unexpired `oracleValidUntil` window. Reduce-only / closing orders remain allowed during `Stale` windows so bots can still unwind exposure, and are blocked if `Halted`.
- **Defaulted Non-Null Fields Omitted**: `margin_mode` and `leverage` on `PlaceOrder` are omitted when using protocol defaults (never sent as `null`, which Parcl V4 rejects with HTTP 400). `margin_mode: "Isolated"` is automatically included for `isolatedOnly: true` markets.

---

## Configuring a Devnet Agent Key

1. Visit Parcl V4 Devnet at `https://devnet.v4.parcl.co/profile/keys` (or Mainnet at `https://v4.parcl.co/profile/keys`).
2. Generate and approve an **Ed25519 Agent Key** for your trading account (or master account to inherit subaccount permissions). Copy the **32-byte hex private key** shown once, along with your numeric **`account_id`**.
   - Agent keys can only submit trading actions (`PlaceOrder`, `CancelOrder`, `CancelAllOrders`, `ModifyOrder`, `AdjustIsolatedMargin`). They cannot deposit, withdraw, or transfer funds.
3. Inside Hummingbot CLI, run:
   ```text
   connect parcl_v4_perpetual_testnet
   ```
   and enter:
   - `account_id`: your numeric Parcl V4 account ID (e.g. `27`)
   - `agent_private_key`: 64-character hex Ed25519 seed (with or without `0x`)
   - `use_testnet`: `True` (for devnet) or `False` (for mainnet)

---

## Running the Unit Tests

The test suite runs standalone with Python's built-in `unittest` (no `hummingbot` installation required — minimal shims are loaded only inside `test/test_parcl_v4_perpetual.py` when `hummingbot` is absent, and real `cryptography`/`PyNaCl` or an RFC 8032 pure-Python Ed25519 fallback verifies signatures):

```bash
python3 -m unittest discover -s test -v
```

Tests verify:
- RFC 8032 Ed25519 test vector cryptographic accuracy
- Canonical `JSON.stringify([chainId, transaction, nonce, timestamp])` signing & zero whitespace drift in the submitted HTTP body
- Monotonic millisecond nonce allocation
- Dynamic `/v1/markets` pair ↔ `marketId` mapping (`NYC-USDC` ↔ `65537`, `MIAMI-USDC` ↔ `65540`)
- Fixed-point scaling (`1e8` / `1e6` / `1e9`), tick quantization, price-band clamping, and `/v1/fee-tiers` selection
- REST & WS `orderbookSnapshot` full-book parsing and WS message channel routing (`orderbookSnapshot`, `fill`, `fundingUpdate`, `oraclePriceUpdate`, `pong`)
- User stream subscriptions (`orders`, `fills`, `liquidations`) and maker/taker fill attribution including negative maker fee rebates
- `PlaceOrder` / `CancelOrder` / `CancelAllOrders` payload shapes (verifying defaulted `margin_mode` / `leverage` omission and `isolatedOnly` handling)
- `TxExecutionResponse` parsing (both camelCase and snake_case wire fields, `OrderPlaced`, `Fill`, `OrderCanceled`, and failure errors)
- Fail-closed `oracleStatus` gating and chain-ID pinning verification

---

## Dropping Into a `hummingbot/hummingbot` Fork & Running the Strategy

1. Fork and clone `hummingbot/hummingbot`:
   ```bash
   git clone https://github.com/<your-org>/hummingbot.git
   cd hummingbot
   git checkout -b feat/parcl-v4-perpetual-connector
   ```
2. Copy the connector package, script, and tests into your fork:
   ```bash
   cp -R /path/to/parcl-v4-hummingbot/hummingbot/connector/derivative/parcl_v4_perpetual \
         hummingbot/connector/derivative/parcl_v4_perpetual

   cp /path/to/parcl-v4-hummingbot/scripts/parcl_v4_pure_mm.py \
      scripts/parcl_v4_pure_mm.py

   mkdir -p test/hummingbot/connector/derivative/parcl_v4_perpetual
   cp /path/to/parcl-v4-hummingbot/test/test_parcl_v4_perpetual.py \
      test/hummingbot/connector/derivative/parcl_v4_perpetual/test_parcl_v4_perpetual.py
   ```
3. Run the Hummingbot test suite inside your conda/poetry Hummingbot environment:
   ```bash
   pytest test/hummingbot/connector/derivative/parcl_v4_perpetual/test_parcl_v4_perpetual.py -v
   ```
4. Launch the example passive market-making script inside Hummingbot:
   ```text
   create --script-config parcl_v4_pure_mm
   start --script parcl_v4_pure_mm.py --conf conf_parcl_v4_pure_mm_1.yml
   ```

---

## Upstream PR Checklist for `hummingbot/hummingbot`

- [ ] Connector lives under `hummingbot/connector/derivative/parcl_v4_perpetual/` and subclasses `PerpetualDerivativePyBase`
- [ ] `parcl_v4_perpetual_utils.py` exports `CENTRALIZED`, `EXAMPLE_PAIR`, `DEFAULT_FEES`, `KEYS`, and `OTHER_DOMAINS*` so Hummingbot's `AllConnectorSettings` auto-discovers both `parcl_v4_perpetual` and `parcl_v4_perpetual_testnet`
- [ ] All unit tests pass under `pytest` with `>= 80%` connector coverage
- [ ] Verified live on Parcl V4 Devnet (`parcl-v4:devnet:chain-2`): market discovery, WS orderbook snapshot streaming, post-only `PlaceOrder`, `CancelOrder`, balance & position refresh
- [ ] Open PR against `hummingbot/hummingbot` `development` branch following the Hummingbot Connector Contribution Guidelines
