# Nubra vs Zerodha Kite: What Traders Complain About

A teardown of recent Play Store reviews, with one product fix and how to measure it.

## Summary

I read 31 recent Google Play reviews (18 for Nubra, 13 for Kite), tagged each by theme and weighted Nubra's by "helpful" votes.

- Nubra's two most-upvoted complaints (9 and 5 votes) are about exiting a position and editing stop-loss/target. Nubra's own reply says one-tap exit already exists, so the gap is discoverability, not a missing feature.
- Half of Kite's specific complaints (3 of 6) come before the first trade: account opening, KYC and login.
- Proposed fix: make exiting one obvious action, with one confirmation that cancels linked orders and exits, and let stop-loss and target be edited independently.
- Success metric: median and p90 time from opening the position screen to the exit order being confirmed.

## 1. Why this matters

Nubra is built for options traders. In options, the price of a contract moves much faster than the stock under it, so the moment a trader wants out is the moment a slow or confusing flow costs the most money. A broker can win on low brokerage and still lose those users if exiting feels risky.

## 2. Method

- Read the most recent Play Store reviews for each app, sorted by *Most recent*.

  | | Nubra | Kite |
  |---|---|---|
  | Reviews read | 18 | 13 |
  | Date range | 22 Oct – 26 Nov 2026 | 1 – 2 Dec 2026 |
  | Store rating | 4.2 | 4.4 |

- Tagged each review with one theme, or two if it raised two separate issues.
- Used "helpful" votes to see which Nubra problems other users agree with.

> **Limits.** This is a small, recent sample, so the counts are directional, not statistically significant. Store reviews over-represent unhappy users. Nubra gets far fewer reviews, so its 18 span about five weeks while Kite's 13 span two days.

## 3. What the reviews say

![Reviews per theme: Nubra vs Kite](themes.png)

<details>
<summary>Same data as a table</summary>

| Theme | Nubra (18) | Kite (13) |
|---|---|---|
| Generic praise ("good", "excellent") | 6 | 6 |
| Account opening, KYC, login, settings | 4 | 3 |
| Order, exit and SL/TP flow | 3 | 0 |
| Lag, crashes, chart sync | 3 | 1 |
| Brokerage or P&L clarity | 2 | 0 |
| Withdrawals | 0 | 1 |
| Feature request (indicator) | 0 | 1 |
| Vague complaint | 1 | 1 |

</details>

*One Nubra review mentions both lag and brokerage, so it is counted under each.*

### The Nubra reviews other users agree with most

![Most-upvoted Nubra complaints](helpful_votes.png)

| Helpful votes | Rating | What the user said (paraphrased) |
|---|---|---|
| 9 | 5★ | Changing a stop-loss takes several taps and a confirmation popup, and SL can't be changed without also touching the target. Wants SL and TP editable independently, in one action. |
| 5 | 1★ | Exiting needs the pending order cancelled first; "every second matters" in options. |
| 4 | 1★ | Keeps asking for KYC on an active account; sometimes can't log in. |
| 3 | 1★ | A section still locked a week after linking a bank account; no response from support. |

## 4. Findings

### 1. Exiting a position is Nubra's highest-signal problem
The two most-upvoted reviews are both about getting out of, or protecting, a position. Even the 5★ reviewer took the time to complain about it.

### 2. The feature exists; users can't find it
Nubra's reply to the 5-vote review says the app already has one-tap exit. Nubra also offers stop-loss and target directly on its charts, and Flexi Orders for pre-set exit conditions. The tools are there; the reviews say the path to them is not obvious. A feature users can't find during a fast market works like a missing one.

### 3. Order errors appear after the user acts, not before
A user set a limit as a percentage in order preferences and then got *"enter price as a multiple of 0.05"*. The tick-size rule was checked only after the user had committed.

### 4. Half of Kite's specific complaints come before the first trade
3 of its 6 specific complaints are about access: account opening (a ₹1 penny-drop loop ending on a black screen, an application rejected 7–8 times) and a login captcha. The other 3 are chart loading, a withdrawal delay and a request for an indicator. Kite's order and exit flow drew no complaints in this sample.

### 5. Nubra locks the app until KYC is complete, and that costs trust
One reviewer read the locked interface as a sign of a scam. A new user can't see the option chain or the strategy builder, the reasons to choose Nubra, before handing over documents.

### 6. Low brokerage is Nubra's most-praised point, but users can end up on the wrong plan
Nubra lets each user choose ₹5 per lot or ₹20 per order. One user paid ₹200 on Nubra against ₹20 on Kite for the same order: that matches a 40-lot order on the per-lot plan. Per lot is cheaper only up to 4 lots an order; above that, the per-order plan wins. Another user found P&L confusing across several scalping trades and asked for P&L per trade.

*Idea:* show the brokerage under both plans on the order screen, and suggest switching once a user's orders regularly exceed 4 lots. It turns the customisable plan from a surprise into a reason to trust Nubra.

## 5. Proposed fix: make exiting one obvious action

```mermaid
flowchart LR
  subgraph Today["Today, as I read the reviews"]
    A1[Open position screen] --> A2[Find pending order] --> A3[Cancel it] --> A4[Confirm] --> A5[Exit] --> A6[Confirm]
  end
  subgraph Proposed
    B1[Open position screen] --> B2["Exit (cancels linked orders)"] --> B3[Confirm once]
  end
```

1. **Exit is the most prominent action on every position card.** One confirmation cancels linked pending orders and places the exit. The cancel must be confirmed before the exit is sent, so a stop-loss that triggers in between can't cause a double exit.
2. **Stop-loss and target can be edited independently**, inline on the position, with no extra popup.
3. **Prices snap to the valid tick size** before submit, instead of an error after.

## 6. How I'd measure it

| Metric | Type | What it tells us |
|---|---|---|
| Median and p90 time from opening the position screen to the exit order confirmed | Primary | The speed promise to options traders. p90 catches the slow cases that cost the most |
| % of exits where the user cancels a pending order first | Primary | Should fall close to 0 if the fix works |
| SL/TP edit flows started but abandoned | Secondary | Friction left in the modify flow |
| Tick-size rejections per 1,000 orders | Secondary | Errors prevented before submit |
| Support tickets and reviews mentioning exit or stop-loss | Lagging | Whether users notice the change |
| Order failure rate and latency at market open | Guardrail | The new exit must not slow the order path |
| Unintended cancels and double exits | Guardrail | One-tap exit must never cancel an order the user wanted, or exit twice |

Timing starts when the user opens the position screen, not when Exit is tapped, so users who cancel a pending order first are still counted.

**Rollout.** Release to a percentage of active F&O users first, then compare time-to-exit and the cancel-first rate against a control group over two weeks of expiries before going to 100%.

## 7. A second opportunity: let people look before KYC

Let a new user browse the option chain and strategy builder on delayed data before KYC, with a clear "complete KYC to trade" step.

| Metric | What it tells us |
|---|---|
| Install → KYC-started → KYC-complete conversion | Whether the preview pulls people into onboarding |
| Day-7 first-trade rate for new accounts | Whether preview users actually trade |
| Reviews mentioning "fake", "scam" or locked screens | The trust signal behind finding 5 |

## 8. What I'd check next

- Test the exit and SL/TP flows hands-on, on both apps, during market hours: taps and seconds to exit a two-leg options position.
- Repeat the tagging on 100+ reviews per app, iOS included, to see whether the pattern holds.
- Read Nubra's help centre and app tour to see where one-tap exit is explained today.
