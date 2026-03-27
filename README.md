# VecAlpha - Quantitative Sentiment & Strategy Analyzer

## Project Overview
VecAlpha is an open-source research tool designed to analyze quantitative trading discussions and strategy trends within specialized financial communities on Reddit. By leveraging natural language processing (NLP), the project aims to bridge the gap between social sentiment and algorithmic trading methodologies.

## Core Features
* **Contextual Analysis:** Extracting specific mentions of trading indicators, backtesting results, and asset classes from subreddits like r/algotrading and r/QuantitativeFinance.
* **Strategy Trend Mapping:** Identifying the rise and fall of specific quantitative approaches (e.g., Mean Reversion, Momentum, or LLM-based trading) over time.
* **Data Visualization:** Generating insights on community sentiment regarding market volatility and systematic trading risks.

## Technical Architecture
Since the project requires high-performance data processing and integration with external vector databases for semantic search, it is built outside the Reddit Devvit sandbox.
* **Backend:** Python 3.10+
* **NLP Engine:** Sentence-Transformers / PyTorch
* **Data Storage:** External PostgreSQL with pgvector

## Intended Use
This tool is strictly for academic and personal research purposes. It adheres to Reddit's API terms of service by focusing on public metadata and providing value back to the community through shared insights.
