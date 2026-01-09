# Technical Indicators & Theoretically Optimal Strategy
CS 7646 — Machine Learning for Trading  
Georgia Institute of Technology

---

## Project Overview

This project explores two foundational components of algorithmic trading:

1. **Technical Indicators** used to generate trading signals  
2. A **Theoretically Optimal Strategy (TOS)** that defines the upper bound on achievable performance

The work establishes the analytical and experimental foundation required for later strategy-learning and reinforcement-learning projects.

---

## Learning Objectives

- Understand how technical indicators capture price behavior
- Analyze volatility, momentum, trend strength, and mean reversion
- Establish a performance upper bound using perfect foresight
- Prepare indicators for reuse in future strategy learners

This project is pivotal for later projects and the selected indicators are reused without modification.

---

## Technical Indicators Implemented

Five indicators were researched, implemented, and visualized using JPM stock data (2008–2009):

### Bollinger Band Percent (%B)
Measures where price lies relative to its volatility bands, identifying overbought and oversold conditions.

### Relative Strength Index (RSI)
A momentum oscillator that captures the speed and magnitude of recent price changes.

### Moving Average Convergence Divergence (MACD)
Tracks the relationship between short- and long-term trends using exponential moving averages.

### Momentum (10-day)
Measures the rate of change in price over a fixed window, capturing acceleration and deceleration.

### Commodity Channel Index (CCI)
Quantifies deviation from a statistical mean to detect cyclical overextensions.

Each indicator highlights a distinct market behavior and provides complementary insight when combined.

---

## Indicator Insights

- **BB%** captured volatility extremes and short-term reversals
- **RSI** reflected momentum shifts during market stress
- **MACD** confirmed trend direction and reversals
- **Momentum** highlighted rapid price acceleration
- **CCI** identified statistically extreme price deviations

Together, these indicators form a robust technical feature set for future trading strategies.

---

## Theoretically Optimal Strategy (TOS)

### Concept

The Theoretically Optimal Strategy assumes perfect foresight of next-day prices and executes trades to maximize returns.

It serves as a **performance upper bound**, not a realistic strategy.

### Trading Logic

- Long 1000 shares if tomorrow’s price increases
- Short 1000 shares if tomorrow’s price decreases
- No transaction costs or market impact

---

## Performance Summary (JPM, 2008–2009)

| Metric | Benchmark | TOS |
|------|----------|-----|
| Cumulative Return | 0.0123 | 5.7861 |
| Mean Daily Return | 0.000168 | 0.003817 |
| Std Dev Daily Return | 0.017004 | 0.0045
