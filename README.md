
<!--
**Abiodun1Omoogun/Abiodun1Omoogun** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

- 
-->
    

Hi there 👋 My name is Emmalex
=================================

![Profile Views](https://komarev.com/ghpvc/?username=Abiodun1Omoogun&color=blue&style=flat-square)


## Market Data Pipeline & Backtesting Engine

A Python-based quantitative research system for cryptocurrency markets, combining historical market data ingestion, point-in-time asset selection, systematic strategy evaluation, risk analysis and automated research reporting.

The system is designed to evaluate trading hypotheses using reproducible research workflows, out-of-sample validation and explicit risk constraints rather than relying on historical returns alone.

Project Overview

The research pipeline integrates market and fundamental data across cryptocurrency assets, evaluates systematic trading strategies and produces scheduled research briefings.

Research coverage

* 7 years of historical daily market data.
* 33 market assets sourced from Coin Metrics.
* Fundamental data covering approximately 150 tokens from DefiLlama, CoinMarketCap and Tokenomist.
* 38 trading strategies evaluated.
* 3 strategies passed the project’s out-of-sample evaluation criteria.

System Architecture

External Data Sources
    |
    v
Data Ingestion
    |
    v
Data Normalisation & Validation
    |
    v
Point-in-Time Asset Universe
    |
    v
Feature & Signal Generation
    |
    v
Strategy Evaluation
    |
    v
Walk-Forward Backtesting
    |
    v
Risk Analysis & Position Sizing
    |
    v
Strategy Selection
    |
    v
Automated Research Reports

1. Market Data Ingestion

The pipeline collects historical market data and fundamental metrics from multiple sources.

Data source	Research purpose
Coin Metrics	Historical market data
DefiLlama	DeFi fundamentals and protocol metrics
CoinMarketCap	Asset and market information
Tokenomist	Token supply and unlock information

The ingestion workflow consolidates data into a consistent research dataset for downstream strategy evaluation.

2. Point-in-Time Asset Universe

The research universe incorporates historical and delisted assets rather than relying exclusively on currently listed tokens.

This helps reduce survivorship bias, where a backtest can appear more profitable because unsuccessful or delisted assets have disappeared from the dataset.

Historical availability is also considered when constructing the research universe to reduce look-ahead bias.

3. Strategy Evaluation & Backtesting

The backtesting engine evaluates systematic trading strategies using:

* Walk-forward validation.
* Transaction-cost modelling.
* Risk-based position sizing.
* Historical signal evaluation.
* Out-of-sample performance assessment.

A total of 38 strategies were evaluated. Three passed the out-of-sample selection criteria and were retained for further research.

The objective is to assess whether a strategy remains robust outside the data used to develop or select it.

4. Risk Management

The research configuration uses a paper-trading framework with:

Parameter	Configuration
Initial research capital	$10,000
Risk per position	1%
Holding period	2–10 days
Trading universe	Top 20 eligible assets, including BTC and ETH
Strategy direction	Long-only spot
Small-cap assets	Below $100M market capitalisation; research-only

Position sizing is based on defined risk constraints rather than allocating an equal amount of capital to every signal.

Monte Carlo analysis is also included in the strategy evaluation process to examine the sensitivity of outcomes to different sequences of returns.

5. Automated Research Workflows

Claude-powered research workflows support scheduled daily and weekly analysis.

Daily workflow

* Screen candidate tokens using predefined eligibility criteria.
* Apply rule-based rejection filters.
* Shortlist up to 20 candidates for further analysis.
* Run data-quality checks.
* Produce a morning research briefing.

Weekly workflow

* Review retained strategy performance.
* Monitor performance deterioration and potential strategy decay.
* Summarise research findings.
* Produce a weekly performance briefing.

The workflow maintains a persistent research log containing run history, strategy status and performance observations.

6. Strategy Selection

The strategy evaluation process uses a multi-factor scoring framework, incorporating performance, risk and robustness considerations.

The research framework includes a 25-point evaluation scorecard and Monte Carlo analysis.

Strategies are not retained solely because of strong historical returns. Out-of-sample performance and risk characteristics are considered before selection.

7. Reproducibility & Engineering

The project is organised around repeatable data ingestion, configurable research parameters and separate stages for data validation, strategy evaluation, risk analysis and reporting.

The repository is intended to make the research process auditable, allowing individual stages and strategy assumptions to be inspected independently.

Technology

* Python
* pandas
* REST APIs
* Claude agents
* Quantitative research and backtesting
* Statistical and risk analysis

Disclaimer

This repository documents a quantitative research and paper-trading system. Historical backtest performance does not guarantee future results. The project is not presented as a live investment service or a guarantee of trading profitability.
