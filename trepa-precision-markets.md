---
title: "Trepa and the Move From Binary Bets to Precision Markets"
subtitle: "Why a one-minute forecasting game on Solana is more interesting than another up/down casino"
author: "hummusonrails"
format: "X long-form post / thread source"
tags: [Trepa, prediction-markets, Solana, forecasting, USDC]
required_tag: "@trepa_io"
visual: "visuals/trepa-2x2-matrix.svg"
---

# Trepa and the Move From Binary Bets to Precision Markets

Most prediction markets ask one blunt question:

> Were you right or wrong?

Trepa asks a more useful one:

> How much information was in your number?

That difference sounds small. It is not. It changes the strategy, the incentives, and the kind of people who should care about the product.

Trepa is a one-minute forecasting game on Solana. In each Flash Pool round, players pay the same fixed entry fee, currently 1 USDC, and predict a short-horizon asset price, starting with BTC. The round has a 30-second forecasting window, a 30-second resolution window, and then automatic settlement. Instead of betting “up” or “down,” players submit a price estimate. After resolution, Trepa ranks everyone by absolute error: how far each estimate was from the outcome.

Under the standard median-error rule, a player wins when their error is strictly below the median error. In a typical pool, that means roughly half the field wins and half loses before skill is considered. Winners receive their entry fee back, then split the prize pool funded by losing entry fees after the platform take. Among winners, the closer forecasts receive larger shares through an accuracy-weight curve.

That is the core design choice: Trepa turns price prediction into a precision contest, not a binary coin flip with better UI.

## The 2x2: where Trepa belongs

![Prediction markets 2x2: Trepa as flash-resolution, precision-payout forecasting](./visuals/trepa-2x2-matrix.svg)

I would map the prediction markets landscape along two axes:

1. **Payoff granularity** — binary right/wrong payouts vs continuous payouts based on closeness.
2. **Resolution horizon** — long-horizon events vs flash-resolution markets.

That gives four buckets:

| | Binary payoff | Precision payoff |
|---|---|---|
| **Long horizon** | Event markets: elections, legal outcomes, product launches | Forecasting tournaments: Metaculus, Good Judgment, calibration leagues |
| **Short horizon** | Up/down trades, sportsbook-style props, fast binary markets | **Trepa Flash Pools: 1-minute numerical forecasting where closeness matters** |

Polymarket-style markets are strongest when the world eventually produces a clean yes/no answer. Forecasting tournaments are strongest when the community wants calibrated probabilities or numerical estimates over time. Sportsbook-style markets are strongest when the user wants a familiar “pick a side” experience.

Trepa is trying to own a different quadrant: fast, repeatable, numerical, skill-expressive prediction.

## Why precision payouts change incentives

Binary markets compress information.

If BTC is at 100,000 and I think it will resolve at 100,020, while you think it will resolve at 101,500, a simple “up” market can treat both of us as identical. We were both directionally correct. The payout does not care that one forecast was useful and the other was mostly noise.

Trepa’s model cares.

Because error is measured as distance from the outcome, the game rewards sharper estimates. Because winners are determined relative to the field’s median error, the game does not require a perfect forecast; it requires being more precise than the room. Because prize shares among winners are accuracy-weighted, the marginal benefit of better precision does not stop at crossing the win/loss line.

That creates a different player psychology:

- In a binary market, the instinct is often “which side is mispriced?”
- In Trepa, the instinct becomes “what number is defensible?”
- In a binary market, a tiny boundary miss can zero the trade.
- In Trepa, every tick of accuracy can matter.
- In a binary market, being directionally right may be enough.
- In Trepa, direction is only a shadow of the real question: distance.

This makes Trepa feel closer to competitive forecasting than to leverage trading. It is still financially risky. Players can lose their entry fee. But the scoring primitive is epistemic: how close was your model of the next minute?

## What Trepa gets right

**1. It makes forecasting legible.**

A one-minute round is easy to understand. Predict, wait, settle, repeat. The product does not ask users to understand order books, odds formats, implied probability, funding rates, or exotic derivatives before they can participate.

**2. It separates winning from scoring.**

Trepa uses the median-error rule for payouts, while Precision Score is a separate 100–1000 measure for leaderboards and streaks. That distinction matters. A player can understand the cash game as relative performance against the field, while the score gives a normalized signal of accuracy against volatility.

**3. It rewards being less wrong.**

Most real-world forecasting is not about prophetic certainty. It is about improving the distribution of errors. Trepa’s accuracy weighting makes that visible. A forecast that is “almost exactly right” should not receive the same treatment as one that barely crossed a binary threshold.

**4. It creates high-frequency feedback loops.**

Prediction markets often suffer from long feedback cycles. If an election market resolves in months, participants wait months to learn whether their model was useful. Trepa compresses feedback into a minute. That is powerful for learning, retention, and iteration.

**5. Solana is a sensible settlement layer for this shape of product.**

Fast, low-cost, high-frequency rounds need cheap settlement. A 1 USDC entry game cannot tolerate settlement overhead that dominates the stake. Trepa’s design depends on transaction costs being practically invisible to normal gameplay.

## The trade-offs

The precision-payout model is not obviously superior in every context. It is better for some questions and worse for others.

**1. Short horizons can reward microstructure more than macro insight.**

A one-minute BTC forecast is not the same as a six-month thesis about adoption, liquidity, or regulation. It may reward pattern recognition, volatility intuition, and rapid adjustment, but it can also drift toward noise-chasing if players mistake randomness for signal.

**2. The UX burden is higher than “up or down.”**

Binary prediction is cognitively cheap. Pick yes or no. Trepa asks for a number. That is more expressive, but also more intimidating. The product has to make the act of choosing a price feel natural, not like filling out a quant form.

**3. Relative scoring introduces strategic questions.**

Because the median error determines the win cutoff, players are not only forecasting the outcome; they are implicitly competing against the distribution of other forecasts. That can be fun, but it also means the best strategy may depend on crowd behavior, not only price behavior.

**4. Accuracy weighting can concentrate payouts.**

A steep accuracy curve makes precision valuable, but it can also make outcomes feel harsh when a very small improvement captures a much larger share. Trepa’s capped proportional payout helps, but users will still need clear post-round explanations.

**5. The game needs liquidity and diversity of estimates.**

Median-based games become more interesting as pools get deeper. Thin pools, duplicate predictions, or correlated strategies can create edge cases. Trepa documents rare cases like best-coalition exceptions, but the healthier long-term answer is active, diverse participation.

## Why this matters for prediction-market literature

Prediction markets are often discussed as mechanisms for aggregating beliefs. But “belief” can mean different things.

A binary market captures a probability: how likely is this event? A numerical forecast captures a distributional claim: where do I think the value will land, and how tightly can I specify it?

Trepa is interesting because it brings that second frame into a consumer-grade crypto product. It is not asking users to only reveal whether they think BTC is going up. It asks them to reveal a point estimate, then measures the estimate against both the realized outcome and the crowd.

That makes Trepa part of a broader shift from prediction markets as opinion exchanges to prediction markets as scoring environments.

In the classic binary model, market prices are the main public artifact. In Trepa, the public artifact can become richer:

- distribution of submitted estimates
- median error over time
- volatility-adjusted Precision Scores
- player calibration and streaks
- how crowd estimates react during high-volatility periods

If Trepa makes those aggregate signals legible, it could become more than a game. It could become a laboratory for short-horizon belief formation.

## The best version of Trepa

The strongest version of Trepa is not “Robinhood for one-minute bets.” That frame undersells it.

The stronger frame is:

> Trepa is a precision market: a game where every participant submits a number, the market resolves quickly, and the payout function rewards being closer to reality than the crowd.

That has obvious entertainment value. But it also has educational value. It teaches users that forecasts are not just vibes with a direction attached. Forecasts have error bars. Forecasts can be compared. Forecasts can improve.

If prediction markets are going mainstream, they will need more than yes/no speculation. They will need formats that make accuracy tangible.

Trepa is one of the cleaner attempts I have seen at that idea.

The open question I would watch:

> Can a consumer game make people better calibrated forecasters, or will it mostly reveal who is already good at short-horizon market intuition?

Either answer would be useful. That is what makes Trepa worth paying attention to.

@trepa_io

## Suggested X thread version

1/ Most prediction markets ask: “Were you right or wrong?”

Trepa asks a sharper question: “How much information was in your number?”

That one design choice changes the incentive model.

2/ Trepa is a one-minute forecasting game on Solana.

30s to submit a BTC price estimate. 30s to resolve. Same fixed entry fee for everyone, currently 1 USDC. Settlement is automatic.

No “up/down” button. You submit a number.

3/ The winner is not whoever picked the right side.

Trepa ranks everyone by absolute error: distance between your estimate and the resolved price.

Under the standard rule, you win if your error is strictly below the median error.

4/ That means Trepa is closer to a precision market than a binary market.

Binary markets compress information. A forecast that is 20 dollars off and one that is 1,500 dollars off can both be “right” directionally.

Trepa keeps the distance visible.

5/ My 2x2 for the category:

- Long horizon + binary: Polymarket-style event markets
- Long horizon + precision: forecasting tournaments
- Short horizon + binary: up/down props
- Short horizon + precision: Trepa Flash Pools

6/ Why this matters: the incentive shifts from “pick a side” to “defend a number.”

That rewards calibration, not just direction.

It also makes every marginal improvement in accuracy matter because prize shares among winners are accuracy-weighted.

7/ The best part of the design: fast feedback.

Most prediction markets resolve slowly. Trepa compresses learning into a minute. Forecast, resolve, update your model, repeat.

That is useful if the goal is to teach people what forecasting error feels like.

8/ The trade-offs are real.

One-minute BTC forecasts can become noise-chasing. Asking for a number is harder UX than asking “up or down.” Median-based games also depend on healthy, diverse participation.

This is not magic. It is a mechanism with constraints.

9/ But the mechanism is interesting because it treats forecasting as a scored skill.

Not just opinion. Not just vibes. Not just “bullish/bearish.”

A numerical claim about reality, tested quickly against an outcome and a crowd.

10/ The open question I’d watch:

Can a consumer game make people better calibrated forecasters, or will it mostly reveal who already has short-horizon market intuition?

Either way, Trepa is a useful experiment in where prediction markets go next.

@trepa_io

## Submission angle paragraph

This piece frames Trepa as a “precision market” rather than another binary betting product. The angle is that Trepa’s most interesting contribution is not speed alone, but the shift from side-picking to numerical error minimization: a design that rewards calibration, exposes forecast quality, and creates fast feedback loops for prediction-market participants.
