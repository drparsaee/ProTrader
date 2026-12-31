<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dark.png">
    <img src="assets/light.png" width="98" alt="ProTrader">
  </picture>
</p>
<h1 align="center">ProTrader</h1>
<p align="center"><strong>Risk &amp; Execution Infrastructure for Human and AI Traders</strong></p>
<p align="center">MetaTrader 5 · Panel 1.6.0 · Five-day trial for eligible accounts</p>
<p align="center">
  <a href="https://github.com/drparsaee/ProTrader/releases/download/v1.6.0/ProTrader.Panel.ex5"><img src="https://img.shields.io/badge/Download-EX5-1769C2?style=for-the-badge" alt="Download EX5"></a>
  <a href="https://t.me/ProTraderPanelBot?start=repo_buy"><img src="https://img.shields.io/badge/Buy_License-007B69?style=for-the-badge" alt="Buy license"></a>
  <a href="#affiliate-program"><img src="https://img.shields.io/badge/Affiliate-304560?style=for-the-badge" alt="Affiliate"></a>
  <a href="https://t.me/ProTraderPanelBot?start=repo_demo"><img src="https://img.shields.io/badge/Watch_Demo-304560?style=for-the-badge" alt="Watch demo"></a>
</p>

[Product site](https://drparsaee.github.io/ProTrader/) · [English](docs/en.md) · [Español](docs/es.md) · [العربية](docs/ar.md) · [Português](docs/pt.md)

## Plan and manage trades in MT5

Preview the estimated loss at your stop, size the order and review account rules before submitting a trade. The current panel is trader-operated. AI agent integration is a proposal in the [technical whitepaper](docs/whitepaper.md).

| Tool | What you can do |
| --- | --- |
| Order entry | Set a fixed lot size, cash risk or percentage risk. Preview the stop and target on the chart. |
| Guard | Review daily loss limits and account rules. Apply optional portfolio and correlation limits to new entries. |
| Trade management | Edit pending orders and choose a trailing method for each position. |
| News and charts | Filter calendar events and inspect multiple timeframes alongside the chart. |

## Watch demo

[Watch the product tour on Telegram](https://t.me/ProTraderPanelBot?start=repo_demo) to see the panel in MetaTrader 5.

## Install the panel

1. Use desktop MT5 on Windows or macOS. Download **ProTrader.Panel.ex5** through [the official Telegram bot](https://t.me/ProTraderPanelBot) → **Download**, or use the [direct EX5](https://github.com/drparsaee/ProTrader/releases/download/v1.6.0/ProTrader.Panel.ex5) from [Release 1.6.0](https://github.com/drparsaee/ProTrader/releases/tag/v1.6.0). The source archives contain documentation and brand assets only.
2. In your actual MT5 terminal, open **File → Open Data Folder**. Save the EX5 in **MQL5/Experts** as **ProTrader Panel.ex5**. Refresh **Expert Advisors** in Navigator (or restart MT5). For the macOS Finder fallback and exact path, see the [English installation guide](docs/en.md#macos-finder-fallback).
3. Attach the panel to a chart on a connected, separate empty demo account, with **Algo Trading OFF** while exploring. Select **Start 5-Day Free Trial** inside the panel if offered. The trial is once per eligible MT5 account and requires no open positions or pending orders; retries preserve its original expiry. Never close live positions merely to activate.
4. If prompted for WebRequest, open **Tools → Options → Expert Advisors**, enable **Allow WebRequest for listed URL**, add exactly `https://protrader-runtime-pages-dec20.pages.dev`, click **OK**, then use **Retry / Check Activation** in the panel. Algo Trading permission is not required for activation. See the [English installation guide](docs/en.md) for troubleshooting, or [get a license on Telegram](https://t.me/ProTraderPanelBot?start=repo_buy).

Test your settings on a demo account. Estimated losses can differ from actual fills.

## Affiliate Program

**[Become an Affiliate on Telegram](https://t.me/ProTraderPanelBot?start=repo_partner)**

Open **My Account → Affiliate** to copy your personal invite link or code. The same dashboard shows your referrals and earned rewards.

| Qualifying referral number this month | Commission on eligible sales |
| --- | ---: |
| 1–20 | 20% |
| 21–100 | 30% |
| 101 onward | 40% |

For example, referral 20 earns you 20% and referral 21 earns you 30%. Higher rates apply only to new referrals. Earlier rewards stay unchanged.

- **Eligible orders.** Earn commission on each referral’s first two qualifying orders after code registration. Earlier purchases do not count.
- **Buyer bonus.** The first qualifying purchase includes 10 extra days per month purchased. A three-month purchase adds 30 days.
- **Reward review.** Eligible rewards are reviewed every five days. Payment timing may vary. Confirm payout arrangements with ProTrader support through Telegram.

## Documentation

[Technical whitepaper](docs/whitepaper.md) · [PDF edition](ProTrader-Whitepaper.pdf) · [Release notes](https://github.com/drparsaee/ProTrader/releases/tag/v1.6.0)


[Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Terms](LICENSE.md) · [Discussions](https://github.com/drparsaee/ProTrader/discussions) · [Report a bug](https://github.com/drparsaee/ProTrader/issues/new/choose)

[Get the EX5 on Telegram](https://t.me/ProTraderPanelBot?start=repo_file) · Tagged bot links record the first source for delivery, license and purchase reporting.
