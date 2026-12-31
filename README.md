# Xingdu Cai — XQuant

Independent developer building high-performance charting workstations, Smart Money Concepts (SMC) engines, and chart-native execution tools for **MetaTrader 5**, **NinjaTrader 8**, and **cTrader 5.10+**.

10+ years of Java & C++ software engineering • 2+ years of quantitative trading • Active futures & CFD trader

---

## Products

| Product | Platform | Key Capabilities | Access |
| :--- | :--- | :--- | :--- |
| **XQuant Hub Ultra** | **NinjaTrader 8** | C# / .NET 4.8 / Direct2D workstation featuring 414 indicators (TA HUB), SCALP / SMC / HARM presets, Macro Calendar, Watchlist, Trade Ledger, and XQ PAD chart-native execution (three-line entry preview, draggable SL/TP, `[×]` cancel/flatten) | 15-day full Pro trial; free analysis tier forever; $89 3-month pass / $299 lifetime · [Latest Release](https://github.com/xingducai/XQuant-NT8-Workstation/releases) |
| **XQuant Hub Ultra** | **MetaTrader 5** | Full Zero-DLL workstation suite with integrated TrueRisk Order Pad, LEV / RISK pre-trade guards, structure-based SL/TP mapping, Auto Trade Manager, and local-first 1m MFE/MAE trade analytics | [MQL5 Market](https://www.mql5.com/en/market/product/216274) |
| **XQuant Indicator Hub** | **MetaTrader 5** | 60 FPS ARGB Canvas workspace with Dark/Light TradingView-style themes, SCALP / SMC / HARM presets, Canvas SMC, 10 Harmonic patterns, native economic calendar, vector measurement ruler, and 400+ lazy-loaded indicators (TA HUB) | **Free** · [MQL5 Market](https://www.mql5.com/en/market/product/214993) |
| **XQuant Suite** | **cTrader 5.10+** | Strict `AccessRights.None` sandbox workstation featuring sub-second (`~0.35s`) skeleton-first mount, framed main/sub-chart rendering, Watchlist switcher, TrueRisk OrderPad, and fault-tolerant `LocalStorage` persistence | [Product Hub & Docs](https://xingducai.github.io/) |

Additional MT5 market-structure, volatility, liquidity, and orderflow tools are published on my [MQL5 Market profile](https://www.mql5.com/en/users/g19866997794).

---

## Engineering Focus

* **Chart-Native Execution & Risk Clarity:** Pre-trade dollar risk, leverage cap readouts, and direct drag-and-drop SL/TP workflows built for active execution and Prop Firm compliance rather than post-hoc spreadsheets.
* **Performance & Stability First:** 60 FPS ARGB Canvas and O(1) lazy loading with native Zero-DLL implementations on MetaTrader 5; throttled Direct2D GPU rendering and high-frequency chart safeguards (1s / Tick / Volume / Range) on NinjaTrader 8; zero-stall `algohost` IPC architecture (`196s → 0.35s` mount) under `AccessRights.None` on cTrader 5.10+.
* **Fault-Tolerant Persistence & Transparent Releases:** Cross-platform account-isolated configuration with 3-tier anti-blank recovery across all three terminals. Every NinjaTrader 8 release ships with published SHA-256 checksums for verification and offline-signed licensing.

---

## Engineering Notes & Architecture Deep Dives

Full technical benchmarks, profiling breakdowns, and cross-platform architecture notes are published at **[xingducai.github.io/articles/](https://xingducai.github.io/articles/)**:

* **MT5 Workspace & Rendering:** [*How to Make MT5 Look Like TradingView Without Lag (All-in-One 60 FPS ARGB Canvas)*](https://xingducai.github.io/articles/mt5-tradingview-style-60fps-canvas.html)
* **cTrader 5.x Performance:** [*cTrader 5.x Plugin Performance Deep Dive: Cutting `algohost` Mount Time from 196s to 0.35s*](https://xingducai.github.io/articles/ctrader-5-algohost-ipc-performance-196s-to-035s.html)
* **cTrader Sandbox Storage:** [*cTrader `AccessRights.None` LocalStorage Pitfalls: Fixing `LocalStorageException` & Silent Config Loss*](https://xingducai.github.io/articles/ctrader-accessrights-none-localstorage-persistence-pitfalls.html)
* **Cross-Platform State:** [*Account-Isolated Config & 3-Tier Anti-Blank Recovery Across MT5, NinjaTrader 8, and cTrader*](https://xingducai.github.io/articles/multi-platform-account-config-isolation-3-tier-recovery.html)
* **Unified Quant Engine:** [*Inside XQuant's Unified Quant Architecture: 400+ Indicator Registry, Direct2D/Framed Rendering, TrueRisk & 1m MFE/MAE Audit*](https://xingducai.github.io/articles/xquant-unified-quant-architecture-ta-hub-truerisk-mfe-mae.html)

---

## Links & Support

* **Official Website & Engineering Notes:** [xingducai.github.io](https://xingducai.github.io/)
* **NinjaTrader 8 Downloads & Changelog:** [XQuant-NT8-Workstation Releases](https://github.com/xingducai/XQuant-NT8-Workstation/releases)
* **MQL5 Profile, Tools & Daily Market Analysis:** [mql5.com/en/users/g19866997794](https://www.mql5.com/en/users/g19866997794)
* **Support & Trial Extensions:** `g19866997794@gmail.com` (include your Machine Fingerprint if requesting a one-time +7 day NinjaTrader 8 trial extension)

---

*Risk Disclosure: Futures, forex, and leveraged CFD trading carry substantial risk and are not suitable for every investor. You may lose part, all, or more than your initial investment; trade only with risk capital. Software tools, screenshots, and market commentary provided by XQuant are for analytical and workflow-assistance purposes only and do not constitute financial or investment advice. Past performance is not indicative of future results. XQuant is an independent third-party brand and is not affiliated with, endorsed by, or sponsored by MetaQuotes Ltd., NinjaTrader Group, LLC, or Spotware Systems Ltd.*
