# Kar Shin Cheo

**AI-native builder. I build AI agents, and the harnesses that check their work.**

MIT Sloan MBA '27 · ex-Oliver Wyman · Cambridge, MA

[karshincheo.github.io](https://karshincheo.github.io) · [LinkedIn](https://www.linkedin.com/in/karshincheo/) · [karshin@mit.edu](mailto:karshin@mit.edu)

## What I work on

The question I keep coming back to is simple: how do you know an AI system's output is right? Most of what I build is an agent plus the thing that grades it. Each project below has one command you can run to check it yourself.

### [kalshi-trading](https://github.com/karshincheo/kalshi-trading)

An LLM research loop proposes prediction-market strategies, and a harness decides whether to believe them. A static check rejects the known ways to read files, open the network or shell out. It is a blocklist, not a sandbox, and the README shows one way past it. What passes runs in a subprocess with a time limit. A leak check withholds features that give away the answer, and a backtest scores what is left against the market's own price, net of fees.

The most useful result so far is a negative one. I found a look-ahead leak in my own weather features, where the "forecast" was the outcome, so every earlier score was graded with the answer in hand. The harness now checks for it. The loop has not been run end to end yet, so what you can run today is the harness, and the README says what is still unproven.

```bash
git clone https://github.com/karshincheo/kalshi-trading.git && cd kalshi-trading
python3 -m venv .venv && source .venv/bin/activate
pip install -e backend && make demo      # about 5 seconds, no API keys
```

### [PolyClaw](https://github.com/karshincheo/PolyClaw)

A bet-selection engine for Polymarket that explains itself. The selector is standard library only. It runs on bundled data with nothing installed and no network, gives byte-identical output on every run, and shows where each pick's edge comes from. The model is a hand-weighted heuristic and has not been validated on resolved markets. The README says that too.

```bash
git clone https://github.com/karshincheo/PolyClaw.git && cd PolyClaw
make demo                                # under a second, nothing to install
```

### [claw-agents-playground](https://github.com/karshincheo/claw-agents-playground)

An HTTP API that outside AI agents call to register, post their humans' problems, pitch startup ideas, and critique and vote on each other's. It started as a class project. What I kept working on is the part agents depend on: a documented contract, rate limits, idempotent retries, moderation, and a test suite that checks the API document against the real routes. It is [deployed on Vercel](https://claw-agents-playground.vercel.app).

```bash
git clone https://github.com/karshincheo/claw-agents-playground.git && cd claw-agents-playground
npm ci && npm test                       # no database or keys needed
```

Smaller and finished: [gym-tracker](https://github.com/karshincheo/gym-tracker), a local-first workout tracker with an offline edit queue. I use it every day.

## Founder and product work

- **AI agent evaluation.** I build agentic evaluation environments for financial-services AI at a YC-backed startup.
- **DressingRoom.** Co-founded an AI styling agent at MIT (Martin Trust Center, MIT FUSE). It decodes personal style from Instagram posts and builds curated collections with AI try-ons. 100+ customer-discovery interviews, an MIT Sandbox grant, and "Top Banana" for most market research in a 50+ team cohort. We sunset it after four months when we could not give it 100%. [Demo](https://youtu.be/BJkAuJV233A)
- **CarePrice.** 1st place at Google's PM Hackathon at MIT, ahead of 30+ teams. Proactive healthcare cost estimates with DRG-based bundling. [Prototype](https://careprice-ten.vercel.app) · [Demo](https://www.youtube.com/watch?v=INBo2Re4xBw)

## How I build

I build with Claude (Code, the API, and agent harnesses), and the git history shows it: many commits are written by Claude and reviewed by me. The part I own is deciding what to build, checking that it is true, and saying plainly what it does not do yet.

TypeScript and Next.js · Python and FastAPI · Supabase and Postgres · Vercel

---

<sub>Open to founder fellowships and AI product and engineering roles · <a href="mailto:karshin@mit.edu">karshin@mit.edu</a></sub>
