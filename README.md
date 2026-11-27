<p align="center">
  <img src="brand-export/thesis-x-header-1500x500.jpg" alt="Thesis: prove you called it" width="100%">
</p>

<h1 align="center">Thesis</h1>

<p align="center">
  <strong>Prove you called it.</strong><br>
  Trade calls as onchain markets on QIE: priced at posting, settled by the QIE Oracle, scored for skill.
</p>

<p align="center">
  <a href="https://thesis-qie.netlify.app"><b>Live app</b></a> ·
  <a href="https://mainnet.qie.digital/address/0xd9047bd3613ee9202659711bC4Cd26866660Ff84#code"><b>Verified contract</b></a> ·
  <a href="DOCS.md"><b>Technical docs</b></a> ·
  <a href="https://thesis-qie.netlify.app/docs/"><b>User guide</b></a>
</p>

<p align="center">
  <img alt="Network: QIE mainnet" src="https://img.shields.io/badge/network-QIE%20mainnet%20(1990)-ff6b3d">
  <img alt="Solidity 0.8.24" src="https://img.shields.io/badge/solidity-0.8.24-363636">
  <img alt="Next.js static export" src="https://img.shields.io/badge/app-Next.js%20static-000000">
  <img alt="Tests: 70 contract + keeper" src="https://img.shields.io/badge/tests-70%20contract%20%2B%20keeper-2ea44f">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

---

## Table of contents

- [Overview](#overview)
- [Live deployment](#live-deployment)
- [Features](#features)
- [How it works](#how-it-works)
- [Pricing model](#pricing-model)
- [Skill score](#skill-score)
- [Architecture](#architecture)
- [Smart contract](#smart-contract)
- [Protocol parameters](#protocol-parameters)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Testing and CI](#testing-and-ci)
- [Security model](#security-model)
- [Deployment history](#deployment-history)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Trading calls are everywhere and accountable nowhere. Anyone can claim they
called a move after the fact, nothing prices a call at the moment it is made,
and hit rate is easy to game: post only near-certain calls and you are always
right.

**Thesis turns a trade call into a live onchain market.** A trader posts a
call such as *"BTC touches $120,000 by Saturday"*. The contract prices it from
the QIE Oracle the moment it is posted, the crowd backs it (YES) or challenges
it (NO), and the oracle settles it with no admin in the loop. Every result is
scored against the odds the call was given, so a trader's record measures real
edge rather than a volume of safe calls.

Thesis is built natively for the QIE Blockchain and uses the QIE stack end to
end:

| QIE component | Role in Thesis |
|---|---|
| **QIE Blockchain** (EVM, chain 1990) | Hosts the `ThesisCalls` contract and its `TouchMath` odds library |
| **QIE Oracle** | BTC, ETH and SOL feeds price each call at posting, settle it round by round (`getRoundData`), and supply realised volatility |
| **QIE** (native coin) | Stake option: seeds, bets, payouts and fees, sent as transaction value with no approval step |
| **QUSDC** (QIE Stable Coin) | Stake option: seeds, bets, payouts and fees |
| **QIE Wallet** | Discovered through EIP-6963 (`me.qiewallet`); one-click network switch and signing |
| **QIE Pass / QIE ID** | Sign in with a `.qie` name; display name and badge in the app |

## Live deployment

| Item | Value |
|---|---|
| Web app | https://thesis-qie.netlify.app |
| Network | QIE mainnet, chain ID `1990` |
| `ThesisCalls` (v5) | [`0xd9047bd3613ee9202659711bC4Cd26866660Ff84`](https://mainnet.qie.digital/address/0xd9047bd3613ee9202659711bC4Cd26866660Ff84#code) (verified source) |
| `TouchMathLib` (linked odds library) | [`0x72EAFF835a90DD230D2A4E962819778bC109b265`](https://mainnet.qie.digital/address/0x72EAFF835a90DD230D2A4E962819778bC109b265#code) (verified source) |
| Deployment block | `12215743` |
| Explorer | https://mainnet.qie.digital |
| Default RPC | `https://rpc1mainnet.qie.digital` |

## Features

- **Priced at posting.** Opening odds are computed onchain from spot price,
  distance to target, time to deadline and volatility. Nobody sets them by hand.
- **Settled by the oracle, not a person.** The first QIE Oracle round inside
  the window that reaches the target settles the call YES; otherwise it
  settles NO after the deadline. Anyone can trigger settlement; nobody can
  choose the outcome.
- **Every oracle round counts.** Before accepting a bet, a proof or a NO
  settlement, the contract scans every oracle round it has not yet checked, in
  order. A touch cannot be missed, and nobody gains by racing to submit or
  withhold a proof.
- **Skill, not hit rate.** Each result is scored against its opening odds, and
  creator statistics (posted, hits, misses, skill, volume) live in contract
  storage.
- **Creator earnings.** Half of every 2% trading fee goes to the call's
  creator, claimable at any time.
- **Two stake options.** Each call is staked in native QIE or in QUSDC, chosen
  by its creator.
- **Shareable calls.** Every call has a link that unfurls into its own preview
  card on X, Telegram, Discord and other platforms.
- **No backend required.** The app is a static site that reads the contract and
  its events directly. An optional keeper makes proofs and settlement prompt.
- **Bounded administration.** Two-step ownership transfer, bounded parameters
  and a pause switch. No owner function sets or changes a call's outcome, and
  pot money can only go to winners.

## How it works

```mermaid
flowchart LR
    A["Post<br/>creator seeds the call"] --> B["Trade<br/>crowd backs (YES)<br/>or challenges (NO)"]
    B --> C{"QIE Oracle round<br/>reaches the target<br/>inside the window?"}
    C -- yes --> D["Settles YES"]
    C -- "no, deadline passes" --> E["Settles NO"]
    C -- "oracle never prints<br/>past the deadline" --> F["Void: full refunds"]
    D --> G["Winners claim<br/>creator's skill score updates"]
    E --> G
```

1. **Post.** The creator picks an asset (BTC, ETH or SOL), a direction, a
   target price, a deadline and a stake token, and seeds the market.
   `createCall` reads the QIE Oracle, computes the opening odds onchain, and
   opens the YES and NO pools at those odds. The target must be at least 1%
   from the latest price, and further when the latest print is older.
2. **Back or challenge.** `bet(id, yes, amount)` in the call's token. Each bet
   pays a 2% fee: half to the call's creator, half to the treasury. Winners
   split the whole pot. Betting closes in the last 10% of the window, and
   pauses while the latest print is within 0.25% of the target or over three
   hours old.
3. **Settle from the oracle.** The first oracle round inside the window at or
   past the target settles YES (`proveTouch`). NO wins only once the oracle
   has printed past the deadline (`settle`). YES bets placed while the round
   just before the touching one was the latest are refunded in full, fee
   included, because they could have been betting on a move the oracle had not
   yet printed. A call that touches in the first round after posting is void.
4. **Claim and score.** Winners claim their payouts (`claim`), creators claim
   their fees (`claimCreatorFees`), and the creator's onchain record updates.
   If the oracle never prints past the deadline, `voidCall` refunds everyone
   after three days, and settles the call instead whenever the oracle can.

`proveTouch`, `sync`, `settle` and `voidCall` are permissionless: anyone,
including the app's users, can call them. The keeper only makes them prompt.

## Pricing model

Opening odds use the reflection-principle probability that a price touches a
level before a deadline:

```
P(touch) = 2 · Φ( −|ln(K / S)| / (σ · √τ) )
```

where `S` is the latest oracle price, `K` the target, `σ` the feed's realised
volatility and `τ` the time to the deadline. The implementation:

- runs in fixed point onchain (`TouchMath`, built on Solady's `lnWad`,
  `expWad` and `sqrtWad`, with a fixed-point `erfc`);
- measures `τ` from the latest oracle print, so the unseen time since that
  print counts;
- applies a discrete-monitoring correction, because the oracle prints in
  rounds rather than every tick (the typical gap between rounds is stored per
  feed);
- rejects a call whose opening odds fall outside 1% to 99%.

Volatility and round gaps are measured from QIE Oracle history and kept
current by the keeper, which may move volatility by at most 2x, at most once an
hour.

## Skill score

Each settled call that was seeded with at least the token's scoring size adds
the following to its creator's onchain score:

```
score = (1 if hit, else 0) − opening probability
```

| Call | Opening odds | Outcome | Score |
|---|---|---|---|
| Long shot | 20% | Hit | **+0.80** |
| Coin flip | 50% | Missed | −0.50 |
| Near-certain | 90% | Missed | **−0.90** |

Calls posted at fair odds average zero over time, so a creator's score only
rises with genuine edge. Whether a call counts is fixed when it is posted, so
nobody can choose afterwards which calls are scored. The leaderboard ranks
skill per scored call once a creator has three scored calls.

## Architecture

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI["Static Next.js app<br/>(viem, Reown, EIP-6963 wallets)"]
        W["QIE Wallet or<br/>any EVM wallet"]
    end
    subgraph Netlify["Netlify"]
        S["Static export (out/)"]
        P["qie-pass function<br/>QIE ID sign-in"]
        SH["share function<br/>per-call link previews"]
    end
    subgraph QIE["QIE mainnet (chain 1990)"]
        TC["ThesisCalls"]
        TM["TouchMathLib"]
        O["QIE Oracle feeds<br/>BTC / ETH / SOL"]
        Q["QUSDC"]
    end
    K["Keeper (Node.js, Docker)<br/>proves, syncs, settles, voids,<br/>posts volatility"]

    UI -- reads calls and events --> TC
    W -- signs transactions --> TC
    UI --> P
    SH -- reads call --> TC
    TC --> TM
    TC -- getRoundData --> O
    TC -- transfers --> Q
    K -- transactions --> TC
    K -- reads --> O
```

| Component | Path | Description |
|---|---|---|
| Contracts | [`contracts/`](contracts/) | `ThesisCalls` (markets, settlement, scoring) and `TouchMath` / `TouchMathLib` (odds, deployed as a linked library to fit the 24 KB EIP-170 limit). Hardhat project. |
| Keeper | [`contracts/scripts/keeper.js`](contracts/scripts/keeper.js) | Proves touches as soon as a crossing round appears, keeps open calls' round checks caught up, settles or voids calls, and posts volatility. Retries stuck transactions with a higher gas price, caps transactions per tick, refuses to run on the wrong chain, and serves `/health`. |
| Web app | [`app/`](app/) | Static Next.js export. Reads everything from the chain; no database. |
| Sign-in function | [`app/netlify/functions/qie-pass.mjs`](app/netlify/functions/qie-pass.mjs) | QIE Pass (Sign in with QIE ID) and the wallet badge, server side. Sessions are sealed (AES-256-GCM) in HttpOnly cookies and are for display only. |
| Share function | [`app/netlify/functions/share.mjs`](app/netlify/functions/share.mjs) | `/s/<id>` serves a call's Open Graph and X card tags and a 1200x630 card image, then forwards to the call page. |

The keeper is selective: it acts on calls that count toward skill or hold at
least the token's scoring size from other traders. Tiny calls nobody else bet
on are left to their creator, so spam cannot drain the keeper. Outcomes never
depend on the keeper.

## Smart contract

`ThesisCalls` is written in Solidity 0.8.24 (optimizer on, 200 runs, via IR)
and uses OpenZeppelin's `SafeERC20` and `ReentrancyGuard`. The QIE Oracle feeds
are Chainlink-style aggregators.

### Public interface

| Who | Function | Purpose |
|---|---|---|
| Anyone | `createCall(token, feed, above, strike, end, seed, text)` | Post a call and seed its pools at the onchain opening odds |
| Anyone | `bet(id, yes, amount)` | Back (YES) or challenge (NO) a call in its stake token |
| Anyone | `proveTouch(id, roundId)` | Settle YES with the first oracle round at or past the target |
| Anyone | `sync(id, maxRounds)` | Advance a call's oracle-round scan |
| Anyone | `settle(id)` | Settle NO once the deadline and grace period have passed and the oracle has printed past the deadline |
| Anyone | `voidCall(id)` | Void and refund a call the oracle never settled, or settle it if it now can |
| Winners | `claim(id)`, `claimTo(id, to)` | Collect a payout or refund |
| Creators | `claimCreatorFees(token)`, `claimCreatorFeesTo(token, to)` | Collect earned creator fees |
| Views | `getCall`, `getCalls`, `quote`, `position`, `claimable`, `betStatus`, `previewOpenBps`, `minDistanceNow`, `getCreators`, `callCount` | Read state, preview odds and quote bets |
| Keeper or owner | `setVolatility(feed, volBps, monitorSecs)` | Update a feed's volatility and round gap (keeper: at most 2x, at most hourly) |
| Owner | `setParams`, `setStakeToken`, `setFeed`, `setKeeper`, `setTreasury` | Configure within hard-coded bounds |
| Owner | `setPaused(bool)` | Pause new calls and bets; claims and settlement keep working |
| Owner | `transferOwnership(to)`, `acceptOwnership()` | Two-step ownership transfer |
| Owner or treasury | `withdrawTreasury(token)` | Withdraw the treasury's share of fees only |
| Owner | `emergencyVoid(id)` | Void a call still unsettled 30 days after its void period, refunding every stake |

## Protocol parameters

Launch values from [`contracts/scripts/params.js`](contracts/scripts/params.js):

| Parameter | Value |
|---|---|
| Trading fee | 2% per bet (1% to the creator, 1% to the treasury) |
| Call window | 30 minutes to 8 days |
| Settlement grace period | 5 minutes |
| Maximum oracle age for new calls and bets | 3 hours |
| Target distance from the latest price | 1% to 50% (further with an older print: z = 3) |
| Allowed opening odds | 1% to 99% |
| Betting pause near the target | within 0.25% |
| Betting closes | in the last 10% of the window |
| Void after (no oracle print past the deadline) | 3 days |

Stake limits per token:

| Token | Minimum seed | Maximum seed | Minimum bet | Scoring seed |
|---|---|---|---|---|
| QUSDC | 2 | 250 | 0.5 | 5 |
| QIE | 0.005 | 1,500 | 0.001 | 30 |

QIE Oracle feeds and tokens on mainnet:

| Asset | Address |
|---|---|
| BTC/USD feed | `0x9E596d809a20A272c788726f592c0d1629755440` |
| ETH/USD feed | `0x4bb7012Fbc79fE4Ae9B664228977b442b385500d` |
| SOL/USD feed | `0xe86999c8e6C8eeF71bebd35286bCa674E0AD7b21` |
| QUSDC | `0x3F43DA82eC9A4f5285F10FaF1F26EcA7319E5DA5` |
| QIE (native) | `address(0)` |

## Repository structure

```
.
├── app/                        Web app (static Next.js export)
│   ├── app/                    Routes: landing, docs, calls feed, post, trade, profile, leaderboard, stats
│   ├── components/             UI components
│   ├── lib/                    Chain config, ABI, wallet, QIE ID, pricing and formatting helpers
│   ├── netlify/functions/      qie-pass (sign-in) and share (link previews)
│   ├── e2e/                    Browser suite and function tests
│   ├── public/                 Static assets, headers and redirects
│   └── scripts/                CSP hashing, function bundling, Netlify deploy
├── contracts/                  Hardhat project
│   ├── contracts/              ThesisCalls.sol, TouchMath.sol, TouchMathLib.sol, test mocks
│   ├── test/                   Contract, keeper and mainnet-fork tests
│   ├── scripts/                Deploy, keeper, parameters, local dev chain, ABI export
│   ├── deployments/            Deployed addresses per network
│   └── Dockerfile.keeper       Keeper container image
├── brand-export/               Logo and banner
├── .github/workflows/qie.yml   Continuous integration
├── DOCS.md                     Detailed protocol and operations notes
├── package.json                pnpm workspace root
└── pnpm-workspace.yaml
```

## Getting started

### Prerequisites

- Node.js 22
- pnpm 10 (the version is pinned in `package.json`; `corepack enable` picks it up)
- npm (for the contracts package)

### Install

```bash
git clone https://github.com/swishgen/Thesis.git
cd Thesis
pnpm install                         # web app (pnpm workspace)
(cd contracts && npm ci)             # contracts, keeper and scripts
```

### Run the tests

```bash
cd contracts
npx hardhat test test/ThesisCalls.test.js test/keeper.test.js   # 70 contract and keeper tests
FORK=1 npx hardhat test test/fork.test.js                        # against the live QIE Oracle (mainnet fork)
```

### Run the full stack locally

The local stack runs a Hardhat chain with mock oracle feeds at live prices
and demo calls, so the app works end to end without real funds:

```bash
# 1. Local chain with demo data
cd contracts
npx hardhat node &
npx hardhat run scripts/dev-chain.js --network localhost

# 2. App pointed at the local chain
cd ../app
NEXT_PUBLIC_QIE_NETWORK=local pnpm run build
npx serve out -l 3200 &              # http://localhost:3200

# 3. Browser suite (41 checks, requires Playwright)
node e2e/ui.e2e.cjs
```

For development with hot reload, run `pnpm dev` in `app/` (port 3200).

## Configuration

### Web app (`app/`, build time)

Production values are committed in [`app/.env.production`](app/.env.production)
because they ship in the site's JavaScript and are public by design.

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_QIE_NETWORK` | `mainnet` (default), `testnet` or `local` |
| `NEXT_PUBLIC_CALLS_ADDRESS` | `ThesisCalls` address |
| `NEXT_PUBLIC_DEPLOY_BLOCK` | Block from which events are read |
| `NEXT_PUBLIC_RPC_URL` | Optional RPC override |
| `NEXT_PUBLIC_REOWN_PROJECT_ID` | Reown project ID for the wallet picker |
| `NEXT_PUBLIC_QIE_ID_WIDGET_ID` | Optional QIE ID widget ID |

### Netlify functions (runtime secrets)

| Variable | Description |
|---|---|
| `QIE_PASS_PUBLIC_KEY`, `QIE_PASS_SECRET_KEY` | QIE Pass API credentials |
| `QIE_PASS_API_URL` | Optional QIE Pass API base URL |
| `SESSION_SECRET` | Key that seals session cookies (the function fails closed without it) |
| `ALLOWED_HOSTS` | Optional extra hosts allowed to use sign-in, such as a custom domain (comma-separated) |
| `THESIS_CALLS`, `THESIS_RPC`, `THESIS_SITE` | Contract, RPC and site URL for link previews |

### Keeper

| Variable | Description |
|---|---|
| `KEEPER_KEY` | Keeper wallet private key (secret; keeper role only) |
| `CALLS_ADDRESS` | `ThesisCalls` address |
| `RPC_URL` | QIE RPC endpoint |
| `CHAIN_ID` | Chain the keeper refuses to leave |
| `PORT` | Enables the `/health` endpoint (503 on low gas, failures or stalled ticks) |
| `KEEPER_INTERVAL_MS`, `MAX_TX_PER_TICK`, `TICK_LIMIT_MS`, `TX_TIMEOUT_MS`, `VOL_EVERY_SECS`, `MIN_GAS_QIE` | Tuning |

### Contract deployment

| Variable | Description |
|---|---|
| `QIE_DEPLOYER_KEY` | Deployer private key (environment only, never committed) |
| `TREASURY`, `KEEPER` | Optional; default to the deployer |
| `STAKE_TOKEN` | Optional; defaults to QUSDC on mainnet |
| `QIE_MAINNET_RPC`, `QIE_TESTNET_RPC` | Optional RPC overrides |

## Deployment

### Contracts

```bash
cd contracts
QIE_DEPLOYER_KEY=0x… npx hardhat run scripts/deploy.js --network qieMainnet
```

The script deploys `TouchMathLib` and `ThesisCalls`, enables both stake tokens
and the three oracle feeds, and writes the addresses to
`deployments/<network>.json`. Verify the source on the QIE explorer with
`npx hardhat verify` (constructor arguments are in
[`scripts/verify-args.js`](contracts/scripts/verify-args.js)). After a
contract change, run `npm run abi` to regenerate the keeper's ABI and
`app/lib/abi.ts`; CI fails if they drift from the build.

Testnet (chain 1983) is configured as `--network qieTestnet`.

### Keeper

The keeper runs as a container built from
[`contracts/Dockerfile.keeper`](contracts/Dockerfile.keeper) (Node 22 slim,
pinned by digest, runs as a non-root user):

```bash
cd contracts
docker build -f Dockerfile.keeper -t thesis-keeper .
docker run -e KEEPER_KEY=0x… -e CALLS_ADDRESS=0x… -e RPC_URL=https://rpc1mainnet.qie.digital -e PORT=8080 thesis-keeper
```

Assign the keeper role from the owner wallet with `setKeeper(<address>)`, and
keep the keeper wallet funded with a small amount of QIE for gas.

### Web app

The app is deployed to Netlify as a static export with two functions. With
the Netlify site's base directory set to `app`:

```bash
cd app
NETLIFY_AUTH_TOKEN=… NETLIFY_SITE_ID=… node scripts/deploy-netlify.mjs
```

The deploy script builds with the mainnet settings, checks the build points
at the right contract, waits for CI to pass on the commit, uploads, smoke-tests
the live site, and restores the previous deploy if anything fails. The build
adds a hashed Content Security Policy for every page.

## Testing and CI

| Suite | Command | Coverage |
|---|---|---|
| Contract tests | `npx hardhat test test/ThesisCalls.test.js` | 56 tests: odds math against a float reference, both audits' attack cases, native-QIE payouts and re-entry, scoring fixed at posting, voids over a backlog, and an invariant fuzz across both stake tokens |
| Keeper tests | `npx hardhat test test/keeper.test.js` | 14 tests, including spam calls and the per-tick transaction budget |
| Mainnet fork | `FORK=1 npx hardhat test test/fork.test.js` | Against the live QIE Oracle feeds |
| Sign-in function | `node --test e2e/qie-pass.test.mjs` | QIE Pass sign-in, sessions, nonces, rate limits and the audit cases |
| Function bundles | `node --test e2e/functions.test.mjs` | Share links, canonical URLs and headers on the bundles as they ship |
| Browser suite | `node e2e/ui.e2e.cjs` | 41 end-to-end checks against a local chain |

[GitHub Actions](.github/workflows/qie.yml) runs the contract and keeper
tests, the ABI drift check, the app typecheck, both function suites, the
production build (checking it targets the mainnet contract and no local
chain) and the browser suite on every push and pull request. Actions are
pinned to commit SHAs and the workflow token is read-only.

## Security model

- **Oracle trust.** Settlement trusts the QIE Oracle's published rounds.
  Rounds are typically 2 to 6 minutes apart and sometimes hours apart in quiet
  markets, so a move that starts and ends between two rounds cannot count. The
  opening odds account for this.
- **No outcome control.** No owner or keeper function sets or changes a call's
  outcome. Pot money can only go to winners; the owner can withdraw the
  treasury's share of fees only.
- **Bounded administration.** Parameters can only be tuned within hard-coded
  bounds. Pausing stops new calls and bets, but claims and settlement always
  work. Ownership transfers in two steps.
- **Hot-key limits.** The keeper can only prove, sync, settle, void, and move
  volatility by at most 2x per hour. Anyone can perform every keeper action.
- **Funds are never stuck.** Calls the oracle cannot settle are voided with
  full refunds after three days, and the owner can force a void 30 days after
  that.
- **Sessions are display-only.** The QIE Pass session shows a name and badge;
  every transaction is signed by the user's own wallet, and nothing onchain
  trusts the session.
- **Keys.** Administrative keys are held by a single wallet today. Ownership
  should move to a multisig before significant value is at stake.
- **Audit status.** The contracts went through internal review rounds whose
  attack cases are covered by tests, but have no third-party audit. Use small
  amounts.

Thesis is an experimental protocol and nothing here is financial advice.

## Deployment history

| Version | Address | Status |
|---|---|---|
| v5 | [`0xd9047bd3613ee9202659711bC4Cd26866660Ff84`](https://mainnet.qie.digital/address/0xd9047bd3613ee9202659711bC4Cd26866660Ff84#code) | Live |
| v4 | [`0xf083a2ACD7a170B453EB9Be891dcbA80fa378b1C`](https://mainnet.qie.digital/address/0xf083a2ACD7a170B453EB9Be891dcbA80fa378b1C#code) | Retired |
| v3 | [`0xc5346cf73729D02ecD339AA101457bddB9337c85`](https://mainnet.qie.digital/address/0xc5346cf73729D02ecD339AA101457bddB9337c85#code) | Retired |
| v2 | [`0x6945294DD8E8Cab0A39aff48Df97EaAB67742AEf`](https://mainnet.qie.digital/address/0x6945294DD8E8Cab0A39aff48Df97EaAB67742AEf#code) | Paused |

Changes in v5 over v4: only YES bets are refunded when a call touches right
after them, hits and misses count scored calls only, the owner can void a call
stuck 30 days past its void period, and the keeper can move volatility at most
2x an hour.

## Contributing

Issues and pull requests are welcome. Before opening a pull request:

1. Run the contract and keeper tests and the app typecheck (`pnpm exec tsc --noEmit` in `app/`).
2. If you changed a contract, run `npm run abi` in `contracts/` and commit the regenerated ABIs.
3. Keep secrets out of the repository: keys and API secrets belong in environment variables only.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Swish.
