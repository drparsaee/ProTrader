# Installation and first trade preview

[Release 1.6.0](https://github.com/drparsaee/ProTrader/releases/tag/v1.6.0) · [Direct EX5](https://github.com/drparsaee/ProTrader/releases/download/v1.6.0/ProTrader.Panel.ex5) · [Official Telegram bot](https://t.me/ProTraderPanelBot) · [▶ Demo](https://t.me/ProTraderPanelBot?start=tour)

## Install on desktop MT5

1. On Windows or macOS, download **ProTrader.Panel.ex5** from the official Telegram bot → **Download**, or use the direct EX5 link above. The ZIP and tar.gz archives contain documentation, not the panel. Use desktop MT5, not mobile MT5.
2. Open **File → Open Data Folder** in your actual MT5 terminal. Copy the EX5 into **MQL5/Experts** and save it as **ProTrader Panel.ex5**. The Windows data folder is terminal-specific.
3. Refresh **Expert Advisors** in Navigator (right-click → Refresh), or restart MT5 if the panel is still missing.

### macOS Finder fallback

If you cannot copy the EX5 using the MT5 data-folder window, open Finder → **Go → Go to Folder** and paste this default path for MetaQuotes’ Wine-based MT5 installation:

```text
~/Library/Application Support/net.metaquotes.wine.metatrader5/drive_c/Program Files/MetaTrader 5
```

Open **MQL5/Experts**, copy the EX5 there in Finder, then refresh **Expert Advisors** or restart MT5. The path may differ for broker-specific installations: **File → Open Data Folder** is authoritative. See [MetaQuotes' macOS installation guide](https://www.metatrader5.com/en/terminal/help/start_advanced/install_mac).

## Activate an eligible trial

- Connect a separate empty demo MT5 account and attach the panel to a chart via **Navigator → Expert Advisors**. Keep **Algo Trading OFF** while exploring; activation does not require permission to trade.
- Select **Start 5-Day Free Trial** inside the panel if offered. The trial is five days, once per eligible MT5 account, and requires a connected account with no open positions or pending orders. Retrying preserves its original expiry. Never close live positions merely to activate.
- If the panel requests WebRequest permission, use the steps below.

### Allow the exact WebRequest origin

1. In MT5, open **Tools → Options → Expert Advisors** and enable **Allow WebRequest for listed URL**.
2. Add only this exact trusted origin, then click **OK**:

```text
https://protrader-runtime-pages-dec20.pages.dev
```

3. Return to the panel and select **Retry / Check Activation**. Keep Algo Trading OFF and do not enable unrelated DLL permissions or broad domains.

If the account or network is unrecognized, check the MT5 connection and exact origin, then retry later if needed. If the trial has already been used or expired, use your own existing license in Activation or open the [official Telegram bot](https://t.me/ProTraderPanelBot). Use Support in the bot if offered; share your OS, version and a non-sensitive error category only. Never share passwords, seed phrases, activation codes, account details or unredacted logs/screenshots publicly. See [MetaQuotes' platform settings](https://www.metatrader5.com/en/terminal/help/startworking/settings) for the separate WebRequest and Algo Trading settings.

## How do I check risk?

In Guard → Sizing choose fixed lots, cash risk or percentage risk. Set a stop, preview the estimated loss and review daily limits before submitting. In Manage Positions select a trailing method for each position.

## Why is the panel missing?

Check the file extension, data folder and terminal instance. Restart MT5 and check Experts for errors. Never publish logs, activation codes or account details.

## Does Guard guarantee a loss limit?

No. Execution delays, gaps and slippage can increase losses. Confirm account rules independently.
