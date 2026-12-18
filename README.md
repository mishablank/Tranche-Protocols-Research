# Tranche Protocols Research

> **Eight DeFi yield-tranching chassis, side by side. In May 2026 one had absorbed a real loss. By December, three have. Five are still theories.**

[![Live](https://img.shields.io/badge/live-trancheprotocol.com-C44A36.svg)](https://trancheprotocol.com/)
[![Updated](https://img.shields.io/badge/updated-Dec%202026-blue.svg)](https://trancheprotocol.com/)
[![Build](https://img.shields.io/badge/build-none%20·%20single%20file-lightgrey.svg)](index.html)
[![License: BSL-1.0](https://img.shields.io/badge/license-BSL--1.0-green.svg)](LICENSE)

A *tranche* is French for "slice" – in structured finance, a slice of the same loan book carved out by where it sits in the loss waterfall. Junior takes the first dollar of loss and gets paid a premium for it; Senior is protected up to a defined cushion and accepts a thinner, steadier coupon. **Tranche Research** is a 15-slide research brief on the eight protocols trying to rebuild that machinery on-chain, and on the single question that separates them: *when the losses actually arrive, does the waterfall hold?*

When the deck was written, seven of the eight had never found out. Goldfinch V1 had – three documented defaults and ~$17.9M of credit losses, about two-thirds of which landed on the Senior Pool – and then wound down in June 2026, which makes it a closed book. During 2026 two more were tested. A Strata Junior tranche was written down to zero when its underlying redeemed at $0.51, with Senior taking a cut behind it. Royco's Junior share price fell to 0.42 inside an observation period when apxUSD lost its peg, and a small Junior loss was reported on a bitcoin market. In each case the waterfall kept its order; in two of three the order was not enough – and at Goldfinch the sponsor and the DAO then paid part of the loss back from outside it. That is now the spine of the deck.

Written to answer an insurance-vault design question – which chassis could actually sit under a vault that has to pay claims out of a subordinated capital cushion – and published because the side-by-side didn't exist anywhere else.

**[→ Read it at trancheprotocol.com](https://trancheprotocol.com/)**

---

## What's in it

- **Eight chassis compared on one matrix** – core abstraction, senior and junior instruments, loss waterfall, both yield sources, yield-split mechanism, lockups, underlying assets, live products, and the closest TradFi analogue for each.
- **The case against looping** – why one risk profile for a whole vault socializes loss, why phantom TVL hides insolvency, and what ranked loss changes. With the two 2025 worked examples: the wstETH:ETH unwind on Aave and Stream Finance's ~$285M cross-protocol blast radius.
- **The counterpoint, stated fairly** – tranching only delivers ranked loss when the underlying is predictable. Over an actively managed vault, the senior tranche is mostly a leveraged bet on the curator. Procyclical buffers, oracle and contract risk hitting both tranches *pari passu*, and binary DeFi tails all get their own bullet.
- **A worked example, end to end** – $100 into Royco, split ~$70/$30, run through five loss states from +8% yield down to −40%. With a loss simulator: drag the loss from 0 to 50% and watch Junior burn and Senior start to bleed.
- **The loss record** – who has actually been through it. Goldfinch V1's three defaults (Tugende Kenya, Stratos, Lend East): where the waterfall put each loss, and who paid from outside it – the DAO treasury, the sponsor's backstop, a GFI sale – plus the June 2026 GIP-87 wind-down. Strata's Neutrl market (September 2026). Royco's apyUSD and hBTC observation periods (June and November 2026).
- **Six cross-cutting lenses** – where the first dollar of loss lands, who sets the yield split, how general the chassis is, liquid vs. locked, what happens to Senior once Junior is exhausted, and whether the waterfall has ever been used.
- **An August 2026 postscript on Morpho Midnight** – why the fixed-rate launch isn't a ninth chassis but *is* the benchmark every senior coupon now has to clear against.
- **A November 2026 postscript on Mezzanine going live** – the published docs checked line by line against the deployed contracts of its first vault, the Hastra Optimizer: what matches (tranche tokens, fees, epochs, exit delays), what doesn't (a "ratio-responsive" risk premium that is a constant on-chain, capacity limits that are switched off, an execution reserve that can't be located), and what the docs don't say at all (leverage underneath the tranches). Revised in December: a second vault over OnRe reinsurance yield, leverage up from ~3.4× to ~5.3×, and a Junior that is 24% of the vault but ~4.5% of the collateral book.
- **A December 2026 postscript on fixed-rate exits and IRIS** – a fixed rate is fixed only if you stay. IRIS's own analysis of what early exits cost on Midnight (attributed to IRIS, not reproduced), the mechanism checked against Morpho's code, and how IRIS fixes a borrower's rate with a solver bond instead of a lending market – including what its contract says that its pitch does not.

## The eight chassis

| # | Chassis | Shape | Status |
|---|---|---|---|
| 01 | **Royco Dawn** | Two-tranche wrapper over any yield source; dynamic utilization curve; observation-period loss recognition | **Tested** (Jun, Nov 2026) · Dawn is legacy, succeeded by Royco Day |
| 02 | **Infinifi** | Stablecoin issuer with a three-tier deposit waterfall (iUSD → siUSD → liUSD) | Live · no loss recorded |
| 03 | **Strata** | The purist generalized two-tranche chassis; benchmark-floored Senior, residual to Junior | **Tested** (Sep 2026) · one Junior tranche written to zero |
| 04 | **Covenant** | Yield Coin / Leverage Coin per market; pro-rata senior haircut, no time priority | Live on Monad · ~$20K TVL |
| 05 | **Knox Finance** | Fixed-maturity three-tier (Senior / Spectrum / Junior); sells Senior a fixed coupon | Unconfirmed · nothing dated after May 2026 found |
| 06 | **Goldfinch V1** | Per-loan Senior/Junior over real-world private credit | **Tested – and wound down** |
| 07 | **Lotus Protocol** | LLTV-ordered tranches inside one lending market; RWA yield floor under Senior | On mainnet (Nov 2026) · ~$10 TVL |
| 08 | **Mezzanine** | One Senior/Junior vault per curator-run strategy; Hastra PRIME/AUTO looped on Morpho and Kamino, and OnRe reinsurance yield | Live (Oct 2026) · two vaults · no loss |

Lotus is covered narratively but held out of the matrix – it is deployed, with one market and about $10 in it. Mezzanine joined the matrix in November 2026, once its first vault was live and readable on-chain.

## How the deck is built

```
index.html          ← the entire deck: 15 <section class="slide"> blocks,
     │                inline <style>, one small inline <script>,
     │                no framework, no build step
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

### Phones, charts and the script

- **Every sentence and every number is in the HTML.** The inline script (about 9 KB, no dependencies) only adds: the reading-progress bar and contents menu, bars that draw in on scroll, tooltips, the loss simulator on slide 03, and the protocol picker on slide 04. With JavaScript off the page is complete: charts render at full length, the wide matrix scrolls sideways, the simulator shows its default state.
- **Phone layout.** Below 900px the two-column slides stack. Below 760px the eight-column matrix becomes one protocol card at a time (picker + previous / next), and every data table turns into one card per row. Checked at 360, 375, 390, 414, 768, 1024, 1280 and 1440px with no horizontal overflow.
- **Tranche colours are tokens, and they are checked.** `--senior` (blue `#2A6DA8`), `--mid` (ochre `#D39A2E`) and `--junior` (red `#C44A36`) are used by every tier, dot and chart. The original olive/red pair failed colour-blind separation (protan ΔE 4.5); the current three pass (CVD ΔE ≥ 15 on the paper surface). Ochre has low contrast on paper, so the middle tier always carries a text label.
- **Charts are HTML and CSS,** not a library: `.bars` / `.bar-row` for magnitudes, `.split` for parts of a whole, `.waffle` for a share of 100, `.strip` for placement, `.tiles` for single figures. Each bar segment carries `data-tip="name|value|note"`, which the script turns into a hover and keyboard-focus tooltip and an `aria-label`. One inline SVG (slide 14) is a schematic and says so on the figure.

## Repo layout

| Path | Purpose |
|---|---|
| `index.html` | The deck. All 15 slides, all styling, one inline script, ~190 KB |
| `og.png` | Social preview card (2000×1050) |
| `favicon.ico` · `favicon.svg` · `favicon.png` · `apple-touch-icon.png` | Icon set |
| `wrangler.jsonc` | Cloudflare static-asset Worker config |
| `LICENSE` | Boost Software License 1.0 |

## Local preview

```bash
git clone https://github.com/mishablank/Tranche-Protocols-Research.git
cd Tranche-Protocols-Research
python3 -m http.server 8000     # then open http://localhost:8000
```

Or, to preview exactly as Cloudflare serves it:

```bash
npx wrangler dev
```

## Deploying

The repo is git-connected to Cloudflare, so **any push to `main` redeploys automatically** – no manual step, no CLI. Pushes typically go live within a minute.

If you fork it and want your own deployment: change `name` in [`wrangler.jsonc`](wrangler.jsonc), then either connect the repo in the Cloudflare dashboard (Workers & Pages → Create → Connect to Git, framework preset *None*, build command blank, output dir `/`) or run `npx wrangler deploy`. Keep the config `name` and the Worker name in sync – a mismatch silently creates a second Worker instead of updating the first.

Editing the deck means editing `index.html` directly. Slides are numbered in two places – the `data-slide="NN / 15"` attribute on each `.top-bar` and the footer – so adding a slide means renumbering both, and adding a line to the contents menu (`<details class="toc-float">`, just inside `<body>`). Each slide has an `id`; the menu and the cover tiles link to it.

Two conventions keep the phone layout working. A data table that should become cards needs `class="defaults cards"` and a `data-label` on every cell after the first, repeating its column heading. A new matrix row needs nothing – the phone card is built from the table.

## Sources and method

Every figure is drawn from protocol documentation and code, public defaults write-ups, DefiLlama, third-party risk reports, or direct contract reads, and is dated in place rather than presented as evergreen. Where a number moves – Infinifi's tier APYs, Midnight's TVL – the deck states the capture date next to it. Knox deliberately has no platform-wide APY because its parameters are set per pool at deployment, and the deck says so instead of inventing an average.

The Goldfinch default table was rebuilt in December 2026 from the governance forum itself: tranche sizes from Warbler Labs' October 2023 risk review, loss amounts from the Tugende, Stratos and Lend East update threads, and the outside payments from GIP-52, the Stratos backstop posts and GIP-67. The waterfall split is this deck's arithmetic (loss against tranche size) and is labelled as such.

The Goldfinch wind-down figures – GIP-87's 1,052,820 GFI cast against a 250,000 quorum, ~$56M outstanding across eight borrowers and the ~30% depositor recovery – are from [The Defiant's coverage](https://thedefiant.io/news/defi/goldfinch-finance-winds-down-depositors-report-50m-defaults) as of June 2026; the proposal text and the 7 July redemption update were read on the forum. Remaining TVL (~$1.2M) is DefiLlama's, 18 Dec 2026.

### December 2026 revision

The 18 Dec 2026 revision re-checked all eight protocols in two passes. The first could reach GitHub but not the protocols' own sites, DefiLlama, governance forums or block explorers. The second, the same day, could. Each claim falls into one of four grades, and the deck's footnotes say which:

- **Read at source on 18 Dec** – Goldfinch: the [governance forum](https://gov.goldfinch.finance/) threads on Tugende ([1809](https://gov.goldfinch.finance/t/update-on-the-tugende-kenya-facility/1809), [1835](https://gov.goldfinch.finance/t/1835), [GIP-52](https://gov.goldfinch.finance/t/gip-52-tugende-response-plan/1841)), Stratos ([1865](https://gov.goldfinch.finance/t/update-on-stratos-pool/1865), [1923](https://gov.goldfinch.finance/t/1923), [1928](https://gov.goldfinch.finance/t/1928)), Lend East ([1957](https://gov.goldfinch.finance/t/update-on-lend-east-pool/1957), [GIP-67](https://gov.goldfinch.finance/t/gip-67-new-proposal-for-using-gfi-to-help-with-principal-loss/2010)), the [October 2023 risk review](https://gov.goldfinch.finance/t/warbler-s-first-community-risk-review/1875) and [GIP-87](https://gov.goldfinch.finance/t/2202). Royco: its blog posts of [5 June](https://blog.royco.org/this-week-at-royco-6-stress-tested) and [29 June](https://blog.royco.org/last-week-at-royco-9-the-test-continues). TVL, debt and token breakdowns for Mezzanine, Strata, Royco, Infinifi, Lotus, Covenant, Goldfinch and Midnight: DefiLlama's API (`api.llama.fi/protocol/<slug>`). On-chain, through Blockscout: Mezzanine's `epochDuration()` on both vaults (603,900 s, none pending) and Strata's jrNUSD, srNUSD, jrUSDat and srUSDat (`totalAssets`, `totalSupply`, `convertToAssets`). Docs: Mezzanine's vault pages, Strata's index and contract list, Covenant's live-markets page, IRIS's borrower docs.
- **Read in full, from a repository** – Royco: [`royco-dawn`](https://github.com/roycoprotocol/royco-dawn) and [`royco-day`](https://github.com/roycoprotocol/royco-day) READMEs and the [docs source](https://github.com/roycoprotocol/docs). Yearn's [risk-score reports](https://github.com/yearn/risk-score/tree/master/reports/report) on srRoyUSDC, Royco Day, apxUSD, Strata srUSDe (11 Oct 2026) and Infinifi (chain snapshot 3 Dec 2026). Lotus: the [DefiLlama adapter](https://github.com/DefiLlama/DefiLlama-Adapters/pull/22492) and [Cyfrin's audit report](https://github.com/Cyfrin/cyfrin-audit-reports/blob/main/reports/2026-11-12-cyfrin-lotus-v2.0.pdf). Mezzanine: DefiLlama adapter pull requests [22671](https://github.com/DefiLlama/DefiLlama-Adapters/pull/22671), [3336](https://github.com/DefiLlama/yield-server/pull/3336) and [3364](https://github.com/DefiLlama/yield-server/pull/3364), whose test runs give per-tranche sizes and APYs for 10, 11 and 16 Dec. Midnight: [`morpho-org/midnight`](https://github.com/morpho-org/midnight) and the [vault-v2 adapter](https://github.com/morpho-org/vault-v2). IRIS: [`iris-credit/iris-core`](https://github.com/iris-credit/iris-core) – `Iris.sol`, `Blm.sol`, `config/ethereum.json`, `deployments/1.json`.
- **Search-result summaries only – page not opened.** The Defiant's and Crypto Times' coverage of the Strata / Neutrl write-down (the site refuses automated readers; the write-down itself is now confirmed on-chain). Royco's X posts on the November hBTC observation period. Knox's launch posts. Midnight's chain-launch dates and vault integration.
- **Supplied by a protocol, not reproduced.** IRIS's analysis of 228 early exits on Midnight (Base): 93% paying more than the contract rate, median 4.87% contract against 14.34% annualised, median exit ~29% into the term. No public dataset or method was found. The slide attributes it to IRIS and notes that IRIS competes with Midnight.

Derived figures: Goldfinch's waterfall split is each loan's loss against its Backer tranche ($0, $3.99M, $2.03M), the remainder to the Senior Pool; "at least ~$5.1M from outside" is $1.0M (DAO, Tugende) + ~$2.96M (Warbler, to the Senior Pool on Stratos) + $1.16M (GFI sale, Lend East), and excludes what Warbler paid Stratos's outside Backers, which is not published. Mezzanine leverage (~5.3×) is DefiLlama's 12 Dec series – $5.62M net plus $24.27M borrowed, over net; Junior's ~4.5% is the 16 Dec Junior tranche over that collateral; the 18 Dec figure (3.6×) is $12.83M net plus $33.21M borrowed, both vaults. IRIS's bond (~0.25% of principal for 30 days) is `slope × days` from the deployed USDC slope of 0.008346% per day. Midnight's "~3.4×" is 1 ÷ 0.29 – a full term's interest paid over 29% of the term.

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
- **Mezzanine – December tranche sizes and APYs are second-hand.** Net assets, debt and collateral come from DefiLlama's API and the epoch length was re-read on-chain on 18 Dec (603,900 s on both vaults – an 85,500 s reading in a DefiLlama adapter note did not reproduce). Per-tranche NAV, share prices and APYs for December still come from DefiLlama adapter test runs, and DefiLlama's series only starts counting the OnRe vault on 14 Dec, so vault-level leverage after that date is not separable.
- **Goldfinch – ~$17.9M is a floor, and recoveries are not netted.** The three loans are the ones with published numbers. Eight more pools (~$64M face) were outstanding in June 2024; Almavest and Cauris were in restructuring and forbearance talks by April 2025, and updates since then have gone to Discord rather than the forum. Whether Lend East ever paid the $4.25M it offered, how much the Tugende restructuring recovered, and how much Warbler paid Stratos's outside Backers are not on the forum.
- **Strata and Royco – what is still missing.** Strata's Junior wipe-out is confirmed on-chain, but Strata has published no statement, and the dollar size of the srNUSD haircut is not established: the Senior token still redeems for more than one NUSD, and the loss sits in what an NUSD is worth. Royco's blog stops on 29 June with "no losses booked on either side for now"; how the apyUSD observation period settled for Junior was not found, and the November hBTC loss (about $270) rests on X posts seen only as search summaries. In a second Strata market, Saturn USDat, the Junior share price reads 0.351 on-chain and the Senior 1.050; what caused the Junior loss there was not researched.
- **Knox – could not be confirmed as operating.** No source dated after 27 May 2026, no DefiLlama listing, no maturity outcomes. On 18 Dec neither `knox.finance` nor `app.knox.finance` answered from the review environment; that may be the environment rather than the site, so someone should open `app.knox.finance/explore` in a browser.
- **IRIS – no usage data, and the early-exit study cannot be checked.** IRIS's quote time and launch date are its own statements. Its Midnight analysis has no public dataset.
- **Lotus is deployed but unused**, so its loss-containment claims are documentation, not observed behaviour.

## License

[Boost Software License 1.0](LICENSE) © 2026 Mikhail Blank

The analysis is research, not investment advice. Figures are approximate and dated; verify anything load-bearing against the protocol's own documentation before acting on it.
