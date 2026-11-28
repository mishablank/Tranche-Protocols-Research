# Tranche Protocols Research

> **Eight DeFi yield-tranching chassis, side by side. Seven untested theories. One that has actually absorbed real losses on real defaults.**

[![Live](https://img.shields.io/badge/live-trancheprotocol.com-C44A36.svg)](https://trancheprotocol.com/)
[![Updated](https://img.shields.io/badge/updated-Nov%202026-blue.svg)](https://trancheprotocol.com/)
[![Build](https://img.shields.io/badge/build-none%20·%20single%20file-lightgrey.svg)](index.html)
[![License: BSL-1.0](https://img.shields.io/badge/license-BSL--1.0-green.svg)](LICENSE)

A *tranche* is French for "slice" – in structured finance, a slice of the same loan book carved out by where it sits in the loss waterfall. Junior takes the first dollar of loss and gets paid a premium for it; Senior is protected up to a defined cushion and accepts a thinner, steadier coupon. **Tranche Research** is a 14-slide research brief on the eight protocols trying to rebuild that machinery on-chain, and on the single question that separates them: *when the losses actually arrive, does the waterfall hold?*

Seven of the eight have never found out – including Mezzanine, which went live in October 2026 and has paid six weeks of yield without a single loss event. The eighth, Goldfinch V1, has – three documented defaults and ~$17.9M of writedowns, ~$7.0M of it landing on Junior exactly as designed. That asymmetry is the spine of the deck. Goldfinch has since wound down – GIP-87 passed in June 2026 – which makes it a closed book rather than a running experiment, and the loss data final rather than a snapshot.

Written to answer an insurance-vault design question – which chassis could actually sit under a vault that has to pay claims out of a subordinated capital cushion – and published because the side-by-side didn't exist anywhere else.

**[→ Read it at trancheprotocol.com](https://trancheprotocol.com/)**

---

## What's in it

- **Eight chassis compared on one matrix** – core abstraction, senior and junior instruments, loss waterfall, both yield sources, yield-split mechanism, lockups, underlying assets, live products, and the closest TradFi analogue for each.
- **The case against looping** – why one risk profile for a whole vault socializes loss, why phantom TVL hides insolvency, and what ranked loss changes. With the two 2025 worked examples: the wstETH:ETH unwind on Aave and Stream Finance's ~$285M cross-protocol blast radius.
- **The counterpoint, stated fairly** – tranching only delivers ranked loss when the underlying is predictable. Over an actively managed vault, the senior tranche is mostly a leveraged bet on the curator. Procyclical buffers, oracle and contract risk hitting both tranches *pari passu*, and binary DeFi tails all get their own bullet.
- **A worked example, end to end** – $100 into Royco, split ~$70/$30, run through five loss states from +8% yield down to −40%, showing where Junior is wiped and Senior starts to bleed.
- **The only real proof point** – Goldfinch V1's three defaults (Tugende Kenya, Stratos, Lend East) broken out by pool size, total writedown, Backer capital wiped, Senior portion, and what was backstopped off-protocol. Plus the June 2026 GIP-87 wind-down and why it leaves the V1 tranching analysis intact: the waterfall ranked losses as specified, the underwriting behind it is what ended the protocol.
- **Five cross-cutting lenses** – where the first dollar of loss lands, who sets the yield split, how general the chassis is, liquid vs. locked, and what happens to Senior once Junior is exhausted.
- **An August 2026 postscript on Morpho Midnight** – why the fixed-rate launch isn't a ninth chassis but *is* the benchmark every senior coupon now has to clear against.
- **A November 2026 postscript on Mezzanine going live** – the published docs checked line by line against the deployed contracts of its first vault, the Hastra Optimizer: what matches (tranche tokens, fees, epochs, exit delays), what doesn't (a "ratio-responsive" risk premium that is a constant on-chain, capacity limits that are switched off, an execution reserve that can't be located), and what the docs don't say at all (~3.4× leverage underneath the tranches, so a 22%-of-NAV Junior is ~6.5% of the collateral book).

## The eight chassis

| # | Chassis | Shape | Status |
|---|---|---|---|
| 01 | **Royco Dawn** | Two-tranche wrapper over any yield source; dynamic utilization curve; observation-period loss recognition | Live |
| 02 | **Infinifi** | Stablecoin issuer with a three-tier deposit waterfall (iUSD → siUSD → liUSD) | Live |
| 03 | **Strata** | The purist generalized two-tranche chassis; guaranteed senior minimum + uncapped upside | Live |
| 04 | **Covenant** | Yield Coin / Leverage Coin per market; pro-rata senior haircut, no time priority | Live |
| 05 | **Knox Finance** | Fixed-maturity three-tier (Senior / Spectrum / Junior); the only contractual fixed senior coupon | Live |
| 06 | **Goldfinch V1** | Per-loan Senior/Junior over real-world private credit | **Tested – and wound down** |
| 07 | **Lotus Protocol** | LLTV-ordered tranches inside one lending market; RWA yield floor under Senior | Pre-launch |
| 08 | **Mezzanine** | One Senior/Junior vault per curator-run strategy; first vault loops Hastra PRIME/AUTO on Morpho and Kamino | Live (Oct 2026) |

Lotus is covered narratively but held out of the matrix – it is not live with public on-chain data. Mezzanine joined the matrix in November 2026, once its first vault was live and readable on-chain.

## How the deck is built

```
index.html          ← the entire deck: 14 <section class="slide"> blocks,
     │                inline <style>, no framework, no JS build step
     ├─ fonts        → Fraunces + Inter, Google Fonts (only external request)
     ├─ favicon.*    → .ico / .svg / .png / apple-touch-icon
     └─ og.png       → 2000×1050 social card, absolute-URL'd in the meta tags
     ↓
wrangler.jsonc      ← static-asset Worker, name "tranche-research", assets dir "."
     ↓
git push origin main
     ↓
Cloudflare auto-build  →  https://trancheprotocol.com/
                          https://tranche-research.blankm.workers.dev/
```

One file, no dependencies, no toolchain. Open `index.html` in a browser and you have the whole thing. That is deliberate: the deck should still render in ten years without a lockfile resolving.

## Repo layout

| Path | Purpose |
|---|---|
| `index.html` | The deck. All 14 slides, all styling, ~90 KB |
| `og.png` | Social preview card (2000×1050) |
| `favicon.ico` · `favicon.svg` · `favicon.png` · `apple-touch-icon.png` | Icon set |
| `wrangler.jsonc` | Cloudflare static-asset Worker config |
| `LICENSE` | Boost Software License 1.0 |

## Local preview

```bash
git clone https://github.com/mishablank/tranche-research.git
cd tranche-research
python3 -m http.server 8000     # then open http://localhost:8000
```

Or, to preview exactly as Cloudflare serves it:

```bash
npx wrangler dev
```

## Deploying

The repo is git-connected to Cloudflare, so **any push to `main` redeploys automatically** – no manual step, no CLI. Pushes typically go live within a minute.

If you fork it and want your own deployment: change `name` in [`wrangler.jsonc`](wrangler.jsonc), then either connect the repo in the Cloudflare dashboard (Workers & Pages → Create → Connect to Git, framework preset *None*, build command blank, output dir `/`) or run `npx wrangler deploy`. Keep the config `name` and the Worker name in sync – a mismatch silently creates a second Worker instead of updating the first.

Editing the deck means editing `index.html` directly. Slides are numbered in two places – the `data-slide="NN / 14"` attribute on each `.top-bar` and the footer – so adding a slide means renumbering both.

## Sources and method

Every figure is drawn from protocol documentation, public defaults write-ups, DefiLlama, or direct contract reads, and is dated in place rather than presented as evergreen. Where a number moves – Infinifi's tier APYs, Midnight's TVL – the deck states the capture date next to it. Knox deliberately has no platform-wide APY because its parameters are set per pool at deployment, and the deck says so instead of inventing an average.

The Goldfinch default table is reconstructed from public documentation and the figures are approximate; it is the one dataset in the deck describing losses that actually happened, so it is flagged as approximate rather than quietly rounded.

The Goldfinch wind-down figures – GIP-87's 1,052,820 GFI cast against a 250,000 quorum, ~$56M outstanding across eight borrowers, ~$1.63M remaining TVL, the ~30% depositor recovery and Warbler Labs' $7M – are from [The Defiant's coverage](https://thedefiant.io/news/defi/goldfinch-finance-winds-down-depositors-report-50m-defaults) and the DefiLlama numbers it cites, as of June 2026.

### Mezzanine (November 2026 revision)

The Mezzanine material was rebuilt from four independent sources and reconciled, as of 28 Nov 2026:

- **Docs** – all 65 pages of [docs.mezz.finance](https://docs.mezz.finance/) (last edited 2 Nov 2026).
- **Chain** – direct reads at Ethereum block 26,515,371 of the IssuanceVault [`0xBB03…FFA2`](https://eth.blockscout.com/address/0xbb03549117e38103589774ae1d6338d1b237ffa2), mzUSD [`0x1BBa…10a6`](https://eth.blockscout.com/address/0x1bba049d3869e8d467f38e52aca8e99d64e310a6), msHastra [`0x0e24…6649`](https://eth.blockscout.com/address/0x0e246e5fa94e90ab784b03961c35aad9999b6649), mjHastra [`0x6F5d…96A1`](https://eth.blockscout.com/address/0x6f5d94dc0c8bbf052abf024259d087da45ad96a1), the LossManager, NavOracleAutomation and AccessManager, plus their full event history since deployment on 12 Oct 2026. Source code is verified on Sourcify. Fees, epoch length, exit delays, the 80/20 base/premium split, the absence of any `LossApplied` event, the six `YieldDistributed` events, role assignments and timelock delays all come from here.
- **Audits** – the reports themselves, not the summaries: [Sherlock](https://github.com/sherlock-protocol/sherlock-reports/tree/main/audits) (two PDFs filed 2026.09.08; audited 26 Feb – 5 Mar and 20 – 21 Mar 2026), [ChainSecurity](https://www.chainsecurity.com/security-audit/mezzanine-finance) (30 Apr 2026) and [Certora](https://www.certora.com/reports/mezzanine-fv) (formal verification, 15 Mar – 24 Apr 2026). Finding counts are quoted from each report's own summary table.
- **Third parties** – [DefiLlama](https://defillama.com/protocol/mezzanine) and its [adapter source](https://github.com/DefiLlama/DefiLlama-Adapters/tree/main/projects/mezzanine) for collateral, debt and net TVL across Ethereum and Solana; Hastra's [help centre](https://help.hastra.io/) and the Morpho and Kamino APIs for what PRIME, AUTO and wYLDS are and where they are listed.

Derived figures: leverage (~3.4×) is DefiLlama collateral over net TVL; the "~6.5% of the collateral book" cushion is Junior `totalAssets` over DefiLlama collateral; annualised tranche yields compound the 26 Nov epoch's `YieldNotified` amounts over 28 Nov tranche assets, and agree with the app's displayed APYs to within 0.1 point.

## Known gaps

- **Mezzanine – parameters the docs defer to the app.** The target Senior:Junior ratio, the premium bounds and the minimum deposits are described in the docs as "shown on the vault page" and were not found there or on-chain; on-chain the premium share is a plain constant.
- **Mezzanine – execution reserve not located.** The docs describe at least $50k of mzUSD held in a multisig escrow. On 28 Nov 2026 the only mzUSD outside the two tranche contracts was ~$9.6k in the two fee-receiver wallets. The reserve may be held in another form; it could not be confirmed.
- **Mezzanine – audited vs. deployed code not diffed.** The three public reviews cover a USDC-based, three-tranche build from Feb–Apr 2026. The live vault uses wYLDS as its base asset, two tranches and a pass-through allowlist. The deployed bytecode was not compared against the audited commits, and the Opsek / SEAL operational-security certification named in the docs could not be independently confirmed.
- **Mezzanine – second-hand and single-source items.** Launch date (5 Nov), the founder attribution and the November borrow-rate spikes come from Mezzanine's X posts as relayed by newsletters, since X is login-walled. The curator's name (Tetration) appears only in the app. The Solana leg of the strategy is taken from DefiLlama's adapter rather than re-derived.
- **Lotus is still pre-launch**, so its loss-containment claims are documentation, not observed behaviour.

## License

[Boost Software License 1.0](LICENSE) © 2026 Mikhail Blank

The analysis is research, not investment advice. Figures are approximate and dated; verify anything load-bearing against the protocol's own documentation before acting on it.
