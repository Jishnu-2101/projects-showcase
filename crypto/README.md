# Crypto Simulator

[Project page](https://jishnu-portfolio-21.vercel.app/work/crypto.html)

C++ · STL · CSV

A command-line crypto exchange simulator. It reads over a million historical order book entries, shows candlestick statistics and lets each user trade from their own wallet.

## How to use

Run the program, choose Register, then sign in with the generated username. From the main menu, enter 7 for candlestick stats and type a product such as ETH/USDT. Enter 8 to deposit, withdraw or view recent transactions, 9 to run a trading simulation and 10 to quit.

Terminal app written in C++.

## Architecture

An order book class loads the CSV data and groups orders by product and time period to calculate opening, high, low and closing prices for yearly, monthly and daily candles. Users register with validated names, emails and passwords, and passwords are saved as hashes rather than plain text. Wallets record deposits, withdrawals and trades in a transactions file, so balances and history carry over between sessions. A simulation mode places five asks and five bids for every product.

```mermaid
flowchart LR
  A["CSV data: 1M+ order book rows"] --> B["OrderBook: Candlesticks and orders"] --> C["Wallet and users: Saved between sessions"]
```

## Screenshots

![Main menu and ETH/USDT candlestick stats](crypto1.webp)

![Trading simulation and a USDT deposit](crypto2.webp)
