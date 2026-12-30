# RektRush

I’m Thomas Phillips, a developer and journeyman carpenter from British Columbia. I co-founded CrabStar and lead its engineering on Solana. I like working on the parts that get messy in practice: who owns an account, what happens when an event arrives twice, and how you tell whether a transaction actually went through.

[Try a webhook failure locally](https://github.com/darealrektrush/delivery-audit#try-a-delivery-failure) · [See how Oracle works](https://github.com/darealrektrush/oracle-product-case-study) · [Read my Solana Kit bug report](https://github.com/anza-xyz/kit/issues/2267)

---

## What I’m building on Solana

| Project | What it does |
| --- | --- |
| [Oracle](https://github.com/darealrektrush/oracle-product-case-study) | I founded and built Oracle. It runs CrabStar’s Telegram experience and backs it with services for persistent profiles, verified connections, participation, support, and AI-assisted intelligence. |
| [Project Q](case-studies/project-q.md) | I created Q to own the campaign rules: eligibility, scoring, reward allocation, and settlement receipts. It uses identity and wallet facts from Oracle. |
| [SHADOW](case-studies/shadow.md) | Drew and I build SHADOW together. It studies wallets, tokens, and trading behavior on Solana. The research tracks where the data came from, what’s missing, and what can be replayed offline. |
| [CrabStar Universe](case-studies/universe.md) | Drew and I co-founded Universe. The Next.js and Expo clients are where Oracle profiles and Project Q campaign outcomes come together. |

CrabStar is co-founded with [Andrew (Drew)](https://github.com/Andrew-07). The [engineering index](ENGINEERING.md) goes deeper into the architecture, what you can run, and what’s still in development.

### How the pieces fit

```mermaid
flowchart LR
    T["Telegram"] --> O["Oracle"]
    U["Universe (web and mobile)"] --> O
    U --> Q["Project Q"]
    O -->|"Verified identity and wallet facts"| Q
    Q -->|"Accepted campaign progression"| O
```

This is the service design. The case studies cover what’s built and which integration paths are still in development.

One rule I care about in Project Q: **allocating a reward and confirming it on-chain are separate states.** A retry should be able to pick up where it left off. The receipt needs to show whether the reward is still pending or whether there’s a confirmed transaction.

## Open source and runnable work

- [Delivery Audit](https://github.com/darealrektrush/delivery-audit) compares webhook delivery records with receiver logs. I built it to see which deliveries arrived, which went missing, and which retries were duplicates.
- [Event reconciliation lab](examples/event-reconciliation/README.md) shows what happens when a confirmation arrives first. The same five events produce the same result in all 120 delivery orders.
- [Identity reconciliation lab](examples/identity-reconciliation/README.md) shows how a member keeps their XP when they link a verified account and what happens when two people claim the same account.

I also write upstream bug reports and submit patches. In [Solana Kit #2267](https://github.com/anza-xyz/kit/issues/2267), I used a mock RPC to reproduce two failures that look the same to the wallet app. Other developers reproduced it and added a case where the RPC can accept the transaction even though the client gets a 503. In [trio-websocket #207](https://github.com/python-trio/trio-websocket/pull/207), I submitted a patch to make an exception-context test deterministic.

[![Portfolio checks](https://github.com/darealrektrush/darealrektrush/actions/workflows/portfolio-checks.yml/badge.svg)](https://github.com/darealrektrush/darealrektrush/actions/workflows/portfolio-checks.yml)

If you’ve dealt with webhook retries or ambiguous Solana transaction status, I’d like to compare notes. I’m [@daRektRush on X](https://x.com/daRektRush).
