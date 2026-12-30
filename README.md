# RektRush

I’m Thomas Phillips, a developer and Journeymen carpenter from British Columbia. I co-founded CrabStar and lead its engineering on Solana. I like working on the parts that get messy in practice: who owns an account, what happens when an event arrives twice, and how you tell whether a transaction actually went through.

[Try a webhook failure locally](https://github.com/darealrektrush/delivery-audit#try-a-delivery-failure) · [See how Oracle works](https://github.com/darealrektrush/oracle-product-case-study) · [Read my Solana Kit bug report](https://github.com/anza-xyz/kit/issues/2267)

## What I’m building

| Project | What it does |
| --- | --- |
| [Oracle](https://github.com/darealrektrush/oracle-product-case-study) | I founded and built Oracle to give CrabStar one place for community identity, participation, support, and intelligence. |
| [Project Q](case-studies/project-q.md) | I created Q to run campaigns, score verified participation, and track rewards through settlement. |
| [SHADOW](case-studies/shadow.md) | I founded SHADOW to study wallets, tokens, and trading behavior on Solana. Drew and I develop it together. |
| [CrabStar Universe](case-studies/universe.md) | Drew and I co-founded Universe to bring Oracle profiles and Project Q campaigns together across web and mobile. |

CrabStar is co-founded with [Andrew (Drew)](https://github.com/Andrew-07). The [engineering index](ENGINEERING.md) goes deeper into the architecture, what you can run, and what’s still in development.

## Code you can run

- [Delivery Audit](https://github.com/darealrektrush/delivery-audit) compares webhook delivery records with receiver logs. I built it to see which deliveries arrived, which went missing, and which retries were duplicates.
- [Event reconciliation lab](examples/event-reconciliation/README.md) shows what happens when a confirmation arrives first. The same five events produce the same result in all 120 delivery orders.
- [Identity reconciliation lab](examples/identity-reconciliation/README.md) shows how a member keeps their XP when they link a verified account and what happens when two people claim the same account.

If you’ve dealt with webhook retries or ambiguous Solana transaction status, I’d like to compare notes. I’m [@daRektRush on X](https://x.com/daRektRush).
