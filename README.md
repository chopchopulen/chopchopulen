## Harry Zhang

Applied Mathematics and Computer Science at UC Berkeley. I build quantitative research systems
and then try to break them.

Most of what I work on is market microstructure and statistical estimation — order book
reconstruction, market making, volatility forecasting, covariance cleaning. A recurring theme
across these repos is that each one contains a `FINAL_NUMBERS.md` recording what the project can
and cannot claim, including the results I had to retire after auditing my own work. Several of
those audits overturned the headline result. Those sections are the part I'd point at first.

### Projects

| repo | what it is |
|---|---|
| [**lob-engine**](https://github.com/chopchopulen/lob-engine) | C++17 Nasdaq ITCH 5.0 limit order book engine. Reconstructs a 268,744,780-message session (8.2 GB) in 14.7 s. Using ITCH order-ID linkage for ground-truth aggressor labels, shows BVC beats Lee-Ready on non-tautological buckets — the opposite of my own earlier framing. |
| [**options-mm**](https://github.com/chopchopulen/options-mm) | Options market-making simulator on a Heston underlying. Nine-component P&L attribution, a spread derived with no fitted coefficients, and a blind audit that found 21 defects behind a green test suite. |
| [**ml-vol-momentum**](https://github.com/chopchopulen/ml-vol-momentum) | Do ML volatility forecasts improve momentum sizing? Nine forecasters against two zero-parameter baselines on a purged, embargoed panel. A 126-day rolling estimator wins. |
| [**rmt-covariance-cleaning**](https://github.com/chopchopulen/rmt-covariance-cleaning) | Random matrix theory for covariance estimation. Six estimator families (seven cleaning configurations) implemented from the source papers; the kernel rotationally-invariant estimator beats the sample covariance on 97 of 97 walk-forward folds across 63 years of survivorship-free data. |
| [**prosperity-bot**](https://github.com/chopchopulen/prosperity-bot) | IMC Prosperity 4 algorithmic trading bot. Top 500 globally, solo, of 19,000+ teams. |

### Also

Vehicle dynamicist on Berkeley Formula Racing — I own the team's
tire and vehicle-dynamics data infrastructure, which means Magic Formula tire fitting and a
10,000-line MATLAB lap simulator. 10th overall at FSAE Michigan 2026.

Reach me at harryzhang_@berkeley.edu · [LinkedIn](https://linkedin.com/in/harrytzhang)
