# WardGate v2 — Security Architecture & Threat Model

WardGate v2 is designed around a strict **defense-in-depth, zero-trust-in-the-agent** model: we assume an LLM agent can be prompt-injected, hallucinate arbitrary URLs or amounts, enter an infinite retry loop, or have its MCP configuration exposed—and we ensure that **on-chain smart-contract invariants on QDay Aevum (`44005`)** still bound maximum loss and prevent unauthorized value extraction.

---

## 1. Cryptographic & Smart-Contract Invariants

### 1.1 Per-User CREATE2 `ERC-1967` Smart Vault Isolation
- Every wallet owner deploys an isolated `WardGateVaultProxy` (`ERC1967Proxy`) via `WardGateVaultFactory` (`0x6beD228Cf86dB52e787F0b4cdd8101B97Dcc3D6D`).
- Vault balances (`tUSD8`), session rules, rolling window counters (`24h` / `7d` / `30d`), allowlists/denylists, and quarantined escrow balances (`reservedQuarantine`) are never commingled across users.
- `withdraw()` only permits withdrawing `availableBalance() = totalBalance - reservedQuarantine`, guaranteeing held escrow solvency.

### 1.2 Post-Quantum Winternitz (`WOTS+`) + Merkle Hybrid Guard (`WotsMerkleVerifier.sol`)
- QDay is engineered for quantum resilience. Even if an attacker compromises a vault owner's classical `secp256k1` ECDSA key, **outbound value release and policy relaxation cannot proceed without a valid one-time WOTS+ (`w = 16`, 67-chain) + 1,024-leaf Merkle proof** verified on-chain by `WotsMerkleVerifier` (`0xeaa4421B37ddEC21a02c2D095E6AA6993463903e`):
  - **Requires ECDSA + WOTS+/Merkle Proof:** `configureSessionWithPQ`, `approveQuarantinedWithPQ`, `withdrawWithPQ`, `setPaymentModeWithPQ`, `setAllowlistWithPQ`, `rotatePQRoot`, `upgradeToAndCall` (`UUPS`), factory upgrades, and `ERC8004RegistryV2` attestations.
  - **Defensive Actions Remain ECDSA-Only (Zero PQ Leaves Burned):** `emergencyRevokeAll()`, `revokeSession()`, `rejectQuarantined()`, and `setDenylist(..., true)` intentionally require only ECDSA so an owner can immediately freeze sessions or reject malicious holds even from a secondary device without their local PQ seed.
- Every WOTS+ leaf index is tracked per root in an on-chain bitmap (`_usedPQLeaves[pqRoot]`) and domain-separated by `(PQ_DOMAIN_TAG, block.chainid, address(this), pqRoot, pqNonce, actionHash)` to prevent cross-chain, cross-vault, or same-leaf replay.

### 1.3 Zero-Balance EIP-712 Session Keys & Split-Secret Wrapping
- Agent session keys hold **`0 tUSD8` and `0 tQDAY`**. They can only sign typed `EIP-712` `AgentPaymentRequest` payloads targeting a single `vaultAddress` on `chainId = 44005`.
- Session private keys are encrypted using split-secret envelope cryptography (`lib/crypto-envelope.js`):
  ```text
  aesKey   = HKDF-SHA256(ikm = clientSecretShare || SERVER_PEPPER, salt, info = vaultAddress)
  envelope = AES-256-GCM(key = aesKey, aad = vaultAddress, plaintext = sessionPrivateKey)
  ```
- **Database Breach Resistance:** Turso/SQLite stores only `SHA-256(token)` and the AES-256-GCM ciphertext. Neither a database dump alone nor `SERVER_PEPPER` alone can reconstruct `aesKey` without the `clientSecretShare` embedded only inside the user's Bearer (`wg_mcp_…`) or OAuth 2.1 (`wg_oat_…` / `wg_ort_…`) token.

### 1.4 Sybil-Hardened Counterparty Reputation (`ERC8004RegistryV2.sol`)
- Prevents prompt-injected agents from auto-paying attacker-controlled endpoints that spin up fake reviews:
  1. **Settlement-Verified 1-Owner-1-Vote:** `submitVerifiedFeedback` requires `>= 0.05 tUSD8` genuinely settled through a factory-verified `WardGateVaultProxy`, keyed per `vaultOwner` (repeat votes overwrite rather than accumulate).
  2. **Mathematical Unattested Ceiling (`<= 65/100`):** Unattested endpoints are capped at `min(65, bayesianScore)`, keeping them strictly below the default `70/100` auto-settlement threshold so they always pause in Quarantine (`LOW_TRUST_SCORE`).
  3. **Soulbound Attestation Reset on Transfer:** Transferring an ERC-8004 Identity NFT clears `_hasAttestation` so high trust scores cannot be traded.

---

## 2. Gateway, OAuth 2.1 & `x402` Protocol Defenses

| Threat Vector | Mitigation Implemented | Code Reference |
|---|---|---|
| **Prompt-Injected Price Inflation (`100x` drain)** | Blocked at zero-gas `eth_call` preflight and on-chain by `ExceedsPerTxCap` (`maxPerTx`) plus rolling `24h`, `7d`, and `30d` window caps. | `contracts/WardGateVaultV2.sol`, `lib/mcp-tools.js` |
| **Runaway Agent Retry Loop** | Per-session `cooldownSeconds` reverts rapid consecutive settlements with `CooldownActive(readyAt)` before gas is spent. | `contracts/WardGateVaultV2.sol` |
| **SSRF via Malicious `x402` or OAuth CIMD URL** | Full IPv4 + 128-bit IPv6 hextet validator blocks loopback, RFC 1918, CGNAT, cloud metadata (`169.254.169.254`), IPv4-mapped `::ffff:0:0/96`, NAT64, 6to4, Teredo, and DNS rebinding across every redirect hop (`redirect: "manual"`). | `lib/ssrf.js` |
| **`x402` Payment Receipt Replay** | Sellers verify on-chain `tUSD8` `Transfer` + `PaymentExecuted.taskId` matching an HMAC-bound challenge and atomically record `(txHash, logIndex, resource)` in `consumed_x402_proofs` (`PRIMARY KEY` conflict rejects replays). | `lib/x402.js`, `api/x402/demo.js` |
| **OAuth 2.1 Code / Refresh Token Interception** | Mandatory `PKCE S256` with constant-time digest check, RFC 9207 `iss` parameter binding, strict exact-match redirect URIs, and **replay-triggered family revocation** on single-use auth codes and rotating refresh tokens. | `api/oauth.js`, `lib/db.js` |
| **Cross-Origin Session Forgery** | `EIP-4361` SIWE nonces (single-use, TTL-bound) + `HttpOnly; Secure; SameSite=Lax` HMAC-signed cookies + strict `Origin` header validation on mutating routes. | `api/auth.js`, `lib/siwe.js` |

---

## 3. Known Operational Assumptions & Scope

- **Testnet Scope:** Deployed on QDay Aevum Testnet (`44005`) using official testnet `tUSD8`. Do not reuse testnet private keys or `.env` secrets on mainnet networks.
- **Local PQ Key Custody:** Browser-generated WOTS+/Merkle seeds live encrypted in local IndexedDB; users should export an encrypted PQ backup JSON from **Vault & Policy** to prevent lockout if browser site data is cleared.
- **Relayer Liveness (Not Custody):** The relayer wallet only pays `tQDAY` gas to submit signed `EIP-712` requests and has zero privilege to alter `recipient`, `amount`, `taskId`, or vault rules. Vault owners can always withdraw or revoke directly on-chain without the relayer.

---

## 4. Reporting a Vulnerability

If you discover a security issue in WardGate's smart contracts, cryptographic key wrapping, OAuth 2.1 flow, or MCP gateway:
- Please open a **GitHub Security Advisory** (`Security → Report a vulnerability`) on https://github.com/jubayir-hub-69/WardGate/security/advisories/new rather than posting a public exploit issue.
- Include reproduction steps, affected contract address or API route, and expected vs. observed behavior.
