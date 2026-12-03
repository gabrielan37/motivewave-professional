<h1 align="center">Motivewave Professional - Multi-Asset Technical Analysis for Windows 10/11</h1>

<p align="center"><i>Motivewave Professional is a charting and market analysis application that brings advanced technical studies, automated screening and strategy testing into a single Windows desktop workspace. It is aimed at active traders and market analysts who need more than a basic chart viewer but do not want to build their own tooling from scratch.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1f6feb?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Motivewave Professional on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://gabrielan37.github.io/motivewave-professional/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Motivewave Professional

Motivewave Professional is a technical analysis platform developed by MotiveWave Software for discretionary and systematic traders working across stocks, futures, forex, crypto and options. What separates it from general charting tools is the depth of its built-in study library: Elliott wave counting, harmonic pattern detection and Fibonacci-based projections ship as native modules rather than third-party add-ons. It also functions as a scanning and backtesting environment, so the same workspace used to study a chart can be used to test a rule set against historical bars.

The program was built for traders who keep several monitors and several data feeds open at once, and it handles the file types that come with that workflow: workspace layouts, chart templates, custom study scripts, strategy definitions and historical price exports. On a Windows machine it typically sits alongside a broker trading terminal and a market data service, pulling quotes from one and sending orders or signals back through the other. Charts and layouts are saved locally, so a configured workspace reopens exactly as it was left.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB or more |
| GPU or network | Any DirectX-capable display adapter | Dedicated GPU with a stable broadband connection |
| Storage | 500 MB free space | SSD with 2 GB free space for chart history and workspaces |
| Data feed | Manual CSV import | Live subscription feed through a supported broker or data provider |

## What It Does

* Draws multi-asset price charts with candlestick, bar, line and footprint styles on time, tick and volume-based intervals.
* Counts Elliott wave structures and labels impulse and corrective sequences directly on the chart.
* Detects harmonic patterns such as Gartley, Bat and butterfly formations and highlights completed and forming setups.
* Scans a watchlist or a full instrument universe against user-defined conditions and returns matching symbols.
* Backtests a custom or built-in strategy against historical data and reports trade lists, equity curves and drawdown figures.
* Overlays Fibonacci retracements, projections and time zones on any chart, with adjustable anchor points.
* Saves and restores workspace layouts, chart templates and study sets across multiple monitors.

## Why It's Useful

Anyone who has tried to count Elliott waves by hand on a busy chart knows how much time goes into relabeling after a single pivot changes. Having the counts tracked by a study that updates with new bars means an analysis stays current instead of being redone from scratch every session. The same applies to harmonic patterns, where a scanner can watch dozens of symbols and only surface the ones that have reached a completion zone.

Testing an idea is the other half of the problem. A trader who wants to know whether a particular Fibonacci confluence actually held up over the last five years would otherwise need to build a spreadsheet, export bars and write formulas by hand. Motivewave Professional lets that same rule be expressed, run against history and reviewed as a trade report, without ever leaving the chart window.

A third situation is simply organization. Long-term analysts accumulate layouts, templates and study presets over months, and losing that setup when a machine is replaced is a real cost. Because workspaces are stored as files on disk, they can be backed up, copied to another PC and reopened with all panels and symbol links intact.

## Getting Started

1. Download the Windows installer from the MotiveWave site, run it, and accept the default install location so future updates find the application.
2. Launch Motivewave Professional and create a new workspace when prompted, or choose File > New Workspace from the menu.
3. Open File > Preferences and set your data source, either a broker connection or CSV import folder, so charts have something to load.
4. Type a symbol into the chart window's symbol box and press Enter to load the first chart.
5. Right-click the chart and choose Add Study to attach an Elliott wave or harmonic pattern study and confirm it draws on the bars.
6. Save the workspace with File > Save Workspace so the layout and studies reopen next time.

## Common Tasks

**Set up a harmonic pattern scan.** Open the Scanner window, add the symbols you want to watch, and attach the harmonic pattern study as the scan condition. Set the pattern family and tolerance, then run the scan to see which symbols are near completion.

**Backtest a strategy.** Open Strategy > New Strategy, choose a built-in template or write your own rule set, and set the date range and starting capital. Run the backtest and review the trade list and equity curve in the results panel.

**Compare two symbols side by side.** Split the workspace into two chart panels, load a different symbol in each, and link them with the same interval so both scroll together. Drawings and studies can then be applied to either panel independently.

**Import historical bars from CSV.** Choose File > Import Data, point it at a CSV with date, open, high, low, close and volume columns, and map the columns in the import dialog. The data appears as a new symbol you can chart and study like any feed.

## FAQ

### Does Motivewave Professional support crypto and forex alongside stocks?

Yes. The platform is multi-asset by design, so crypto pairs, forex, futures, stocks and options can be charted and scanned in the same workspace, provided a data source for each is configured.

### Can I write my own studies instead of using the built-in ones?

Yes. Custom studies and strategies can be written in the built-in scripting environment, and user studies appear in the same Add Study menu as the bundled indicators.

### What data feeds work with the platform?

Supported connections include several broker APIs and market data vendors, and offline CSV import is available for instruments with no live feed. The exact list is maintained on the MotiveWave site and changes with releases.

### Can I move my workspace to another PC?

Yes. Workspaces, templates and study files are stored on disk, so copying the Motivewave data folder to a second machine and pointing the application at it restores the setup, including chart layouts and linked panels.

## Notes

Motivewave Professional is a commercial product of MotiveWave Software. Windows is a trademark of Microsoft Corporation. Feature availability and data feed support vary by edition and release, so consult the vendor documentation for the version you install.