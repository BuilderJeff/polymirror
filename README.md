# polymirror

A study of mirror-trading on Polymarket. The question:

> To what extent can a strategy that copies wallets picked for accuracy in a training period
> beat buy-and-hold-the-favorite in a later test period, after transaction costs?

The work has two parts. Study 1 is a historical, leakage-controlled test of whether any wallet
shows skill beyond what its entry prices already imply. Study 2 is a 48-hour live forward
experiment that paper-copies the top-10 wallets on the Polymarket profit leaderboard and marks every
copied position hourly. Neither finds an exploitable edge.

Results explorer: https://builderjeff.github.io/polymirror-results/
(source in [BuilderJeff/polymirror-results](https://github.com/BuilderJeff/polymirror-results)).
The full write-up is `paper/paper.tex`.

## Method

**Train/test split.** Trades are split at one calendar cutoff (2025-09-01). A wallet is scored only
on training trades from markets that also resolved before the cutoff, since otherwise the score
would depend on an outcome nobody knew at the selection date. `assert_no_leakage` in
`polymirror/leakage.py` raises if any selection row has a timestamp at or after the cutoff, and the
scorer calls it first.

**Proper scoring.** For each wallet with enough BUY entries, the scorer computes the Brier score
(and log loss) of its entry prices against realized outcomes. Selection never uses raw PnL, the
leaderboard, or reputation. Only BUYs are scored, because a SELL may close an earlier position
and the data cannot tell the two apart.

**Luck filter.** A wallet with a good score may simply have been lucky. For each wallet, the entry
prices are held fixed and outcomes are redrawn as Bernoulli(p) 10,000 times. The p-value is where
the observed score falls in that null distribution. Because many wallets are tested, p-values go
through Benjamini-Hochberg FDR control. Before scoring, fills are collapsed to one position per
wallet, market and outcome, since 71 fills in one market are one correlated bet.

**Favorite benchmark.** The simulator opens the same long the wallet opened (mirror) and, at the
same instant, a long on the favorite, defined as the side with mid above 0.50 at entry. The two
legs share timing, exit rule, cost model and spread, and differ only in which side is bought. Edge
is mirror return minus favorite return at holding horizons of N hours. Returns are averaged within
wallet first and then bootstrapped across wallets (or across markets in Study 2), with seeded
10,000-draw confidence intervals.

**Spread presets.** Free historical order-book depth does not exist, so the spread is a modelled
assumption (`polymirror/costs.py`). It is calibrated against current live books at $100, $1k and
$5k order sizes (`notes/spread_calibration.md`) and run at three presets: optimistic (1.0 cent full
spread at mid), base (2.5) and conservative (5.0), widening near 0 and 1 and on thin contracts.
Any result that survives only the optimistic preset counts as no result.

All parameters live in `config.py`, every random step takes an explicit seed (20260602), and nothing
reads the wall clock.

## Result

**Study 1.** Of 151 wallets with at least 8 resolved positions, none passes the luck filter, before or
after FDR correction. The smallest p-value is 0.305, and 126 of the 151 are above 0.9. The same holds at
activity floors of 10 positions (79 wallets) and 15 (27 wallets). Under chance alone about 7 or 8 raw
survivors would be expected at the lowest floor. With no eligible wallet, there is nobody to mirror
out of sample.

**Study 2.** The forward experiment ran from 2026-06-07 20:04 UTC for 48 hours. It captured 50,642
trades across 753 markets from 6 of the 10 leaderboard wallets, and marked each position hourly (999,012
marks, none missing). Selecting on the leaderboard is a deliberate departure from the proper-score rule,
forced by Study 1 leaving no wallets, so this part is exploratory.

Edge-decay curve, gross of spread, clustered by market (the independent unit) with 95% bootstrap CIs:

| Horizon | Edge (mirror minus favorite) | 95% CI | p | Cells |
|---|---|---|---|---|
| 1h | -5.9% | [-10.5%, -1.2%] | 0.013 | 1,763 |
| 2h | -8.0% | [-13.2%, -2.6%] | 0.003 | 1,744 |
| 4h | -7.7% | [-13.5%, -2.0%] | 0.010 | 1,659 |
| 8h | -8.0% | [-14.2%, -1.6%] | 0.015 | 1,436 |
| 12h | -6.9% | [-13.6%, 0.0%] | 0.050 | 1,240 |
| 24h | -6.2% | [-15.8%, +3.8%] | 0.211 | 737 |
| 47h | +18.7% | [-1.5%, +40.0%] | 0.074 | 214 |

The paper's appendix has the full table for all 47 horizons.

Over 1 to 12 hours the mirror loses to the favorite by 5.9% to 8.7%, and that gap is significant
when clustered by market. Clustered by wallet (6 wallets that disagree in sign) the same estimates
are insignificant. Beyond about 13 hours the sample shrinks to the earliest cohort and the estimate
changes sign with cohort composition, so no long-horizon claim is made. Both legs lose money in
absolute terms, mostly from in-game sports markets that settle to 0 or 1 inside the window. The
figures are before spread, which can only deepen the mirror's loss.

An interim 12-hour look had shown the opposite pattern, a by-wallet edge of +2.0% at 1h with
p = 0.006. It did not survive the larger sample.

The reading is that these markets price observable trades efficiently enough that neither
past-accuracy selection nor copying current winners beats the favorite at short horizons. A null
edge is consistent with efficiency and does not prove it.

## Reproduce

```
python -m venv .venv
.venv/bin/pip install -r requirements.txt      # requirements.lock has frozen versions
.venv/bin/python -m pytest                     # 106 unit tests, no network
.venv/bin/python config.py                     # self-test the config
```

Historical backtest (needs network for the first pull, then runs from cache):

```
.venv/bin/python -m polymirror.ingest          # resolved-market universe -> data/cache/
.venv/bin/python verify_viability.py           # candidate-wallet counts
.venv/bin/python run.py                        # sensitivity grid -> results/
.venv/bin/python plots.py                      # decay curve and accuracy-vs-profit plots
```

Study 1 (position-level luck filter) and the forward experiment:

```
.venv/bin/python -m scripts.discover_candidates
.venv/bin/python -m scripts.luck_filter_positions
.venv/bin/python -m scripts.leaderboard_watchlist   # writes data/watchlist.csv
.venv/bin/python forward_pull.py                    # on-demand pull and mark, state in data/forward/
.venv/bin/python forward_report.py                  # edge-decay table from the captures
```

The upstream APIs change over time. A fresh pull will return a different window of recent trades,
and some endpoints may have moved (the Data API `/trades` check in `smoke_test.py` currently returns
HTTP 410). The numbers above come from the cached snapshot, not from a re-pull.

## Limitations

See [LIMITATIONS.md](LIMITATIONS.md). The main ones are that a wallet is not a person, the spread
is modelled and not observed, the Data API exposes only the last ~4,000 trades per market, and
the forward test rests on six active wallets over one window dominated by live sports.

## Repository map

```
config.py             every parameter, plus the spread presets
polymirror/           package
  polyapi.py          cached, paginated, read-only client for Gamma, Data and CLOB
  schema.py           canonical trade schema
  leakage.py          assert_no_leakage and the train/test split
  scorer.py           accuracy scoring and the luck filter
  simulator.py        mirror simulator, favorite benchmark, edge-decay curve
  costs.py            modelled spread
  pricing.py          price series rebuilt from trade prints
  stats.py            seeded bootstrap, Benjamini-Hochberg
  ingest.py           builds the master trade frame
  forward.py          live forward collector
run.py, plots.py      backtest grid and figures
forward_*.py          forward experiment: collect, pull, report
scripts/              discovery, luck-filter and watchlist scripts
tests/                unit tests
notes/                API schema, spread calibration, migration and ingest notes
paper/                paper.tex, figures, table scripts
webapp/               source for the results explorer
METHODS.md, LIMITATIONS.md, PAPER.md   method, caveats, interim write-up
```
