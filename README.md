<h1 align="center">Prakhar Singh</h1>

<p align="center">
  <b>Randomized algorithms · Machine learning · Signal processing · Quantitative research</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/prakhar-singh52"><img src="https://img.shields.io/badge/LinkedIn-prakhar--singh52-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:prakhharsinghh@gmail.com"><img src="https://img.shields.io/badge/Email-prakhharsinghh%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE/blob/main/paper/gamma_capture_spy2025.pdf"><img src="https://img.shields.io/badge/Latest%20paper-Gamma%20Capture%20on%20SPY%200--DTE-24292F?style=flat-square&logo=readthedocs&logoColor=white" alt="Latest paper"></a>
</p>

---

## About my research

I'm a researcher interested in randomized algorithms, machine learning and signal processing, and in how they behave on noisy, high-volume data. I use financial markets as the place where claims get tested. Markets give large real datasets with no answer key, so a method either holds up out of sample or it doesn't, and I report both outcomes.

My current work asks whether volatility can be measured by counting instead of inferred from option prices. Price moves are treated as a random process: lay a ladder of barriers across the price path, count the crossings, and turn the count into an estimator. I calibrated it on every one-minute SPY bar of 2025 and tested it out of sample against Black–Scholes. I fixed the pass/fail criteria before touching the data, checked the estimator against simulated paths with a known answer, and published every result, including the failures.

### Research interests

- Randomized algorithms and numerical methods: randomized SVD, spectral clustering and sparse eigenvalue problems, and what randomization buys on large graphs and matrices
- Machine learning on noisy data: tree ensembles, neural networks and reinforcement learning, evaluated with strict time splits, proper loss functions and significance tests
- Graph computation and anomaly detection: finding fraud and money-laundering structure in transaction graphs at scale
- Stochastic processes and estimators: counting processes (Poisson, Skellam), overdispersion, jumps, and the bias that discrete sampling introduces
- Signal processing: extracting a signal from noisy time series, and how sampling rate and noise change what an estimator sees
- Honest evaluation: pre-registered criteria, out-of-sample tests, and reporting what failed

### How the projects connect

| Theme | Where it shows up |
|:--|:--|
| Randomness and simulation | [Calibration-Model_0DTE](https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE) and [Gamma-Capture](https://github.com/Prakhar-pratap-singh/Gamma-Capture): barrier-crossing counts as a random process, with simulated paths used to check and correct the estimator |
| Machine learning | [Bitcoin_Analysis](https://github.com/Prakhar-pratap-singh/Bitcoin_Analysis): logistic regression, random forest and an MLP under a strict time split. Artemis (in progress) is a reinforcement-learning agent |
| Data systems | [Stock_Analysis](https://github.com/Prakhar-pratap-singh/Stock_Analysis): an OAuth and Flask pipeline that turns an exchange API into clean one-minute data |

## Featured research

### [Counting Barrier Crossings: Gamma Capture vs Black–Scholes on SPY 0-DTE options](https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE)

A 12-week calibration and out-of-sample test of the Gamma Capture model on every one-minute SPY bar of 2025 (240 sessions, 93,060 bars), written up as a 15-page paper. I committed eleven acceptance criteria to the repository before the cleaning code first ran on SPY data, and the report gives the verdict on every one, including the ones that failed.

Black–Scholes needs a volatility $\sigma$ that can't be observed. Gamma Capture replaces it with something you can count: lay barriers $b$ dollars apart and count the crossings $N$ over $t$ session-days.

```math
\sigma_{GC} = \frac{b\,\sqrt{N/t}\,\sqrt{\text{Years}}}{S}, \qquad \lambda = \frac{\sigma_{\$}^{2}}{b^{2}}
```

| Question | Result |
|:--|:--|
| Does it recover a known $\sigma$ on simulated paths? | Yes, within 0.92% (with the re-centering counter) |
| How good are its volatility forecasts? | Best 1- and 5-session forecasts of 7 estimators (lowest QLIKE) |
| 0-DTE pricing vs Black–Scholes with 21-day realized vol | **Wins**: session MSE 2.39 vs 2.92, $p = 0.022$ |
| vs Black–Scholes with prior-day 1-minute realized vol | Ties: 2.39 vs 2.47, $p = 0.28$ |
| Where does it break? | Crossings are 1.8 to 2.6 times more dispersed than Poisson, tails are fatter than the Skellam, and payoffs show a put skew a flat $\lambda(K)$ can't produce |

<p align="center">
  <img src="https://raw.githubusercontent.com/Prakhar-pratap-singh/Calibration-Model_0DTE/main/paper/figures/fig08_estimators.png" width="860" alt="Left: annualized volatility through 2025 from close-to-close, Parkinson and corrected Gamma Capture estimators, with jump days shaded. Right: next-session forecast loss by estimator, where corrected Gamma Capture is lowest at 1 and 5 sessions.">
</p>

**Read it:** [paper (PDF)](https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE/blob/main/paper/gamma_capture_spy2025.pdf) · [results report](https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE/blob/main/report/REPORT.md) · [acceptance criteria](https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE/blob/main/docs/acceptance_criteria.md) · [notebooks](https://github.com/Prakhar-pratap-singh/Calibration-Model_0DTE/tree/main/notebooks)

**Built with:** Python, NumPy, pandas, SciPy, Matplotlib, pytest, LaTeX

## Projects

| Project | Question it asks | Built with |
|:--|:--|:--|
| **[Gamma-Capture](https://github.com/Prakhar-pratap-singh/Gamma-Capture)** | Does the volatility estimate alone drive 0-DTE pricing error? Prices a SPY at-the-money straddle four ways (ATR, VIX-fed Black–Scholes, intraday realized vol, barrier counting) on one shared pricing and grading engine, so only how $\sigma$ is estimated changes. | Python, pandas, SciPy, yfinance, Dukascopy data |
| **[Bitcoin_Analysis](https://github.com/Prakhar-pratap-singh/Bitcoin_Analysis)** | Does where price sits in its 20-day range predict next-day direction? Logistic regression, random forest and an MLP on a strict split (train 2015–2022, test 2023–2024). ROC-AUC lands at 0.51 to 0.54, only slightly above chance. | scikit-learn, pandas, seaborn, yfinance |
| **[Stock_Analysis](https://github.com/Prakhar-pratap-singh/Stock_Analysis)** | How do you get clean intraday data from an exchange API? Upstox OAuth through a small Flask app, NSE instrument lookup, then 1-minute OHLCV candles cleaned in pandas and exported to CSV. | Python, Flask, REST APIs, pandas |

## Other work

The code for these isn't public (sponsored or employer work), but I'm happy to walk through any of them.

- **Falling Knives** (sponsored, Feb 2025 to present): a Python engine that detects market reversals from RSI, MACD and Bollinger Bands and generates signals tested against historical data.
- **AI agent benchmarking, Hedgineer Capital**: benchmarked Claude Code on Anthropic and DeepSeek model backends using Terminal-Bench 2.0, and found an 18x cost reduction with DeepSeek V4-Pro.
- **Artemis** (in progress): a reinforcement-learning agent that combines GARCH volatility forecasts with Markov regime switching.

---

<p align="center">
  Want to talk randomized algorithms, machine learning, signal processing or the volatility work? Email me at <a href="mailto:prakhharsinghh@gmail.com">prakhharsinghh@gmail.com</a> or message me on <a href="https://www.linkedin.com/in/prakhar-singh52">LinkedIn</a>.
</p>
