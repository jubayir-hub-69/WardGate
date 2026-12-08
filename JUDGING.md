# WardGate v2 — QDay Aevum Builder Challenge #1 Judging & Verification Guide

> **Originality Attestation:** `jubayir-hub-69/WardGate` was built from scratch during the QDay Aevum Builder Challenge #1 window (`2026-11-28` – `2026-12-08`, initial commit [`2170287`](https://github.com/jubayir-hub-69/WardGate/commit/2170287)). It shares zero code, architecture, or affiliation with any similarly named external project.

---

## 1. Instant Judge Links

| Resource | Live URL |
|---|---|
| **Live Web3 Console** | https://wardgate.vercel.app/ |
| **4 Live Paid `x402` Demo Sellers** | https://wardgate.vercel.app/demos *(JSON catalog: https://wardgate.vercel.app/api/x402/demo)* |
| **Dual-Auth Streamable HTTP MCP Endpoint** | `https://wardgate.vercel.app/api/mcp` *(Claude.ai & ChatGPT OAuth 2.1 + Cursor/CLI Bearer)* |
| **RFC 9728 Protected Resource Metadata** | https://wardgate.vercel.app/.well-known/oauth-protected-resource |
| **RFC 8414 / 9207 OAuth 2.1 Server Metadata** | https://wardgate.vercel.app/.well-known/oauth-authorization-server |
| **In-App Interactive Animated Architecture Docs** | https://wardgate.vercel.app/#docs |
| **QDay Aevum Explorer (`WardGateVaultFactory`)** | https://explorer-test.qday.info/address/0x6beD228Cf86dB52e787F0b4cdd8101B97Dcc3D6D |

---

## 2. Rubric-to-Evidence Matrix

| Challenge Criterion | How WardGate v2 Delivers | Verifiable Proof |
|---|---|---|
| **1. Native QDay Aevum (`44005`) & Post-Quantum Alignment** | Deploys deterministic CREATE2 `ERC-1967` smart vaults (`WardGateVaultProxy`) settling in official 6-decimal `tUSD8` (`EIP-2612` Permit), guarded on-chain by **stateless Winternitz (`WOTS+`, `w=16`, 67-chain) + 1,024-leaf Merkle proofs** (`WotsMerkleVerifier.sol`) for policy mutations, quarantine approvals, upgrades, and registry attestations. | `contracts/WotsMerkleVerifier.sol`, `contracts/WardGateVaultV2.sol`, `contracts/WardGateVaultFactory.sol`, live approval tx [`0x329ebe...6fa9acd`](https://explorer-test.qday.info/tx/0x329ebe2dbc23f6b4579376c9cf4d9b43fe1d056d760511af27e87edde6fa9acd) (`#4874742`) |
| **2. Real Problem Solved (AI Agent Wallet Drain)** | Eliminates raw private keys in AI agent configs. Agents sign gasless `EIP-712` payment intents with zero-balance session keys (`0 tUSD8`, `0 tQDAY`), while on-chain `WardGateVaultV2` enforces 6 deterministic checks (denylist/allowlist, cooldown, per-tx cap, simultaneous 24h/7d/30d rolling budgets, single-use `taskId`, and `ERC-8004` reputation routing). | `contracts/WardGateVaultV2.sol`, `lib/relayer.js`, `test/WardGateV2.test.js` |
| **3. End-to-End Working Product (Real AI Hosts + Real Chain)** | Single remote MCP URL (`https://wardgate.vercel.app/api/mcp`) works natively with **Claude.ai** & **ChatGPT.com** (*OAuth 2.1 + PKCE `S256` + RFC 9728/8414/9207 + DCR/CIMD*) AND **Cursor / Claude Code / Antigravity / VS Code** (*split-secret Bearer*). Paired with 4 live `HTTP 402` (`x402 v2`) demo sellers verifying real `tUSD8` `Transfer` + `PaymentExecuted` logs on Chain `44005`. | `api/mcp.js`, `api/oauth.js`, `api/x402/demo.js`, `lib/mcp-tools.js`, `test/v2-api-mcp-e2e.test.js` |
| **4. Security & Non-Custodial Engineering** | Split-secret `HKDF-SHA256(clientSecret || SERVER_PEPPER, salt, vaultAddress)` + `AES-256-GCM` key wrapping (DB never stores plaintext tokens or keys); Sybil-hardened `ERC8004RegistryV2` capping unattested merchants at `<= 65/100`; full IPv4/IPv6 SSRF preflight (`lib/ssrf.js`); atomic single-use `x402` proof ledger (`consumed_x402_proofs`). | [`SECURITY.md`](SECURITY.md), `lib/crypto-envelope.js`, `lib/ssrf.js`, `contracts/ERC8004RegistryV2.sol` |
| **5. Automated Test Coverage & Reproducibility** | **36 Hardhat Solidity tests** + **9 end-to-end protocol/API/OAuth 2.1/MCP/x402 tests** running cleanly in < 15 seconds with zero external secrets required, enforced via GitHub Actions CI. | `.github/workflows/ci.yml`, `npm test`, `npm run test:protocol` |

---

## 3. Verified Live Contracts on QDay Aevum Testnet (`44005`)

| Contract | Address | Deployment Transaction & Block |
|---|---|---|
| **`WardGateVaultFactory` (CREATE2 ERC-1967 + PQ)** | [`0x6beD228Cf86dB52e787F0b4cdd8101B97Dcc3D6D`](https://explorer-test.qday.info/address/0x6beD228Cf86dB52e787F0b4cdd8101B97Dcc3D6D) | [`0x173846bf...eb0af69`](https://explorer-test.qday.info/tx/0x173846bf48ca6515ae74b94ca58eb4038f8a7d803f1079005b2754ee8eb0af69) (`#4775641`) |
| **`WardGateVaultV2` (Singleton UUPS Implementation)** | [`0xF53C849951A4a436199c3403EA84386D68a8C773`](https://explorer-test.qday.info/address/0xF53C849951A4a436199c3403EA84386D68a8C773) | [`0xb200bc4e...6df8853`](https://explorer-test.qday.info/tx/0xb200bc4e9d64cd7d33312f60f390b53a3393451d8a610f2f879908a7b6df8853) (`#4775638`) |
| **`WotsMerkleVerifier` (On-Chain WOTS+ / Merkle)** | [`0xeaa4421B37ddEC21a02c2D095E6AA6993463903e`](https://explorer-test.qday.info/address/0xeaa4421B37ddEC21a02c2D095E6AA6993463903e) | [`0xb7c85fe4...aa21111`](https://explorer-test.qday.info/tx/0xb7c85fe439c9680040c7564a4fafc9fb36a729e53e798cdb15a7e7746aa21111) (`#4775628`) |
| **`WardGateVaultLib` (Linked Policy & PQ Library)** | [`0x0cc49e80e95AE8e039b206366d40C4C9d1C47cBF`](https://explorer-test.qday.info/address/0x0cc49e80e95AE8e039b206366d40C4C9d1C47cBF) | Linked (`evmVersion: shanghai`) |
| **`ERC8004RegistryV2` (Sybil-Hardened + PQ)** | [`0x16054611E7AE8985B58DdDf36F462feF55Eb4FC9`](https://explorer-test.qday.info/address/0x16054611E7AE8985B58DdDf36F462feF55Eb4FC9) | [`0xd265c41a...31b22676`](https://explorer-test.qday.info/tx/0xd265c41ae5de5007daedf7ab776a6c6b18c51925b691438c3cb62e2931b22676) (`#4775635`) |
| **`tUSD8` (Official 6-Decimal ERC-20 + EIP-2612)** | [`0x456569838f1d43009A91ebA4263147Afd7233483`](https://explorer-test.qday.info/address/0x456569838f1d43009A91ebA4263147Afd7233483) | Official Testnet Stablecoin |

---

## 4. Verified On-Chain Execution Proofs (4-Case Live MCP Walkthrough)

The transactions below were executed live on QDay Aevum (`44005`) against ERC-1967 user vault [`0xbbac11A23fdA2d664f1d6d866724cEa5A7f49A48`](https://explorer-test.qday.info/address/0xbbac11A23fdA2d664f1d6d866724cEa5A7f49A48) (`AUTOMATIC` mode · `autoApproveMaxTx = 0.50 tUSD8` · `maxPerTx = 1.00 tUSD8` · `minReputationScore = 70`):

| Case | Scenario & Paid `x402` Endpoint | On-Chain Outcome | QDay Explorer Transaction |
|---|---|---|---|
| **Case 1** | **Auto-Approved Micropayment** (`/api/x402/demo/weather` · `0.05 tUSD8` · Score `95/100`) | `PaymentExecuted` — `0.05 tUSD8` settled immediately to `0xC883...7613`; `200 OK` telemetry unlocked. | [`0xfada5e60...5149b09`](https://explorer-test.qday.info/tx/0xfada5e605ceac6022da2f8eed0a9dfa0347b57ba3e43b63d75dfdaf5a5149b09) (`#4874585`) |
| **Case 2A** | **Above Auto-Ceiling Hold** (`/api/x402/demo/market-report` · `0.60 tUSD8` > `0.50` · Score `91/100`) | `PaymentQuarantined(ABOVE_AUTO_CEILING)` — `0.60 tUSD8` reserved inside vault; `0 tUSD8` sent to seller. | [`0x8b6f35b3...9e1371`](https://explorer-test.qday.info/tx/0x8b6f35b3ac9bbed495b6a3e6d59529ff7da07c3fdbefb80da4304d604c9e1371) |
| **Case 2B** | **Owner WOTS+/Merkle Post-Quantum Approval** (`approveQuarantinedWithPQ`) | `PQAuthorizationConsumed` + `QuarantineApproved` — `0.60 tUSD8` released to `0x0dC8...0A8E`; `wardgate_check_payment_status` unlocked report. | [`0x329ebe2d...6fa9acd`](https://explorer-test.qday.info/tx/0x329ebe2dbc23f6b4579376c9cf4d9b43fe1d056d760511af27e87edde6fa9acd) (`#4874742`) |
| **Case 3A** | **Low-Trust Seller Hold** (`/api/x402/demo/cheap-signals` · `0.05 tUSD8` · Score `25/100` < `70`) | `PaymentQuarantined(LOW_TRUST_SCORE)` — blocked from auto-pay despite small `0.05 tUSD8` price. | [`0x799392eb...74f82ae`](https://explorer-test.qday.info/tx/0x799392eb0089caa053253244df257b17f974139d9393f320b889d0ffe74f82ae) |
| **Case 3B** | **Defensive Owner Rejection** (`rejectQuarantined` — ECDSA-only, `0` WOTS+ leaves spent) | `QuarantineRejected` — `0 tUSD8` left vault; `0.05 tUSD8` returned to `availableBalance` and rolling budget refunded. | [`0xf1d1d0ab...99ceb98`](https://explorer-test.qday.info/tx/0xf1d1d0ab5463b98817c48977fd560e37101c9e7dc806de974e0eb345899ceb98) (`#4874956`) |
| **Case 4** | **Hard Per-Tx Cap Block** (`/api/x402/demo/bulk-data` · `1.20 tUSD8` > `1.00 maxPerTx`) | Reverted at zero-gas `eth_call` preflight with `ExceedsPerTxCap(1200000, 1000000)` — `0 tUSD8` moved, `0` gas burned. | Preflight-blocked (no gas wasted) |

---

## 5. Two-Minute Judge Verification Options

### Option A — Zero-Wallet Browser Inspection (30 seconds)
1. Open https://wardgate.vercel.app/demos and inspect the 4 live `HTTP 402` endpoints (click **Test HTTP 402 Challenge** on any card to inspect the live `PAYMENT-REQUIRED` header signed for Chain `44005` and `tUSD8`).
2. Open https://wardgate.vercel.app/#docs to view the live contract table and interactive animated architecture diagrams.

### Option B — Local Automated Test Suite (30 seconds)
```bash
git clone https://github.com/jubayir-hub-69/WardGate.git
cd WardGate
npm ci
npm run compile
npm test               # 36 Hardhat Solidity tests (vault isolation, 24h/7d/30d caps, WOTS+/Merkle PQ, Sybil cap <= 65)
npm run test:protocol  # 9 E2E tests (SIWE, OAuth 2.1 PKCE + refresh rotation, Bearer MCP, SSRF, x402 anti-replay)
```

### Option C — Live Wallet + Claude / ChatGPT / Cursor MCP Test (3 minutes)
Follow the 6-step procedure in [`README.md` → Step-by-Step Judge Test Procedure](README.md#step-by-step-judge-test-procedure-with-any-mcp-agent) using `https://wardgate.vercel.app/api/mcp`.
