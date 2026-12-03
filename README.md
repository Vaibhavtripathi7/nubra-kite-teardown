# Nubra vs Zerodha Kite: what traders complain about

*Vaibhav Tripathi · December 2026 · Zerodha Kite user and investor*

**Finding:** Kite's complaints come *before* the first trade: account opening, KYC, login. Nubra's two most-upvoted complaints are about getting *out* of a trade. Nubra's own reply says one-tap exit already exists, so the gap is **discoverability**, not a missing feature. For options traders, a slow exit costs money.

---

## 1. Method

- Read the most recent Google Play reviews for both apps (sorted by *Most recent*):
  - **Nubra:** 18 reviews, 22 Oct – 26 Nov 2026, store rating 4.2
  - **Kite:** 13 reviews, 1 – 2 Dec 2026, store rating 4.4
- Tagged each review with one theme, or two where it raised two separate issues.
- Weighted each Nubra review by its "helpful" votes to see which problems other users agree with.
- Nubra gets far fewer reviews, so its 18 span about five weeks, while Kite's 13 span two days.

**Limits:** this is a small, recent sample. Read the counts as directional, not statistically significant. Store reviews also over-represent unhappy users.

## 2. What the reviews say

| Theme | Nubra (18) | Kite (13) |
|---|---:|---:|
| Generic praise ("good", "excellent") | 6 | 6 |
| Order, exit and SL/TP flow | **3** | 0 |
| Lag, crashes, chart sync | 3 | 1 |
| Account opening, KYC, login, account settings | 4 | 3 |
| Brokerage or P&L clarity | 2 | 0 |
| Withdrawals | 0 | 1 |
| Feature request (indicator) | 0 | 1 |
| Vague complaint | 1 | 1 |

*One Nubra review mentions both lag and brokerage, so it is counted under each.*

### Most-upvoted Nubra reviews

| Helpful votes | Rating | Issue |
|---:|:--:|---|
| 9 | 5★ | Modifying a stop-loss needs several taps and a confirmation popup, and SL can't be changed without also modifying the target. Asks for independent, single-action SL/TP edits. |
| 5 | 1★ | No reliable stop-loss; to exit, the pending order has to be cancelled first. "In options trading, every second matters." |
| 4 | 1★ | Keeps asking for KYC on an active account; sometimes can't log in; plans to close the account. |
| 3 | 1★ | A section still locked a week after linking a bank account; no response from support. |

## 3. Findings

1. **Exiting a position is Nubra's highest-signal problem.** The two most-upvoted reviews (9 and 5 votes) are both about exiting or protecting a position, which is the moment that matters most to the options traders Nubra is built for.
2. **The feature exists, but users can't find it.** Nubra's reply to the 5-vote review says one-tap exit is already in the app. A feature users can't find in a fast market works like a missing one.
3. **Order-entry errors come after the user acts, not before.** One review describes setting a limit as a percentage in order preferences, then getting "enter price as a multiple of 0.05". The tick-size rule was enforced only after the user had committed.
4. **Kite's complaints come before the first trade.** Its concrete complaints are account opening (₹1 penny-drop loop with a black screen, an application rejected 7–8 times), a login captcha and withdrawals. Its trading flow drew almost no complaints in this sample.
5. **Nubra locks its interface until KYC is complete.** One reviewer took this as a sign of a scam. A new user can't see the option chain or the strategy builder, the reasons to pick Nubra, before handing over documents.
6. **Low brokerage is Nubra's most-praised point, but the pricing model surprises people.** One user paid ₹200 on Nubra against ₹20 on Kite for the same order, because of per-lot vs per-order charging. Another found P&L confusing across several scalping trades and asked for P&L per trade.

## 4. Proposed fix: make exiting one obvious action

- On the position card, make **Exit** the most prominent action. One confirmation cancels linked pending orders and places the exit.
- Let users edit **stop-loss and target independently**, inline on the position, with no extra popup.
- Snap prices to the tick size, or show the valid tick before submit, instead of returning an error after.

### How I'd measure it

| Metric | Type | Why |
|---|---|---|
| Median time from tapping Exit to the exit order confirmed | Primary | The core speed promise to options traders |
| % of exits where the user cancels a pending order first | Primary | Should fall close to 0 if the fix works |
| SL/TP modify flows started but abandoned | Secondary | Friction in the modify flow |
| Order rejections for invalid tick size, per 1,000 orders | Secondary | Errors caught before vs after submit |
| Support tickets and reviews mentioning exit or stop-loss | Lagging | Whether users notice the change |
| Order failure rate and latency at market open | Guardrail | The new exit must not slow the order path |

**Rollout:** ship to a percentage of active F&O users first, then compare time-to-exit and cancel-first rate against a control group over two weekly expiries.

## 5. Second opportunity: a read-only preview before KYC

Let a new user browse the option chain and strategy builder on delayed data before KYC, with a clear "complete KYC to trade" step.

| Metric | Why |
|---|---|
| Install → KYC-started and KYC-started → KYC-complete conversion | Shows whether the preview pulls people into onboarding |
| Day-7 first-trade rate for new accounts | Whether preview users actually trade |
| Reviews mentioning "fake", "scam" or locked screens | The trust signal from the review above |

## 6. What I would check next

- Repeat the tagging on 100+ reviews per app, including iOS, to test whether the pattern holds.
- Test the exit flow hands-on on both apps during market hours: taps and seconds to exit a two-leg options position.
- Read Nubra's support FAQ and app tour, to see where one-tap exit is explained today.
