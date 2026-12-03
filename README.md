<h1 align="center">Fibotrader Pro - Strategy Backtesting and Trading Simulator for Windows 10/11</h1>

<p align="center"><i>Fibotrader Pro is a desktop platform for building, testing, and simulating algorithmic trading strategies before any real money is involved. It is aimed at retail traders who want to validate an idea against historical data, and at quant developers who need a local workbench for iterating on strategy logic.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fibotrader Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://anand-simsek.github.io/fibotrader-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fibotrader Pro

Fibotrader Pro is an algorithmic trading workstation for Windows, published by Fibotrader, that combines a strategy backtester, a paper trading simulator, live market data feeds, and risk controls in a single desktop application. Unlike broker-supplied platforms that lock you into one execution venue, or bare charting tools that stop at visualization, it treats a strategy as a testable artifact: you write the rules, replay them over history, forward-test them against a simulated feed, and only then consider connecting a real account.

The program was built for people who work on a laptop or a single workstation rather than a server rack. It reads local historical price files and connects to streaming data providers, stores strategies and results in its own project folders, and sits alongside the tools a trader already runs: charting software for discretionary review, spreadsheets for record keeping, and a broker terminal for actual order entry. Nothing in the simulation path touches a live account unless you explicitly configure it to.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit), version 1903 or later | Windows 11 (64-bit), current release |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB or more |
| GPU or network | Stable 10 Mbps connection for live feeds | Wired broadband, 25 Mbps or faster |
| Storage | 500 MB for the application | 20 GB or more SSD space for price history |
| Data resolution | Daily bars only | Tick and one-minute bar history |

## What It Does

* Replays historical price data bar by bar to test a strategy's entry, exit, and sizing rules.
* Runs paper trading sessions against a simulated feed so strategies can be forward-tested without capital at risk.
* Streams real-time quotes from configured market data providers into the strategy engine and chart views.
* Enforces position limits, per-trade stop losses, and daily drawdown caps before any simulated order is accepted.
* Records every simulated fill, rejection, and risk intervention into a per-session trade log.
* Reports performance statistics such as win rate, average trade duration, drawdown, and equity curve for each completed run.
* Saves strategies, backtest configurations, and result sets as project files that can be reopened and compared later.

## Why It's Useful

Most strategy ideas fail for reasons that only show up when you actually run them over a long stretch of history. A rule that looks reasonable on a chart can trigger far more often than expected, or produce a handful of trades that dominate the entire result. Running the idea through a backtester turns that guesswork into a number, and it costs nothing but time.

Paper trading is the second filter. Between a backtest and a live account there is a gap where execution timing, missed fills, and signal timing all matter, and a simulated feed closes some of that gap. It also makes the risk controls concrete: you see a position get capped before you have money on the line, not after.

Keeping historical data, strategy files, and result logs on the local machine also matters for anyone who iterates seriously. You can rerun an old test months later with the same inputs, compare two versions of a strategy side by side, and keep a written record of what changed between them. That record is what separates an experiment from a habit.

## Getting Started

1. Run the Fibotrader Pro installer and complete setup, then launch the program from the Start menu.
2. Open Settings > Data and add your market data provider credentials, or point the Local History folder at a directory containing price files you already have.
3. Create a new project under File > New Project, then add a strategy using the Strategy Editor and save it.
4. Open the Backtest tab, choose a date range and instrument, and press Run to replay the strategy over historical data.
5. Review the trade log and performance summary, then switch to the Paper Trading tab and start a simulated session to confirm the strategy behaves as expected.

## Common Tasks

**Backtest a strategy over five years of daily bars.** Open your project, select the strategy in the Strategy Editor, and switch to the Backtest tab. Set the start and end dates, pick the instrument, and press Run. The results panel fills in with the equity curve and trade log when the replay finishes.

**Forward-test a strategy in paper mode.** Open the Paper Trading tab, select the same strategy, and press Start Session. Fibotrader Pro connects to the configured feed and processes incoming bars as if they were live, logging simulated fills without placing any real orders.

**Tighten risk limits before a session.** Open Settings > Risk and set the maximum position size, per-trade stop, and daily loss cap. The engine checks these limits on every simulated order and blocks anything that would breach them.

**Compare two versions of a strategy.** Duplicate a strategy in the Strategy Editor, change the rules, and run a backtest on each version with the same date range. Open the Results view to place the two equity curves side by side.

## FAQ

### Can I connect a real brokerage account to Fibotrader Pro?

Live account connectivity depends on the broker integrations included with your license and is configured under Settings > Connections. The simulation and backtesting features work entirely without a live connection, so you can evaluate the program first.

### What data formats can I import for backtesting?

Fibotrader Pro reads common historical price formats, including CSV files of daily and intraday bars, through the Local History folder setting. If your provider exports a different layout, check the import mapping options under Settings > Data.

### How much historical data do I need for a meaningful backtest?

A useful starting point is several years of daily bars, or a few months of intraday bars, so the strategy sees more than one market regime. Longer histories produce more reliable statistics but take longer to replay.

### Can I run a backtest without an internet connection?

Yes. Backtests against local price history run fully offline. An internet connection is only needed for live feeds and for downloading history from a provider.

## Notes

Fibotrader Pro is a product of Fibotrader. Windows is a trademark of Microsoft Corporation. Brokerage and market data provider names mentioned in the application are trademarks of their respective owners.