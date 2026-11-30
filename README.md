Hi, I'm Remington Churchward

I'm a business finance major at the University of Hawai'i at Mānoa's Shidler College of Business, expecting to graduate in Spring 2027. I hold a 3.69 GPA, have made the Dean's List (Spring 2024 and Spring 2025), and received the UH Mānoa Academic Merit Scholarship.

Since September 2024, I've worked as a server at a restaurant in Waikiki. It's a fast-paced environment, and it has taught me things a classroom can't: managing my time under pressure, staying organized when everything happens at once, communicating with all kinds of people, and upselling by understanding what a guest actually wants. I've also carried over leadership skills from earlier roles in sports and work.

My coursework spans statistical analysis, business information systems, accrual and managerial accounting, behavioral management, and written business communication. I'm comfortable in Microsoft Office 365 and Google Workspace, especially Excel and Sheets, and I use those tools to build the analyses in this repository.

This repository is my portfolio for International Business Finance. It holds my capabilities, briefs, analyses, and recommendations, along with a log of how I use AI tools in my work. After graduation, I hope to use the coursework from this class and the others like it to have a succesful career in Finance.
AI disclosure: I wrote the original bio, and Claude (Anthropic) reworded it using facts from my resume; I reviewed and edited the final text. 
## Project: FX transaction hedge for an almond packer

A U.S. almond grower-packer is owed EUR 2,400,000 by a German confectionery maker in 91 days. I compared four ways to handle the euro exposure: no hedge, a forward contract, a money-market hedge and a EUR put option. I specified the model, had it built with AI, audited it, loaded live market data and then validated it independently.

| Stage | Artifact |
|---|---|
| 1. Executive brief | [Hedge brief](docs/briefs/2026-10-30-almond-packer-hedge-brief.md) |
| 2. Model specification | [Spec](capabilities/fx-hedging/spec.md) · [Capability README](capabilities/fx-hedging/README.md) |
| 3. AI-assisted build + audit | [Workbook](capabilities/fx-hedging/model.xlsx) · [Build audit](analysis/2026-11-12-almond-packer-build-audit-analysis.md) |
| 4. Market data + population | [Market-data memo](data/2026-11-20-almond-packer-market-data-memo.md) |
| 5. Validation + decision memo | Validation analysis and hedge decision memo (in progress) |

Instructor feedback is in [docs/reviews](docs/reviews/), and every AI-assisted step is recorded in the [prompt log](prompt-log.md).
