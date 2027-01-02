# RektRush

**Thomas Phillips · Developer from British Columbia · Co-founder and technical lead at CrabStar**

[Try a webhook failure locally](https://github.com/darealrektrush/delivery-audit#try-a-delivery-failure)

[See how Oracle works](https://github.com/darealrektrush/oracle-product-case-study)

[Read my Solana Kit bug report](https://github.com/anza-xyz/kit/issues/2260)

![Commercial fishing deck off the BC coast](assets/fishing-deck.jpg)

I came into software through carpentry, contracting, and commercial fishing. I still think like a tradesman when I’m building software. I want to know how the pieces fit, what happens when one fails, and how I’m going to fix it when somebody’s relying on it.

Most of my work now is on Solana. I’m building systems for community identity, campaigns, and on-chain research, and I maintain an open-source Python tool for tracking down webhook delivery problems.

## What I’m building

### Oracle · Identity, participation, and community operations

I started Oracle after building different Telegram bots and seeing how quickly the work got scattered. A member could have a profile in one place, activity somewhere else, and a support issue that needed someone to piece it all together. I founded and built Oracle to bring that work into one system.

Telegram is where members use it. Behind that are services for profiles and verified account connections, reputation and participation, AI-assisted answers, analytics, and support. A problem I’ve spent a lot of time on is letting someone link a verified account and keep their history without letting two people claim the same identity. [Oracle case study](https://github.com/darealrektrush/oracle-product-case-study)

### Project Q · Campaigns and economics

I created Project Q to handle the economic side of participation. Q defines who qualifies, scores accepted activity, calculates allocations, and tracks rewards through settlement. It can use identity and wallet facts verified by Oracle while keeping the campaign rules and reward decisions in Q.

If a reward has been allocated but there’s no confirmed settlement receipt, I want the system to show exactly that. It matters when a payout is interrupted, when evidence arrives late, and when an operator has to pick up where a prior run stopped. [Project Q case study](case-studies/project-q.md)

### SHADOW · Solana research and trading intelligence

I founded SHADOW, and Drew and I build it together. The work spans wallet and token analysis, transaction accounting, trader behavior, and offline evaluation of strategies. I want to be able to trace a result back to the transactions behind it and rerun the analysis when the evidence changes.

A wallet can look profitable on paper while the trades would have been impossible to copy at the same price or size. Liquidity, timing, fees, and missing records all change the answer. Those are the kinds of questions the research is built around. [SHADOW case study](case-studies/shadow.md)

### CrabStar Universe · Web and mobile

Drew and I co-founded Universe to give members one place to use Oracle profiles and Project Q campaigns across web and mobile. I work with Next.js and Expo on the client side. The harder part is making both clients agree about what’s verified, what’s pending, and where a member can pick up again. [Universe case study](case-studies/universe.md)

[Andrew (Drew)](https://github.com/Andrew-07) and I co-founded [CrabStar](https://github.com/CrabStar-Ecosystem). The wider ecosystem also includes Bagwork and [FAWKQ](https://fawkq.com/), where we’ve explored how community contributions can connect to rewards and our longer-term goal of supporting ocean conservation.

## How the systems fit

```mermaid
flowchart TD
    T["Telegram"] --> O["Oracle"]
    U["Universe (web and mobile)"] --> O
    U --> Q["Project Q"]
    O -->|"Verified identity and wallet facts"| Q
    Q -->|"Accepted campaign progression"| O
```

The diagram shows which services own which decisions. The case studies and [engineering index](ENGINEERING.md) give the implementation and verification status for each part.

## Code you can run

| Try it | What you’ll see |
| --- | --- |
| [Delivery Audit](https://github.com/darealrektrush/delivery-audit#try-a-delivery-failure) | Compare a sender’s webhook records with receiver logs. The offline demo shows missing deliveries, unexpected deliveries, and conflicting payloads. |
| [Event reconciliation lab](examples/event-reconciliation/README.md) | A confirmation can arrive first or an event can arrive twice. Run the same five synthetic inputs in all 120 delivery orders. |
| [Identity reconciliation lab](examples/identity-reconciliation/README.md) | Follow an account claim from pending to verified, check that existing XP survives, and see how the code handles conflicting ownership. |

I wrote up the first event scenario in [When a confirmation arrives first](notes/when-a-confirmation-arrives-first.md). The examples run locally with Python and synthetic data.

[![Portfolio checks](https://github.com/darealrektrush/darealrektrush/actions/workflows/portfolio-checks.yml/badge.svg)](https://github.com/darealrektrush/darealrektrush/actions/workflows/portfolio-checks.yml)

## Upstream and the tools I work with

- [Solana Kit #2260](https://github.com/anza-xyz/kit/issues/2260) — I reported a mismatch between Solana transaction metadata and Kit’s TypeScript types. I prepared a candidate fix and tests for missing, null and empty token balances.
- [Solana Kit #2267](https://github.com/anza-xyz/kit/issues/2267#issuecomment-8206856792) — I asked whether Kit could surface the original transaction signature after an ambiguous RPC error so an app can check before asking the wallet to sign again.
- [Solana Kit #2274](https://github.com/anza-xyz/kit/pull/2274#issuecomment-7834100603) — I reproduced a case where an older RPC endpoint could trip up the README example. [Sam reproduced it and updated the example](https://github.com/anza-xyz/kit/pull/2274#issuecomment-7844633390) before the PR merged.
- [trio-websocket #207](https://github.com/python-trio/trio-websocket/pull/207) — I submitted a patch to make an exception-context test deterministic.
- [trio-websocket #210](https://github.com/python-trio/trio-websocket/pull/210) — My open PR adds async iteration to `WebSocketConnection`, with 67 passing local tests.
- [sqlite-utils #967](https://github.com/simonw/sqlite-utils/pull/967) and [Datasette #3134](https://github.com/simonw/datasette/pull/3134) — I submitted documentation changes for building the CLI with bundled plugins and writing an indexed point-intersection query in SpatiaLite.

Most days I’m in **Python or TypeScript**, working with FastAPI, Node, PostgreSQL, and Supabase. On the app side I use Next.js, React Native, and Expo. On Solana I spend time with RPC behavior, wallet connections, token data, and figuring out what the chain actually confirms. I also run [Legacy & Grain](https://legacyandgrain.ca/) and build software around the workflows I run into in the contracting business.

If you’re working through webhook retries, Solana confirmation, or a related problem, I’d like to compare notes. [@daRektRush on X](https://x.com/daRektRush)
