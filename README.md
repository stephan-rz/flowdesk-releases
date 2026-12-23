# FlowDesk releases

Installers and updates for **FlowDesk**: order-flow charts for crypto and MetaTrader 5, in a TradingView-style
desktop app. Read-only, local, free.

## Install

Download `FlowDesk_<version>_x64-setup.exe` from the [latest release](../../releases/latest) and run it
(Windows 10 or 11, 64-bit). The installer is not code-signed yet, so Windows may say "Windows protected your PC"
the first time: choose **More info**, then **Run anyway**.

FlowDesk updates itself. When a new version is out it asks, then installs it and restarts. It accepts only
updates signed with FlowDesk's release key.

For forex and CFDs, install MetaTrader 5 from your broker and log in once (tick *Save password*); FlowDesk finds
it by itself. Crypto charts work without it.

## What FlowDesk does and does not do

- It **reads** prices. It cannot place, change or close a trade, and it never asks for your MetaTrader 5
  password.
- It keeps your charts, drawings, watchlists and alerts on your computer, in `%LOCALAPPDATA%\FlowDesk`. No
  account, no telemetry.
- It fetches public market data from Binance, Bybit, OKX and Coinbase, and prices from your own MetaTrader 5.

FlowDesk is free software under the GNU GPL v3 or later; the source code will be published here later.
It is a charting tool, not financial advice; trading carries a high risk of loss. FlowDesk is not affiliated with
TradingView, MetaQuotes or any exchange, and is unrelated to Flowdesk SAS (flowdesk.co).
