# Joaquim Silva

I earned a BSc in Management with Finance at the University of Warwick (First Class Honours) and went on to study for an MSc in Finance & Accounting at Imperial College London. As a Quantitative Trading Analyst at D+A Strategies, I backtested yen-funded FX carry trades in Python and studied how financing and storage costs affected the profitability of copper spot-forward trades.

I'm interested in what happens between spotting a price discrepancy and getting a trade filled. That question comes up in two of my projects, from stale prediction-market quotes to the cost of trading several legs of a basket in IMC Prosperity.

## [Prediction markets](https://github.com/JoaquimSilva770/prediction-market-research-framework)

If Tesla moves first, can I still trade at the price I saw on the prediction market? I built a Python backtester that walks the order book, tracks partial fills and keeps a separate cost basis for each position.

The [execution notebook](https://github.com/JoaquimSilva770/prediction-market-research-framework/blob/main/notebooks/04_multi_position_execution_backtest.ipynb) uses synthetic prices for Tesla, Bitcoin, crude oil and a Fed decision. The delay is built into the simulation so I can check how the engine handles it.

## [IMC Prosperity 4](https://github.com/JoaquimSilva770/imc-prosperity-research-review)

In Round 5 the five PEBBLES prices summed to almost 50,000. Trading the basket meant crossing five spreads, and the replay left inventory in every leg. The [Round 5 notebook](https://github.com/JoaquimSilva770/imc-prosperity-research-review/blob/main/notebooks/05_round5_execution_research_pipeline.ipynb) follows that result and the market-making and mean-reversion strategies I tested.

## [GSA Capital SPARK 2026](https://github.com/JoaquimSilva770/gsa-spark-2026)

I finished 8th with 34 points, level on points with the winner. I wrote up all 21 rounds, including why I [missed the crowd forecast](https://github.com/JoaquimSilva770/gsa-spark-2026/blob/main/notes/forecast.md) and how I [counted the ways to make £5](https://github.com/JoaquimSilva770/gsa-spark-2026/blob/main/notes/coins.md) after my first working solution timed out.

## [UK Investment Competition](https://github.com/JoaquimSilva770/biotech-catalyst-event-research)

I worked on the Healthcare and Industrials strategy for the winning team in the 2025 national competition. I rebuilt the biotech part of our Excel analysis in Python. Three of the twelve companies that received FDA approval underperformed the S&P 500 over the event window.

The [Cytokinetics case](https://github.com/JoaquimSilva770/biotech-catalyst-event-research/blob/main/notebooks/02_probability_gap_case_study.ipynb) shows how our assumptions about the upside and downside affected the approval probability implied by the share price.

## Tools

Python, pandas, NumPy, Matplotlib, Jupyter, SQLite, pytest, Ruff, Git, GitHub, Excel and PowerPoint.
