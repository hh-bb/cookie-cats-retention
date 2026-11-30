# cookie-cats-retention

Moving a paywall gate from level 30 to level 40 in a mobile game. Did it hurt retention?

![retention](figures/retention.png)

## Answer

**Keep the gate at 30.** 7-day retention drops from 19.0% to 18.2% when it moves to 40.

| | gate 30 | gate 40 | diff | p | P(gate 30 better) |
|---|---|---|---|---|---|
| 1-day retention | 44.8% | 44.2% | 0.59 pp | 0.074 | 96% |
| 7-day retention | 19.0% | 18.2% | 0.82 pp | 0.002 | 99.9% |

90,189 players, randomised at install.

## What I checked before believing it

- **Sample ratio mismatch.** 44,700 vs 45,489 players. A fair 50/50 split gives a gap that big less than 1% of the time (chi-square p = 0.009). The extra gate 40 players look normal on zero-round share, so I kept going, but this is the first thing I'd raise with engineering
- **One player with 49,854 rounds.** About 3,500 a day, likely a bot. Doesn't matter for retention (one yes/no among 90k), would matter for rounds
- **Power.** The test could detect about 0.73 pp on 7-day retention and 0.93 pp on 1-day. So 7-day clears the bar and 1-day doesn't: "not significant" there means too small to see, not zero

![bootstrap](figures/bootstrap.png)

## What I didn't do

Compare only players who reached the gate. It sounds right because only they saw it, but rounds played happen after assignment and the gate changes them. Filtering on them breaks the randomisation. Everything here is intention to treat.

![rounds](figures/rounds.png)

## Methods

- Wilson intervals for the rates
- Two-proportion z-test and a bootstrap of the difference
- Beta-Binomial posterior with a flat prior for P(better) and expected loss
- MDE at 80% power, 5% significance

## Run it

```
pip install -r requirements.txt
fetchcache pull
jupyter nbconvert --execute --to notebook --inplace ab_test.ipynb
```

Data: the Cookie Cats dataset (originally a DataCamp project) from the [ryanschaub](https://github.com/ryanschaub/Mobile-Games-A-B-Testing-with-Cookie-Cats) mirror, pinned by hash in `data.lock` with [fetchcache](https://github.com/hh-bb/fetchcache).
