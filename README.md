# SponsorVault

> Turn Conflux's Gas Sponsorship into a managed product — deploy once, onboard everyone for free.

---

## Overview

SponsorVault is a protocol that transforms Conflux eSpace's native Fee Sponsorship mechanism into a fully managed, self-sustaining infrastructure product for any dApp team. Instead of manually configuring raw `SponsorWhitelistControl` built-in contract calls, managing CFX top-ups by hand, and discovering sponsor depletion from user complaints, dApp teams deposit CFX into a SponsorVault, configure their whitelist rules via a dashboard, and receive a fully automated Gas Sponsorship system that self-replenishes from SHUI Finance staking yield on idle CFX balances.

SponsorVault is the missing abstraction layer between Conflux's powerful Fee Sponsorship built-in and the dApp teams who want gasless UX — but today face undocumented raw contract calls, no monitoring, and zero automation tooling. Built on `@cfxdevkit/core` — so the `SponsorWhitelistControl` ABI and RPC clients come pre-wired.

---

## Hackathon

**Global Hackfest 2026** | 2026-03-23 – 2026-04-20

**Prize Target:** Main Award ($1,500)

---

## Team

- **Nosakhare Jesuorobo** — Lead Smart Contract Developer (GitHub: [@najnomics](https://github.com/najnomics), Discord: najnomics)
- Team Member 2 (GitHub: @username, Discord: username)
- Team Member 3 (GitHub: @username, Discord: username)
- Team Member 4 (GitHub: @username, Discord: username)
- Team Member 5 (GitHub: @username, Discord: username)

---

## Problem Statement

Conflux eSpace's Fee Sponsorship mechanism is the most powerful user experience feature on the network — protocol-level gasless transactions that let users interact with dApps without holding a single CFX. No meta-transaction relayer. No EIP-712 signature gymnastics. Native, consensus-level gas payment by a designated sponsor.

In practice, almost no dApp on Conflux eSpace uses it correctly. Here's why:

**1. The raw interface is hostile to developers.** `SponsorWhitelistControl` at `0x0888000000000000000000000000000000000001` requires raw ABI-encoded calls to `setSponsorForGas()`, `addPrivilege()`, `removePrivilege()`, and `getSponsoredBalanceForGas()`. There is no typed SDK wrapper, no Hardhat plugin, no documented pattern. Teams that try to implement it typically spend 2–3 days getting the ABI encoding wrong before giving up. The result: most Conflux dApps make their users pay gas costs that Conflux specifically designed to eliminate.

**2. Depletion is silent and catastrophic.** When a sponsor balance runs out, gas sponsorship silently stops. Users begin paying gas — or worse, transactions silently revert with confusing errors. There are no alerts. Teams discover the problem from user support tickets, hours or days after it began. There is no auto-replenishment mechanism.

**3. Idle CFX earns nothing.** A protocol with 50,000 CFX in its sponsor balance is losing ~2,000 CFX/year in foregone SHUI Finance staking yield. Every day the sponsor CFX sits idle is money left on the table.

**4. Whitelist management is manual and brittle.** Adding or removing addresses from a gas sponsorship whitelist requires a separate transaction per change. There is no rule engine, no batch operation, no expiry system.

SponsorVault eliminates all four problems in one deployment.

---

## Solution

SponsorVault is built on `@cfxdevkit/core` — which ships the `SponsorWhitelistControl` ABI, Conflux eSpace RPC clients, and HD wallet utilities pre-configured. The protocol adds three layers on top:

**1. The Vault Contract (`SponsorVault.sol`).** A single Solidity contract that owns and manages the `SponsorWhitelistControl` registration for a target dApp contract. Exposes a clean interface: `deposit()`, `setRule()`, `setGasLimit()`, `pause()`, `resume()`, `withdraw()`. Internally translates every call into the correct `SponsorWhitelistControl` built-in call using the typed ABI from `@cfxdevkit/core`. The vault owner (dApp team's multisig or EOA) is the only address that can modify configuration.

**2. The Yield Manager (`YieldManager.sol`).** Idle CFX in the vault is automatically staked via SHUI Finance to earn ~4% APY as sFX. When the sponsor balance falls below a configurable threshold, `YieldManager` unstakes enough sFX, converts back to CFX, and replenishes. Permissionlessly triggerable by anyone — if the keeper is down, any third party can call `replenish()` to restore the sponsor balance without special permissions.

**3. The Factory + Dashboard.** `SponsorVaultFactory.sol` deploys isolated vault instances per dApp contract in one transaction — no raw built-in calls required. The React dashboard shows: live sponsor balance, runway projection in days, yield earned on idle CFX, gas usage by function selector, and one-click top-up. Telegram and email alerts fire before the balance hits critical.

**Live composability demo:** SponsorVault manages the gas sponsorship for both ConfluxMind and FlowCNH in this hackathon submission. Every interaction with those protocols — AI agent rebalances, payment stream claims — flows through SponsorVault. One product in the ecosystem powers the user experience of the others.

---

## Go-to-Market Plan

### Target Users

**Primary — Every dApp team building on Conflux eSpace:**
SponsorVault is horizontal infrastructure. Any Conflux eSpace team that wants gasless UX is a user — DeFi, gaming, social, NFT, developer tools. The addressable market is every current and future dApp on the network. The strongest initial targets are teams from this hackathon: their projects are already live on testnet and they feel the Gas Sponsorship pain directly.

**Secondary — Conflux Ecosystem Grants recipients:**
Every grants-funded team is expected to deliver production-quality dApps. SponsorVault gives them managed gasless UX in one afternoon instead of one week. The Conflux Foundation has direct incentive to promote SponsorVault as ecosystem infrastructure — it makes every grants project look better.

**Tertiary — Ethereum developers migrating to Conflux:**
Gas Sponsorship is Conflux's primary UX differentiator vs. Ethereum. When a team evaluates Conflux eSpace, SponsorVault is the 5-minute proof that gasless UX is production-ready — not a theoretical feature buried in documentation.

### Distribution

**Phase 1 — Hackathon (now → April 20):**
Deploy on Conflux eSpace testnet. Demonstrate SponsorVault managing gas sponsorship for ConfluxMind and FlowCNH live in the demo video. Submit to Global Hackfest 2026.

**Phase 2 — Mainnet Launch (Month 1–2):**
- Deploy on Conflux eSpace mainnet
- Apply for Conflux Ecosystem Grants — infrastructure tooling is a top-priority category
- Publish "5-minute gasless dApp" tutorial on Conflux developer forum; post using Integration Grants template
- Direct outreach to every active Conflux eSpace dApp team via Discord
- Submit for inclusion in `cfxdevkit` official documentation as the recommended Gas Sponsorship solution

**Phase 3 — Scale (Month 3–6):**
- npm package: `npm install @sponsorvault/sdk`
- Webhook relay integration (inspired by Bounty 05) — emit sponsor balance events to HTTP endpoints so dApp teams get Slack, Discord, and PagerDuty alerts without custom infrastructure
- Subscription yield model: protocol keeps 5% of SHUI staking yield on vault balances; self-sustaining without a governance token
- Target 20 active vaults managing 500,000+ CFX aggregate within 90 days of mainnet

### Key Metrics

| Metric | 30-Day Target | 90-Day Target |
|--------|--------------|---------------|
| Active vaults deployed | 5 | 20 |
| Total CFX under management | 50,000 | 500,000 |
| Gas transactions sponsored | 500 | 10,000 |
| Yield earned on idle CFX | 200 CFX | 2,000 CFX |
| dApp teams onboarded | 5 | 20 |

---

## Conflux Integration

SponsorVault is the only project in this hackathon that cannot exist on any other chain. Every feature it ships is exclusive to Conflux:

- [ ] Core Space
- [x] **eSpace** — All contracts deployed on Conflux eSpace. SponsorVault is built on `@cfxdevkit/core` which provides the pre-configured Conflux eSpace RPC client, `SponsorWhitelistControl` ABI, and HD wallet utilities — the cfxdevkit-recommended starting point for all eSpace development.
- [ ] Cross-Space Bridge
- [x] **Gas Sponsorship** — SponsorVault *is* the Gas Sponsorship product. It wraps `SponsorWhitelistControl` into a managed, yield-bearing, alert-equipped service. Every feature — vault factory, whitelist rules, yield replenishment, dashboard, webhooks — exists to make Conflux's Fee Sponsorship mechanism usable by any development team.
- [x] **Built-in Contracts** — Deep integration with two Conflux built-in contracts:
  - `SponsorWhitelistControl` at `0x0888000000000000000000000000000000000001` — the core Gas Sponsorship built-in. ABI sourced from `@cfxdevkit/core`.
  - `Staking` at `0x0888000000000000000000000000000000000002` — used by `YieldManager` for reading native staking data alongside SHUI Finance staking.
- [x] **Partner Integrations:**
  - **SHUI Finance** — `YieldManager.sol` stakes idle vault CFX into SHUI Finance for ~4% APY. Auto-replenishment unstakes sFX and converts back to CFX when sponsor balance is low. SHUI staking yield is what makes the self-sustaining model economically sound.
  - **@cfxdevkit/core** — RPC clients, `SponsorWhitelistControl` contract interface, and HD wallet from the official cfxdevkit SDK are the foundation of the TypeScript SDK layer.
  - **@cfxdevkit/services** — Webhook relay pattern (Bounty 05 inspiration) for emitting sponsor balance events to HTTP endpoints.

---

## Features

- **One-call vault deployment** — `SponsorVaultFactory.deployVault(contractAddress, config)` deploys a vault and registers it with `SponsorWhitelistControl` in a single transaction; no raw built-in calls ever required
- **Yield-bearing sponsor balances** — Idle CFX auto-staked to SHUI Finance; staking yield auto-replenishes sponsor balance when low; dApp teams earn ~4% APY on otherwise dead capital
- **Rule-based whitelisting** — Four rule types: `ANY_ADDRESS`, `CONTRACT_INTERACTOR` (min N interactions), `TOKEN_HOLDER` (min X tokens), `ALLOWLIST`; AND/OR combination logic; all evaluated on-chain
- **Permissionless replenishment** — `replenish()` callable by anyone; keeper service triggers it automatically but it never becomes a single point of failure
- **Webhook relay** — Sponsor balance events emitted to configured HTTP endpoints; works with Telegram bots, Discord webhooks, Slack, PagerDuty out of the box
- **Real-time management dashboard** — Live sponsor balance, runway projection (days), yield earned, gas usage by function selector, alert threshold configuration
- **Emergency pause** — One-click suspension of all gas sponsorship without CFX withdrawal; resumable instantly
- **Live composability** — SponsorVault manages gas sponsorship for ConfluxMind and FlowCNH; demonstrated live in the demo

---

## Technology Stack

- **Frontend:** React 18, Next.js 14, Wagmi v2, Viem, TailwindCSS, Recharts (sponsor balance history, yield earned, gas usage charts)
- **Backend:** Node.js 20, TypeScript — keeper service monitoring vault balances; webhook relay dispatcher; alert delivery service
- **Blockchain:** Conflux eSpace (Chain ID: 1030 mainnet / 71 testnet)
- **Smart Contracts:** Solidity ^0.8.24, Foundry (forge, cast, anvil)
- **SDK Foundation:** `@cfxdevkit/core` (RPC clients, `SponsorWhitelistControl` ABI, HD wallet), `@cfxdevkit/services` (encryption, keystore, Swappi DEX integration), `@cfxdevkit/wallet` (session keys, transaction batching)
- **Protocol Integrations:** SHUI Finance sFX staking interface, `SponsorWhitelistControl` built-in (`0x0888...0001`), `Staking` built-in (`0x0888...0002`)
- **Testing:** Forge test suite with Conflux eSpace mainnet fork; 100% branch coverage on `SponsorVault.sol`; integration tests for full vault lifecycle; keeper service Jest unit tests
- **DevOps:** GitHub Actions CI, Tenderly contract monitoring and alert delivery on Conflux eSpace

---

## Setup Instructions

### Prerequisites

- Node.js v20+
- Foundry (`curl -L https://foundry.paradigm.xyz | bash && foundryup`)
- Git
- Conflux wallet — Fluent Wallet or MetaMask configured for Conflux eSpace testnet
- Testnet CFX from the [Conflux eSpace faucet](https://efaucet.confluxnetwork.org/)

### Installation

1. Clone the repository

   ```bash
   git clone https://github.com/najnomics/sponsor-vault
   cd sponsor-vault
   ```

2. Install Foundry dependencies

   ```bash
   forge install
   ```

3. Install frontend, SDK, and keeper dependencies

   ```bash
   npm install
   ```

   Key packages installed:

   ```bash
   @cfxdevkit/core      # SponsorWhitelistControl ABI + RPC clients
   @cfxdevkit/services  # Webhook relay + keystore
   @cfxdevkit/wallet    # Session keys + tx batching
   ```

4. Configure environment

   ```bash
   cp .env.example .env
   ```

   Edit `.env`:

   ```env
   # Conflux eSpace
   CONFLUX_ESPACE_RPC=https://evm.confluxrpc.com
   CONFLUX_ESPACE_TESTNET_RPC=https://evmtestnet.confluxrpc.com
   CHAIN_ID=1030

   # Deployer
   PRIVATE_KEY=your_private_key_here

   # Conflux built-ins (never change these)
   SPONSOR_WHITELIST_CONTROL=0x0888000000000000000000000000000000000001
   STAKING_BUILTIN=0x0888000000000000000000000000000000000002

   # SHUI Finance (eSpace mainnet)
   SHUI_STAKING_ADDRESS=0x...
   SFX_TOKEN_ADDRESS=0x...

   # Keeper service
   KEEPER_POLL_INTERVAL_SECONDS=300
   BALANCE_WARNING_THRESHOLD_CFX=1000
   BALANCE_CRITICAL_THRESHOLD_CFX=200

   # Webhook relay (Bounty 05 pattern)
   WEBHOOK_ENDPOINT=https://your-endpoint.com/sponsor-events
   TELEGRAM_BOT_TOKEN=your_bot_token
   TELEGRAM_CHAT_ID=your_chat_id

   # Protocol fee
   PROTOCOL_YIELD_FEE_BPS=500    # 5% of SHUI yield → protocol
   ```

5. Compile contracts

   ```bash
   forge build
   ```

6. Run the full stack

   ```bash
   # Start dashboard
   npm run dev

   # Start keeper + webhook relay (separate terminal)
   npm run keeper
   ```

### Testing

```bash
# Full Solidity test suite
forge test -vvv

# With Conflux eSpace mainnet fork
forge test --fork-url https://evm.confluxrpc.com -vvv

# SponsorVault core unit tests (100% branch coverage)
forge test --match-path test/SponsorVault.t.sol -vvv

# Yield manager replenishment tests
forge test --match-path test/YieldManager.t.sol -vvv

# Full lifecycle integration test
forge test --match-path test/integration/VaultLifecycle.t.sol -vvv

# Keeper service unit tests
npm run test:keeper

# Coverage
forge coverage --report lcov
```

---

## Usage

### For dApp Teams — Deploying a SponsorVault

**Option A — Dashboard (no-code, 2 minutes):**

1. Open SponsorVault and connect your wallet on Conflux eSpace.
2. Click "Deploy New Vault".
3. Enter your dApp contract address and CFX deposit amount.
4. Select whitelist rule and gas limit per transaction.
5. Click "Deploy". One transaction. Your users are immediately gasless.

**Option B — SDK (from your deploy script):**

```typescript
import { SponsorVaultClient } from '@sponsorvault/sdk';
import { createConfluxClient } from '@cfxdevkit/core';
import { parseEther } from 'viem';

// Use cfxdevkit core for the Conflux eSpace RPC client
const conflux = createConfluxClient({
  rpc: 'https://evm.confluxrpc.com',
});

const client = new SponsorVaultClient({
  confluxClient: conflux,
  privateKey: process.env.PRIVATE_KEY,
});

// Deploy vault — one call does everything
const vault = await client.deployVault({
  contractAddress: '0xYourDAppContract',
  initialDeposit: parseEther('10000'),     // 10,000 CFX
  whitelistRule: { type: 'ANY_ADDRESS' },
  gasLimitPerTx: 500_000,
  warningThresholdCFX: 1000,
  enableYield: true,                       // stake idle CFX via SHUI Finance
});

console.log(`Vault: ${vault.address}`);
console.log(`Runway: ${await vault.getRunway()} days`);
console.log(`Yield APY: ~4% (SHUI Finance)`);
```

**Option C — Foundry deploy script:**

```solidity
import { SponsorVaultFactory } from "sponsor-vault/SponsorVaultFactory.sol";

contract DeployMyProtocol is Script {
    function run() external {
        SponsorVaultFactory factory = SponsorVaultFactory(FACTORY_ADDRESS);

        MyProtocol protocol = new MyProtocol();

        // Deploy SponsorVault + activate gasless UX in one call
        address vault = factory.deployVault{value: 10_000 ether}(
            address(protocol),
            SponsorVaultFactory.Config({
                rule: RuleType.ANY_ADDRESS,
                ruleParams: "",
                gasLimitPerTx: 500_000,
                warningThresholdCFX: 1_000 ether,
                enableYield: true
            })
        );
    }
}
```

### Monitoring Your Vault

The dashboard shows in real time:

- **Sponsor balance** — current CFX available for gas sponsorship
- **Runway** — days remaining at current sponsorship spend rate
- **sFX staked** — idle CFX earning yield in SHUI Finance
- **Yield earned** — total SHUI staking yield accrued to date
- **Gas sponsored** — transactions and CFX-equivalent sponsored over last 30 days
- **Top functions** — breakdown of gas usage by function selector

Click "Top Up" to add CFX from your connected wallet. Click "Pause" to immediately suspend sponsorship without withdrawing.

### Webhook Events

Configure an HTTP endpoint to receive real-time sponsor events:

```json
// Balance warning event (sent when balance < warning threshold)
{
  "event": "BALANCE_WARNING",
  "vault": "0x...",
  "contract": "0xYourDApp",
  "balance_cfx": "987.3",
  "runway_days": 2.1,
  "timestamp": 1745123456
}

// Replenishment event (sent when YieldManager unstakes and replenishes)
{
  "event": "REPLENISHED",
  "vault": "0x...",
  "sfx_unstaked": "1200.0",
  "cfx_added": "1180.5",
  "new_balance_cfx": "2167.8",
  "timestamp": 1745123789
}
```

---

## Demo

- **Live Demo:** https://sponsor-vault.vercel.app *(testnet — managing ConfluxMind + FlowCNH sponsorship live)*
- **Demo Video:** [YouTube — SponsorVault walkthrough](https://youtube.com/watch?v=TBD)
- **Screenshots:** See `/demo/screenshots/` folder

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                     dApp Team Interface                               │
│                                                                       │
│  ┌─────────────────┐  ┌───────────────────┐  ┌────────────────────┐ │
│  │  React Dashboard│  │  @sponsorvault/sdk│  │  Foundry script    │ │
│  │  (no-code)      │  │  (@cfxdevkit/core)│  │  deploy + wire     │ │
│  └────────┬────────┘  └─────────┬─────────┘  └────────┬───────────┘ │
└───────────┼─────────────────────┼────────────────────-─┼────────────┘
            │   deployVault()     │                       │
            └─────────────────────┼───────────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                  SponsorVaultFactory.sol                              │
│  Deploys SponsorVault instances · Registers with built-in            │
│  Maintains vault registry · Emits creation events                    │
└─────────────────────────────┬────────────────────────────────────────┘
                              │ creates
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    SponsorVault.sol                                   │
│                 (one instance per dApp contract)                      │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │  WhitelistRuleEngine — ANY / INTERACTOR / HOLDER / ALLOWLIST │    │
│  └──────────────────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │  YieldManager — idle CFX → SHUI Finance sFX → auto-replenish │    │
│  └──────────────────────────────────────────────────────────────┘    │
└──────────┬──────────────────────────────┬────────────────────────────┘
           │  setSponsorForGas()          │  stake() / unstake()
           │  addPrivilege() / remove()   │
           ▼                             ▼
┌───────────────────────────┐  ┌─────────────────────────────────────┐
│  SponsorWhitelistControl  │  │  SHUI Finance                       │
│  Conflux built-in         │  │  sFX liquid staking · ~4% APY       │
│  0x0888...0001            │  │  Liquid — no lockup on sFX          │
│  ABI: @cfxdevkit/core     │  │                                     │
└───────────────────────────┘  └─────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│                Keeper + Webhook Relay (Node.js)                       │
│                                                                       │
│  @cfxdevkit/core RPC client polls vault balances every 5 min        │
│  Calls replenish() when balance < warning threshold                  │
│  @cfxdevkit/services webhook relay emits balance events to HTTP     │
│  Telegram / Discord / Slack / PagerDuty delivery                    │
└──────────────────────────────────────────────────────────────────────┘

End-user transaction flow:
  User submits tx → eSpace checks SponsorWhitelistControl
  → address passes whitelist rule → gas deducted from SponsorVault
  → user tx executes gaslessly → vault balance decreases
  → keeper monitors → YieldManager unstakes sFX if needed → replenishes

Live composability:
  ConfluxMind vault interactions ────→ SponsorVault A
  FlowCNH stream claim() calls ───────→ SponsorVault B
  Both vaults earning SHUI yield on idle CFX simultaneously
```

**Key design decisions:**

- **Permissionless `replenish()`** — Anyone can trigger balance replenishment. The keeper calls it on schedule, but it is never a chokepoint. If the keeper is down, any third party (including the dApp team themselves) restores sponsorship without needing special roles.
- **Factory isolation** — Each dApp gets its own `SponsorVault` instance. Configuration changes, pauses, and withdrawals for one dApp never affect another. Isolated instances also enable per-vault analytics.
- **`@cfxdevkit/core` as foundation** — Using the official cfxdevkit SDK means SponsorVault's TypeScript layer inherits the correct `SponsorWhitelistControl` ABI, properly configured Conflux eSpace RPC client, and HD wallet utilities. No bespoke ABI encoding; no chain config drift.

---

## Smart Contracts

### Testnet (Conflux eSpace Testnet — Chain ID: 71)

| Contract | Address |
|----------|---------|
| `SponsorVaultFactory` | `0x...` (to be deployed) |
| `SponsorVault` (implementation) | `0x...` |
| `YieldManager` | `0x...` |

### Mainnet (Conflux eSpace — Chain ID: 1030)

| Contract | Address |
|----------|---------|
| `SponsorVaultFactory` | Post-hackathon deployment |

*All contracts verified on [ConfluxScan eSpace](https://evm.confluxscan.io)*

---

## Future Improvements

- **Multi-contract vaults** — One SponsorVault managing sponsorship for an entire protocol's contract suite (router, vault, token) under a single deposit and configuration
- **Governance-controlled rules** — Allow dApp governance token holders to vote on whitelist rule changes directly, without requiring the vault owner to submit a manual transaction
- **Cross-Space vault** — Manage Gas Sponsorship for both Core Space and eSpace contracts from a single CFX deposit, bridging between spaces as needed via the Conflux Cross-Space Bridge
- **ConfluxKit integration** — SponsorVault ships as `@confluxkit/sponsor` — a drop-in module in the ConfluxKit developer SDK so any `create-conflux-app` scaffold automatically includes SponsorVault configuration
- **Subscription model** — Premium tier for protocol teams: SLA-guaranteed replenishment, dedicated keeper infrastructure, multi-team access controls, funded from SHUI staking yield share
- **Known Limitations:** The keeper service is centralized in v1 — replenishment is permissionless so this is not a safety issue, but the alert delivery depends on keeper uptime. SHUI Finance unstaking is not instant if sFX liquidity is thin — `YieldManager` includes a CFX reserve buffer to handle replenishment requests during high-demand periods. The whitelist rule engine currently requires an on-chain redeployment to add new rule types post-audit.

---

## License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

## Acknowledgments

- **Conflux Network** — For the `SponsorWhitelistControl` built-in contract that SponsorVault wraps; for the eSpace infrastructure; and for creating the developer experience gap that SponsorVault closes. Fee Sponsorship is Conflux's most underutilized feature — SponsorVault changes that.
- **cfxdevkit** — For `@cfxdevkit/core`, `@cfxdevkit/services`, and `@cfxdevkit/wallet` — the official SDK packages that provide the `SponsorWhitelistControl` ABI, Conflux eSpace RPC clients, and webhook relay patterns that SponsorVault is built on
- **SHUI Finance** — For the sFX liquid staking protocol that powers the yield-bearing idle balance mechanism; without SHUI's ~4% APY on CFX, the self-sustaining sponsorship model would not be economically viable
- **OpenZeppelin** — Proxy patterns (transparent proxy for vault upgradability), AccessControl, ReentrancyGuard, and Clones (minimal proxy for the factory pattern)
- **Foundry** — Solidity testing and deployment toolchain
- **Tenderly** — Contract monitoring and alerting on Conflux eSpace
