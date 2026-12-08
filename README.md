# Messaging A/B

**Test two versions of your marketing message on 50 AI versions of your buyer, before you spend anything on ads.**

You paste Message A and Message B and describe who buys your product. Fifty AI buyers, each with their own background and opinions, react to both messages in a simulated social feed. You get back which message won, why it won, and what those buyers actually said about it.

> **Status: offline.** This ran as a free public tool in April 2026 and is switched off now. All the code is here if you want to run it yourself.

<img src="docs/slides/01-intro.png" width="600" alt="I built a tool that A/B tests your messaging against 50 AI versions of your ICP">

## How it works

1. Paste Message A and Message B: a headline, plus the supporting copy if you want it.
2. Describe your buyer in detail, for example "VP of Sales at a mid-market SaaS company, frustrated with manual call reviews."
3. Hit Run. The tool builds 50 buyer personas from your description and lets them react to each message in a live simulation. A run takes about 25 minutes, and you get an email when it's done.

<img src="docs/slides/03-how-it-works.png" width="600" alt="The input form: Message A, Message B, and who buys this product">

## What you get back

- The winning message, and the reasons it won
- Estimated open and click rates if each message went out as a cold email (estimated from the simulation, not from real sends)
- Signs of how likely people are to share and engage
- Word-for-word quotes from the simulated buyers

<img src="docs/slides/04-what-you-get.png" width="600" alt="Simulation progress screen with quotes from simulated buyers">

<img src="docs/slides/05-results.png" width="600" alt="Results: Message A, Problem First, beat Message B, Vision First">

## Built on MiroFish

The simulation engine is [MiroFish](https://github.com/666ghj/MiroFish), an open-source swarm intelligence engine that hit #1 on GitHub Trending in March 2026. It creates thousands of AI agents with their own memories, puts them in a simulated social world, and watches what happens. Messaging A/B wraps it in a simple form and results page made for marketers. MiroFish is licensed under AGPL-3.0.

## Run it yourself

It's a passion project, so expect rough edges. What's inside:

- `packages/web`: the form, status page and results dashboard (Next.js, Tailwind, Recharts)
- `packages/worker`: the background job that runs each simulation and sends the email
- `packages/shared`: types shared by both
- MiroFish, run separately as its own server

`PROJECT_SPEC.md` has the full design: the form, how the AI buyers are built, and how the pieces fit together.
