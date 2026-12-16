---
layout: post
title: "NightCity Trading Bot: A Cyberpunk Alley of AI Agents Running on My Homelab"
date: 2026-12-15
tags: [homelab, proxmox, python, trading-bot, ai-agents, threejs, polymarket, crypto, paper-trading, lessons-learned]
image: /assets/img/posts/nightcity-trading-bot/01-hero-alley.jpg
description: "I don't know how to trade, so naturally I built a multi-agent crypto, Polymarket and options paper-trading desk on a Proxmox LXC, then put it inside a neon Golden Gai alley I can fly around in 3D. Here's how it works, what it costs, and why every single strategy is losing (paper) money right now."
---

![The crypto alley at night, every bar lit up]({{ "/assets/img/posts/nightcity-trading-bot/01-hero-alley.jpg" | relative_url }})

Full disclosure before anything else: I don't know how to trade. I'm more tinkerer than engineer, and a week ago I couldn't have told you what VWAP stood for. What I *do* know is homelabs, Linux boxes, and how to break things. A coworker had an AI trading bot that was doing well, I got jealous, and this is what happened.

Everything in this post is **paper trading** (fake money). No real dollars have touched any of this, and the rule is they won't until the paper report card is profitable after fees for several weeks straight. Spoiler: it isn't.

## TL;DR

- A Python bot where **every step is an "agent"**: scouts, a confidence gate, strategy, sizing, entry, exit, and a risk guardian with veto power.
- A **math layer** underneath (moving averages, ATR, volume, Kelly sizing) and **hard-coded risk limits** that no AI can talk its way past.
- It runs 24/7 in an **unprivileged Debian LXC on Proxmox**, managed by systemd, and auto-pulls new code from a private Git repo every 2 minutes.
- A **Three.js viewer** turns the whole thing into a rainy cyberpunk alley (Shinjuku Golden Gai crossed with Night City). Each agent runs its own tiny bar, and you can watch trades walk from bar to bar.
- It grew from crypto into **Polymarket**, **weather bets**, **sports bets**, and a separate **"Strat House"** of rule-based strategies (9 EMA/VWAP options, a 5-floor crypto strategy tower, insider/ARK copycat desks, and an opening-range-breakout house).
- Results so far: the AI's calls are about a **coin flip**, fees eat everything, and I've learned more from the losses than I would have from a lucky win.

---

## The idea: AI at every step, but with guardrails

I went down an Instagram rabbit hole of "12 Grok bots turned $1 into $40,937" posts. The numbers were obviously fake (one mockup labeled $10k to $122,911 as "+122.91%", which, no), but the **architectures** in those posts were actually good:

1. **Regime detector**: is the market trending up, trending down, chopping, or squeezing?
2. **Confidence gate**: only trade if confidence is 80% or higher.
3. **Strategy router**: momentum, reversal, mean reversion, or breakout.
4. **Position sizer**: risk 0.25 to 1% per trade, size = equity x risk / stop distance.
5. **Risk engine**: 20% max drawdown, 5% daily loss cap, 3-loss-streak kill switch.

I wanted the AI version of that. Every step is its own agent with its own "personality card" (a YAML block with its model, instructions, coins and data sources). They run through **OpenRouter**, so each agent can use whatever model fits its job, and most of them run on **free models**.

But I also didn't want a chatbot YOLO-ing my money, so it ended up **hybrid**:

- **The math layer** (plain Python): SMA, ATR, volume ratios, trend, Kelly sizing. The agents get real numbers, not vibes.
- **The AI layer**: agents read the numbers, write notes, vote, and can **veto**. In a few places (Strategy, for example) the math picks the plan and the AI only explains it or blocks it.
- **The hard layer**: the Risk Guardian is pure code, no AI at all. Daily loss cap, max drawdown, loss streak, max exposure, stale-data check, and an emergency off switch. If it says no, nothing trades.

## The world: Golden Gai meets Night City

I'll be honest, the viewer was the motivation. I wanted to *watch* the agents work, like one of those AI "trading floor" videos, but in my own style.

The setting is a narrow alley of tiny bars inspired by **Shinjuku Golden Gai** in Tokyo, with a cyberpunk Night City vibe: neon, rain, holo signs, red paper lanterns. All original art, built procedurally in code.

It took a few rounds to get right. Version 1 was chunky pixel art. Way too pixel-y:

![Concept v1, chunky pixel art (rejected)]({{ "/assets/img/posts/nightcity-trading-bot/02-concept-v1-pixel.jpg" | relative_url }})

Version 2 went soft: smooth gradients, glow, bloom. Closer, but it was a static picture and I wanted a world I could actually move around in:

![Concept v2, soft glow version]({{ "/assets/img/posts/nightcity-trading-bot/03-concept-v2-soft.jpg" | relative_url }})

Plain boxes looked terrible, so I made a little procedural building kit and picked my favorites: the steel stair bar, the wooden overhang, the corrugated tin shack, and the neon retrofit. One rule: **stairs have to lead somewhere** (side stairs, balcony landing, lit second-floor door).

![The procedural building kit]({{ "/assets/img/posts/nightcity-trading-bot/04-building-kit.jpg" | relative_url }})

Then the first real 3D prototype in Three.js, with a god's-eye camera you can rotate, pan and zoom:

![First interactive 3D prototype]({{ "/assets/img/posts/nightcity-trading-bot/05-first-3d-prototype.jpg" | relative_url }})

How it works now:

- **Every agent owns a bar.** Bars stay dark until an agent "moves in." If an agent errors out, its bar goes dark again and its label blinks red, so I can spot a broken agent from across the room.
- **Faceless "empty vessel" characters** carry each trade idea from bar to bar down the chain until it hits the **Risk Gate** at the end of the alley.
- The **red lanterns double as a loading bar**: one lights for each agent that's live, and they pulse as a trade travels past.
- Light rain, reflective wet pavement, and a performance budget (only the 20 nearest lights are active, half-res bloom, 15 fps when the tab isn't focused) because I play Overwatch on the same PC and the viewer is not allowed to eat my frames.
- **Every menu docks on the right edge.** I hate floating panels. Nothing floats over the scene.

![The crypto alley, all 11 agents moved in (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/06-crypto-alley-lit.jpg" | relative_url }})

![Agents menu: every agent, grouped by alley]({{ "/assets/img/posts/nightcity-trading-bot/07-agents-menu.jpg" | relative_url }})

There's also a **Chart Bar** at the head of the crypto row (live candles straight from Coinbase in the browser, 1m to 7d) and a **Positions** menu that shows every open paper position across every desk:

![Chart Bar with 4 coins]({{ "/assets/img/posts/nightcity-trading-bot/08-chart-bar.jpg" | relative_url }})

![Positions menu across all desks (paper)]({{ "/assets/img/posts/nightcity-trading-bot/09-positions-menu.jpg" | relative_url }})

## The homelab side

This is a homelab blog, so here's the boring-but-important part.

**Host:** my Proxmox VE box at home (it already runs the rest of my lab). About 99% uptime, so no VPS needed.

**Container:** a fresh **unprivileged Debian 12 LXC**, 2 cores, 2 GB RAM, 16 GB disk, static IP on my LAN. Python 3.11, git, and a dedicated non-root `bot` user. That's it.

**Gotcha #1, DNS:** my Proxmox host uses a VPN mesh's DNS resolver, and new containers inherit the host's DNS settings. Inside the container that resolver doesn't work, so *nothing* resolved. Fix: set the container's DNS explicitly to a public resolver in the CT options. Five minutes to fix, thirty to figure out.

**Code delivery:**

- The repo is **private on GitHub**. The server pulls with a **read-only deploy key**, so even if the box gets popped, it can't push anything.
- A **systemd timer** runs an update script every 2 minutes: `git pull --ff-only` on `main`, and it only restarts the bot if something under `bot/` actually changed. Viewer changes just need a browser refresh.
- Each part runs as its **own systemd service** (main bot, Strat House, crypto tower, copycat, ORB), and the update script installs new services by itself when they show up in the repo.

```
deploy/
  nightcity-bot.service        # main agent alley + read-only web server
  nightcity-update.timer       # every 2 min
  autoupdate.sh                # git pull --ff-only, restart only if bot/ changed
```

**Gotcha #2, history rewrites:** I rewrote the repo history once. A `--ff-only` pull on the server can't handle that, so the server needed a one-time `git fetch && git reset --hard origin/main`. Lesson: don't force-push `main` on something that auto-deploys.

**Web server:** a tiny **read-only** Python server serves the viewer and a few JSON status files on a LAN port. No write endpoints, no trade endpoints, nothing to POST to. It's not exposed to the internet.

## Security choices (because of course)

I had an older Polymarket bot in another container that I wasn't happy with. When I looked at it again, its trade endpoints had **no authentication at all**. Anyone on my LAN could have placed trades. That container is off now, and it shaped how I built this one:

- **Secrets live in `.env` only**, which is gitignored. The repo ships a `.env.example` with empty values. Test commands check keys without ever printing them.
- **Paper keys only.** The broker account is a paper account. The real-money code paths are locked behind **two separate switches** (an environment flag *and* a config flag), and for Polymarket the order function still refuses even then, because it hasn't been reviewed.
- **Read-only deploy key** and a **non-root service user** in an **unprivileged container**.
- **Emergency off switch:** `python -m nightcity stop` drops a `STOP` file and nothing trades until it's cleared. `stop --flatten` also cancels every bot order and closes every bot position.
- **Real-money or risk-limit changes go through a pull request**. Everything else goes straight to `main`.
- Outbound requests to public APIs (like SEC EDGAR) use a **generic User-Agent**, no personal details.

## The agent pipeline (crypto alley)

The bot runs a cycle every 2 minutes (AI calls are capped at 900 a day so a bug can't run up a bill). Coins: **BTC, ETH, SOL, XRP**. Market data comes from Coinbase's public API, with Kraken as a backup.

| # | Bar | What it does |
|---|-----|--------------|
| 1 | **Market Scout** | Candles + indicators, calls the regime (trend up, trend down, chop, squeeze) |
| 2 | **Wallet Tracker** | Watches what the top wallets on a public perp leaderboard are holding. One signal, not copy trading |
| 3 | **News Scout** | 9 crypto RSS feeds + the Fear & Greed index, scores each headline |
| 4 | **Flow Scout** | Order book imbalance, live trade flow, funding rates, open interest, liquidations. Pure math |
| 5 | **Confidence Sage** | Votes from the scouts' raw numbers. Needs **80%+** and **2 scouts agreeing**. Scouts that keep being wrong get their vote weight cut |
| 6 | **Strategy** | Math picks the playbook and entry/stop/target, a free model writes the "why" and can veto |
| 7 | **Size Calc** | Position size from its own **virtual paper budget**, never the broker's balance |
| 8 | **Risk Guardian** | The bouncer. No AI. Can veto any trade or trip the kill switch |
| 9 | **Entry** + **Exit Manager** | Paper orders through the broker's paper API, then manages the exit |
| 10 | **Polymarket Desk** | Paper bets on crypto Up/Down markets when its odds beat the market by 5+ points after fees |

**Risk Guardian limits** (these are the ones I care about most):

- **Trips the whole desk:** 5% daily loss, 20% drawdown, 3 losses in a row, or unreadable state.
- **Vetoes a single trade:** more than 1% risk (fees included), more than 50% total exposure, missing or silly stop, duplicate coin, data older than 15 minutes, or the off switch is on.

A couple of real-world wrinkles: I'm in the US, so I can't trade on the perp exchange I originally wanted (geo-blocked, and I'm not going to VPN around it). My broker also can't short crypto, so bearish calls have nowhere to go. That's part of why Polymarket got its own desk.

## More alleys: Polymarket, weather and sports

The world map is a crossroads with four arms, each with two back-to-back rows of bars. I only build what I've actually asked for, so some lots are still empty.

**Weather alley:** paper bets on Polymarket's daily high/low temperature markets for a bunch of US cities. No AI here at all: free forecasts and observations from Open-Meteo and the National Weather Service, an edge calculator (needs a 7-point edge), quarter-Kelly sizing ($1 to $3 a bet) and its own risk bouncer.

![Weather alley (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/10-weather-alley.jpg" | relative_url }})

**Sports alley:** compares Polymarket game-winner prices against the sportsbook line (with the bookie's cut stripped out to get fair odds). Needs a 4-point edge, skips edges that look too good to be true (usually a mismatched game), and freezes for 90 minutes after fresh injury news.

![Sports alley (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/11-sports-alley.jpg" | relative_url }})

**What-If row:** my favorite idea in the whole project. Every trade that gets **blocked** (by the Sage, Strategy, Size, Guardian, or a desk's edge check) gets logged and graded later as if it had gone through. After 20 graded ideas per gate it tells me "this gate is too strict" or "this gate saved us money." It's a shadow ledger: pure logging, no orders, changes nothing. It's how I keep myself honest about my own rules.

![What-If row at the end of the alley]({{ "/assets/img/posts/nightcity-trading-bot/12-whatif-row.jpg" | relative_url }})

## Strat House: the rule-based side

After a few days I wanted to compare the AI desk against plain old rules, so I built a second page called **Strat House**. Same soft neon vibe, but a free layout of buildings instead of an alley. Click a building to go inside, where every ticker gets its own desk, trader and live chart.

![Strat House, stocks and crypto towers]({{ "/assets/img/posts/nightcity-trading-bot/13-strat-house.jpg" | relative_url }})

![The full Strat House block: ORB house, stocks, crypto, the strategy tower and the copycat towers]({{ "/assets/img/posts/nightcity-trading-bot/14-strat-house-campus.jpg" | relative_url }})

Each strategy gets its own **$1,000 paper book** so they can be compared fairly.

**1. 9 EMA / VWAP houses** (from a day-trader video): 3-minute candles, VWAP on the session, 9-period EMA. EMA crosses above VWAP = buy calls, below = buy puts. Trim at +25/50/75/100%, stop at -30%, flat before the close.
- *Stocks house:* SPY, QQQ, IWM, DIA, XLF, GLD options through the broker's paper API.
- *Crypto house:* same signals on BTC/ETH/SOL/XRP, long only, simulated fills.

**2. Crypto Strategy Tower:** five floors, five classic strategies, simulated fills at Coinbase prices plus 0.25% fees and slippage:
1F trend following (above the 50-day average), 2F momentum (top 2 coins by 28-day gain, Mondays), 3F dollar-cost averaging ($20/week), 4F grid trading (2% steps), 5F funding carry (simulated only, I can't actually trade it).

![Inside the tower, one floor per strategy (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/15-tower-inside.jpg" | relative_url }})

![A trader desk on the trend floor (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/16-tower-floor.jpg" | relative_url }})

**3. Copycat house:** copies trades that have to be **disclosed fast**.
- *Insider desk:* SEC Form 4 open-market **buys** by officers and directors, $250k+ from one insider or 2+ insiders within 14 days. Exit after 60 days, at -20%, or when that insider sells.
- *ARK desk:* ARK Invest's daily trade disclosures, copies the 2 biggest buys a day, sells when ARK sells.
- Congress trades and 13F filings were skipped. A 45-day disclosure lag is way too slow to copy.

![Copycat house, twin towers with a waving lucky cat]({{ "/assets/img/posts/nightcity-trading-bot/17-copycat-outside.jpg" | relative_url }})

![Inside: one trader per copied stock (demo data, names are placeholders)]({{ "/assets/img/posts/nightcity-trading-bot/18-copycat-inside.jpg" | relative_url }})

**4. ORB house:** the 5-minute **Opening Range Breakout on "Stocks in Play"** from a 2024 academic paper. Every morning it finds the top 20 stocks with unusual first-5-minute volume. Green opening candle = buy the breakout above the 5-minute high, red = short below the low, stop at 10% of ATR, flat at the close. Fully simulated (no orders anywhere), and the backtest goes back to 2016.

![ORB house, 20 traders, one per stock in play (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/19-orb-inside.jpg" | relative_url }})

![One ORB desk: opening range, breakout, stop (sample data)]({{ "/assets/img/posts/nightcity-trading-bot/20-orb-desk.jpg" | relative_url }})

**5. Hedge Desk:** watches all the desks and places small paper hedges when they lean too hard one way (SPY puts when stocks are long calls, Polymarket "Down" bets when crypto is heavy in coins).

## Results so far (all paper, all humbling)

Here's where it gets honest. These are from backtests and the first days of paper trading, and I pull a health sweep of the logs every so often to check.

- **The Confidence Sage's 24-hour hit rate is about 51%.** That's a coin flip with extra steps.
- **Strategy plans average about -0.10R** (losing a tenth of the risk per trade on average).
- **9 EMA / VWAP, 30-day backtest:**
  - Stocks options: 245 trades, 37% winners, **-$557** on the $1,000 paper book. Only IWM made money.
  - Crypto: 476 trades, 13% winners, **-$800**. Death by whipsaw: the EMA crosses VWAP back and forth all day and every flip pays 0.25% in fees.
- **The Hedge Desk burned $89 of its $200 paper book on day one.** It was buying a fresh one-hour Polymarket hedge every hour, paying fees and spread each time. Switched to one daily bet sized by payout instead, roughly $5 to $6 per coin per day.
- **Weather model:** the forecast spread was way off for some cities, and the paper book has never been above its starting point.
- **Sports:** zero bets in days. After fees there's just no edge vs the sportsbook line at $1 to $3 bet sizes, which is honestly the model working correctly.
- **The database grew to almost 1 GB in four days.** Logging everything has a cost.
- **A real bug:** after a trim order didn't fill, the retry reused an order ID the broker had already seen. Every sell after that got rejected, and an XLF options position sat open overnight. Fix: a fresh order ID for every order, back off on refusals, and sell anything left over from yesterday right at the open. Exactly the kind of thing you want to find on paper.

## Lessons learned

1. **Fees are the strategy.** Almost every losing system here would look okay before fees. High-frequency flipping on crypto at 0.25% a side is a money shredder.
2. **Publication bias is real.** Every strategy I found online (Instagram, YouTube, even papers) was shown because it worked *for that person, in that period*. The ones that didn't work never got posted. My backtests are the antidote.
3. **AI confidence is not accuracy.** An agent saying "80% confident" means nothing until you grade it. Scoring each scout's hit rate and down-weighting the bad ones was one of the best changes.
4. **Log what you *didn't* do.** The What-If ledger answers "are my rules too strict?" with data instead of feelings.
5. **Hard limits beat smart limits.** The Risk Guardian is the dumbest code in the repo and the part I trust most.
6. **Paper first, for real.** Every bug above would have cost actual money. The rule stays: no real money until paper is profitable after fees for weeks.
7. **Make it fun or you'll quit.** Building the alley first, on fake data, is what kept me going. Watching a little vessel carry a trade idea through the rain and get bounced at the Risk Gate never gets old.

## What's next

- Let the paper books run for a few weeks and grade everything honestly.
- Finish the full ORB backtest (2016 to now) and see if the paper's results survive real costs.
- Kill the strategies that stay negative and give the survivors more attention.
- Fill in more of the world map (there's a "settings" alley and a stocks alley waiting).
- **Only then** think about a tiny real-money budget. Probably $30. And probably still lose it.

If you build something like this: start with paper, keep secrets out of the repo, put a dumb kill switch in front of the smart stuff, and give yourself something fun to look at while you lose fake money.

*Not financial advice. I literally don't know how to trade. That's the whole point of the post.*
