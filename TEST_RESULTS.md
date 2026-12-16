# Test results — entry 7 (e7)

Cutoff being fought: live dev leaderboard, paid 10, rank 10 cutoff
**+91.82 SOL** (967 fills, 40 mints), rank 1 +318.15 SOL (4,748
fills, 158 mints). History on dev: e3 +35.33, e4 +56.21, e5 +74.89,
e6 +82.62 (gap -9.20, predicted rank 11–14, fills 2,798 / mints 101,
DD 0.147, ex-top3 +40.29).

Method change: the final is a fresh 6h window, and e6's rolling 6h
median (+0.82 SOL) lost to e5's (+1.07) while its dev score rose.
Dev 24h compounding is not the final's predictor, so e7 was scored
on seven rolling 6h windows (3h step, fresh 10 SOL, mints created
inside the window) with the pilot local engine port, median and top
quartile (6th of 7 sorted) as the targets, guardrail pass count as a
constraint, and dev sim mean plus official grade-local as the
sanity check. Roughly 350 variants: coordinate sweeps over
selectivity, sizing, harvest, and exits, regime-switch grids, and a
velocity-decay exit / velocity-gated adds family.

## What the data said

In a fresh 6h window the equity gates (second wave at 27 SOL, sniper
at 60) rarely open, so the window is decided by the seed lane, the
guardrail lane, and the ladder. Full-size breadth into the first ten
merely-active coins dilutes the 10 SOL before any runner compounds.
Cutting the seed lane to five coins at a larger fraction, with the
tiny guardrail lane carrying breadth and promoting its runners,
moved the rolling median more than every harvest or exit tweak
combined. The same selectivity applied for the whole 24h dev window
collapses dev (breadthTarget 4 alone: dev sim +49.78), because over
24h breadth is what catches the runner that compounds. The fix is a
regime switch on marked equity, not a compromise parameter set:
selective while equity is under 21 SOL, e6 breadth past it.

Velocity exits (exit a proven position when 20–50 slot price
velocity falls through -12…-25%) graded worse on rolling top
quartile at every setting that bound. Velocity-gated adds are the
opposite: refusing early-regime tranches when 50-slot velocity is
under -20% raised both median and top quartile. Dead ends measured
this round, on rolling: tighter trail arm (1.3) global, early time
stops 120–200 as a global setting (top quartile up, median and dev
down), breadth buyer/trade gates at 40/40 (seed lane starves,
guardrail churns), seedFloor above 1.25 (drawdown guardrail fails),
and every global version of the selective set.

## What moved (rolling 6h, fail key 11; dev sim mean, 2 keys)

| Change | Roll med | Roll q3 | Pass | Dev sim |
|---|---|---|---|---|
| Entry 6 as shipped | +0.82 | +6.96 | 7/7 | +88.74 |
| breadthTarget 5 alone | +2.20 | +8.41 | 7/7 | +71.50 |
| stop 0.78 alone | +3.65 | +5.52 | 7/7 | +28.36 |
| seedFrac 0.35 alone | +1.19 | +6.86 | 7/7 | +67.43 |
| regime eq40, bt6, sf0.3, guardBank 1.05 | +3.06 | +8.14 | 7/7 | +81.27 |
| regime eq21, bt5, sf0.32, earlyStop 0.66, earlyAddVel -0.2, guardBank 1.05 (shipped) | +7.84 | +15.43 | 7/7 | +74.22 |

Shipped point across failed-tx keys, rolling: key 11 med +7.84
q3 +15.43, key 22 med +8.00 q3 +15.32, key 33 med +7.76 q3 +11.52,
key 44 med +7.69 q3 +15.99, guardrails 7/7 on every key, window
PnLs (key 11) +10.4, +0.4, -1.1, -2.7, +7.8, +15.4, +16.8, trips
22–28, DD 0.09–0.47. Entry 6 on the same keys: med +0.77…+0.86,
q3 +2.60…+6.96. Dev sim shipped: 4-key mean +75.47 (worst +67.36,
ex-top3 +35.91), 8-key mean +67.32 (worst +48.41) against e6's
4-key +87.53 / 8-key +81.56. The dev tail is the honest cost: some
failed-tx draws break the early runner sequence before the regime
switch opens breadth.

## Official grade-local (kit CLI, process driver, worktree)

```
net PnL   72.236434403 SOL  (return 7.223643440, 90% interval 31.253730289 .. 123.366684833 SOL)
top coins 3 coins made 47% of the gains; without them net PnL is 33.72 SOL
trading   2546 fills over 98 coins, 100 round trips, win rate 0.330000000, max drawdown 0.160059572, 377 rejected, 61 failed
fees      5.625471134 SOL curve + 0.274155000 SOL tx; at 2x fees net PnL 59.781811728 SOL
guardrails met (coins ok: 98 hold a round trip of at least 0.010000000 SOL, over 100 such round trips, drawdown ok)
action_log_sha256 d1aa1fedca88c6c56ddaf983db7bf0f1d622d5b79c01f4cab3f37b5f08b69681
L1 regrade reproduced byte for byte
```

## Distance to cutoff, honestly

Dev: +72.24 SOL is **19.58 SOL under the +91.82 paid-10 cutoff**,
below e6 (+82.62, gap -9.20) and below e5 (+74.89). On dev numbers
alone this entry sits outside the paid places, roughly rank 15–20,
and the dev gap did not close. That was the trade the method change
accepted: the final is not the dev window.

Final-window proxies: rolling median +7.84 against e5's +1.07 and
e6's +0.82; top quartile +15.43 against e6's +6.96; guardrails 7/7
on four failed-tx keys. Both rolling targets beat e5 and e6 by
multiples, not margins. Predicted final outcome: paid places if the
fresh 6h window holds a runner the guardrail lane promotes or the
five-coin seed lane catches at 32% sizing — the top-quartile windows
here print +15…+17 SOL from 10 — with guardrails passing on the
rolling evidence; a quiet window lands near the rolling median,
which is now solidly positive instead of near zero, and the worst
rolling window is -2.91. The risk that remains is the one dev
exposes: if the final window's early runner sequence breaks on
failed transactions before equity crosses 21 SOL, the selective
regime has fewer full-size coins to recover with.
