# Thesis

**Prove you called it.**

Thesis turns a trade call into a live onchain market. A trader posts a call
("BTC touches $120,000 by Saturday"), the protocol prices it the moment it is
posted, the crowd backs or challenges it, and an oracle settles it with no
admin in the loop. Every result is scored against the odds the call was given,
so a trader's record measures real edge rather than volume of safe calls.

| Network | Status | App |
|---|---|---|
| QIE mainnet (chain 1990) | Live, contract verified | https://thesis-qie.netlify.app |

Full documentation: [`qie/README.md`](qie/README.md).

---

## Contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Skill score](#skill-score)
- [Thesis on QIE](#thesis-on-qie)
- [Repository layout](#repository-layout)
- [Development](#development)
- [Security model and known limitations](#security-model-and-known-limitations)
- [License](#license)

## The problem

Trading calls are everywhere and accountable nowhere. Anyone can claim they
called the move after the fact; nothing prices a call when it is made, and
nothing keeps a record that can't be edited. Hit rate is easy to game: post
only near-certain calls and you are always right.

Thesis addresses all three:

- **Priced at posting.** Opening odds are computed onchain from distance to
  target, time to deadline and volatility, using the reflection-principle
  probability that price touches a level: `P = 2Φ(−|ln(K/S)| / σ√τ)`.
- **Settled by an oracle, not a person.** A call resolves YES the first time
  an oracle price inside the window reaches the target, and NO at the
  deadline otherwise. Anyone can trigger settlement; nobody can choose the
  outcome.
- **Scored against the odds.** The record rewards calls that beat the market,
  not calls that were obvious.

## How it works

1. **Post.** The trader picks an asset, a direction, a take-profit level and a
   deadline, and seeds the market. The contract computes the opening odds and
   opens the market at that price.
2. **Trade.** Others back the call (YES) or challenge it (NO). Every trade pays
   a 2% fee, part of which goes to the creator of the call.
3. **Resolve.** The first qualifying oracle price at or past the target settles
   the call YES. If none appears before the deadline, it settles NO after a
   short grace period.
4. **Claim and score.** Winners claim their payout; the creator's onchain
   record (hits, misses, skill) updates.

## Skill score

Each settled call scores `(1 if hit, else 0) − opening probability`, using the
odds computed onchain when the call was posted:

| Call | Opening odds | Outcome | Score |
|---|---|---|---|
| Long shot | 20% | Hit | **+0.80** |
| Coin flip | 50% | Missed | −0.50 |
| Near-certain | 90% | Missed | **−0.90** |

Calls posted at fair odds average zero over time, so the leaderboard only rises
for traders with genuine edge.

## Thesis on QIE

A single Solidity contract, `ThesisCalls`, implements pari-mutuel call markets
on QIE mainnet, using the QIE stack end to end:

| QIE component | Role |
|---|---|
| **QIE Blockchain** | `ThesisCalls` on mainnet: [`0xd9047bd3613ee9202659711bC4Cd26866660Ff84`](https://mainnet.qie.digital/address/0xd9047bd3613ee9202659711bC4Cd26866660Ff84#code) (verified source) |
| **QIE Oracle** | BTC, ETH and SOL feeds price each call at posting, settle it round by round (`getRoundData`), and supply realised volatility |
| **QIE / QUSDC** | Each call is staked in native QIE or QUSDC (the caller picks): seeds, bets, payouts and fees |
| **QIE Wallet** | Discovered via EIP-6963; one-click network switch and signing |

**Design highlights**

- **Every oracle round counts.** Before accepting a bet, and before settling NO,
  the contract scans every oracle round it has not yet checked. A touch can't
  be missed, and nobody gains by racing to submit or withhold a proof.
- **Onchain odds and scoring.** `TouchMath` computes touch probabilities with
  fixed-point `ln`, `exp`, `sqrt` and `erfc`; creator statistics (posted, hits,
  misses, skill, volume) live in contract storage.
- **Creator earnings.** Half of every 2% fee accrues to the call's creator,
  claimable at any time.
- **Bounded administration.** Two-step ownership transfer, bounded parameters
  and a pause switch. No owner function sets or changes a call's outcome.
- **No backend required.** The web app is a static site that reads the contract
  and its events directly; an optional keeper proves touches and settles calls
  promptly.

Contract, tests, keeper and app: [`qie/`](qie/). Details and the deployment
record: [`qie/README.md`](qie/README.md).

## Repository layout

| Path | Contents |
|---|---|
| `qie/contracts` | `ThesisCalls` and `TouchMath` (Solidity 0.8.24), Hardhat tests, deploy scripts, keeper |
| `qie/app` | Static Next.js app (viem, EIP-6963 wallets) |

## Development

Node 22:

```bash
cd qie/contracts && npm ci
npx hardhat test                      # contract unit tests
FORK=1 npx hardhat test test/fork.test.js   # against live QIE Oracle feeds

# Local end to end: chain, demo data, app, browser tests
npx hardhat node &
npx hardhat run scripts/dev-chain.js --network localhost
cd ../app && NEXT_PUBLIC_QIE_NETWORK=local npx next build && npx serve out -l 3200 &
node e2e/ui.e2e.cjs
```

Continuous integration runs in [`.github/workflows/qie.yml`](.github/workflows/qie.yml).

## Security model and known limitations

- **Oracle cadence.** Calls settle from published oracle prices. A wick that
  starts and ends between two oracle updates can't be counted.
- **Keys.** Administrative keys are held by a single wallet today. Ownership
  should move to a multisig before significant value is at stake.
- **Unaudited.** The contracts have extensive tests but no third-party audit.
  Use small amounts.
- **Not financial advice.** Thesis is an experimental protocol.

## License

[MIT](LICENSE)
