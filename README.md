[Gmgn Wallet Activity Scraper](https://apify.com/muhammetakkurtt/gmgn-wallet-activity-scraper?fpr=data)

![GMGN Wallet Activity Scanner](https://images.apifyusercontent.com/hFMUBsBiZlbfIbm6RlxM6h2U5uljKXic5bH4SP6Imwc/w:1800/cb:1/aHR0cHM6Ly9pLnBvc3RpbWcuY2MvME5GUThINzQvZ21nbi1iYW5uZXIucG5n.webp)

# GMGN Wallet Activity Scraper

GMGN Wallet Activity Scraper is a powerful web scraping tool developed for the Apify platform. This tool automatically extracts, analyzes, and allows you to monitor wallet activities from crypto wallets on the [GMGN.ai](https://gmgn.ai/) platform. Operating across different blockchain networks (Ethereum, BSC, Base, Solana, Tron, and Monad), this tool collects information about trading activities including buy, sell, transfers, and liquidity operations in a specific wallet.

## Why Should You Use GMGN Wallet Activity Scraper?

GMGN Wallet Activity Scraper saves you hours by automating manual data collection processes and provides you with access to the most up-to-date wallet activity data. This tool offers you the following advantages:

- **Time Saving**: Saves you hours by automating manual data collection processes
- **Comprehensive Data**: Complete data set including transaction details, prices, amounts, and gas fees
- **Multi-Blockchain Support**: Works on Ethereum, BSC, Base, Solana, Tron, and Monad networks
- **Customizable Data Collection**: Ability to filter by activity types and specific tokens

## Features

- Extracts all wallet activities from crypto wallets on GMGN.ai
- Can filter activities by type with different selection methods for different chains:

- **Standard chains** (Ethereum, BSC, Base, Tron, Monad): Multiple selection (buy, sell, transferIn, transferOut, add, remove, burn)
- **Solana**: Single group selection (Trading, Transfers, or Liquidity & Burn)
- Can filter activities for specific tokens
- Can scrape multiple wallet addresses at once
- Stores collected data in Apify data storage and allows you to export it in various formats (JSON, CSV, Excel)

## Use Cases

- **Activity Tracking**: Track trading activities across multiple wallets
- **Trading Analysis**: Analyze buy/sell patterns and trading behavior
- **Transaction Monitoring**: Monitor specific token transactions and movements
- **Data Science Projects**: Create comprehensive datasets for crypto trading analysis
- **Trading Strategies**: Collect real-time activity data for your algorithm-based trading strategies

## Usage

1. Run this actor in the Apify console.
2. Provide the necessary inputs:

- **walletAddresses**: Wallet addresses to scan (you can enter multiple addresses)
- **chain**: Blockchain network to scan (eth, bsc, base, sol, tron, monad)
- **standardActivityTypes**: Types of activities to scrape for standard chains (buy, sell, transferIn, transferOut, add, remove, burn)
- **solanaActivityTypes**: Activity group for Solana (trading, transfers, or liquidity)
- **limit**: Number of activities to scrape for each wallet
- **token**: Optional token address to filter activities for a specific token

### Example Input

**For Standard Chains (Ethereum, BSC, Base, Tron, Monad):**

```
{
  "walletAddresses": ["0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"],
  "chain": "eth",
  "standardActivityTypes": ["buy", "sell"],
  "limit": 50,
  "token": "0x864cb5194722d5a1596f4be8b899916d30dad8d8"
}
```

**For Solana:**

```
{
  "walletAddresses": ["8a3rUE9ArYhRJdubwerxRFSN8A1GRPyXCzya6DGUKT2m"],
  "chain": "sol",
  "solanaActivityTypes": "trading",
  "limit": 50,
  "token": "2zMMhcVQEXDtdE6vsFS7S7D5oUodfJHE8vd1gnBouauv"
}
```

## Output

The collected data is saved to the Apify dataset. The output data includes the following fields:

- `wallet`: Wallet address
- `chain`: Blockchain network
- `tx_hash`: Transaction hash
- `timestamp`: Activity timestamp
- `event_type`: Type of activity (buy, sell, transferIn, transferOut, add, remove, burn - Solana only)
- `token.address`: Token address
- `token.symbol`: Token symbol
- `token.logo`: Token logo URL
- `token.total_supply`: Token total supply
- `token_amount`: Amount of tokens involved in the activity
- `quote_amount`: Quote amount
- `cost_usd`: USD cost of the activity
- `buy_cost_usd`: USD cost when buying
- `price_usd`: Token price in USD
- `price`: Token price
- `is_open_or_close`: Whether this opens or closes a position
- `quote_token.token_address`: Quote token address
- `quote_token.name`: Quote token name
- `quote_token.symbol`: Quote token symbol
- `quote_token.decimals`: Quote token decimals
- `quote_token.logo`: Quote token logo
- `quote_address`: Quote address
- `from_address`: Source address
- `to_address`: Destination address
- `gas_native`: Gas fee in native token (Solana)
- `gas_usd`: Gas fee in USD (Solana)
- `gas`: Gas fee (Other chains)
- `dex_native`: DEX fee in native token
- `dex_usd`: DEX fee in USD
- `priority_fee`: Priority fee
- `tip_fee`: Tip fee
- `launchpad`: Launchpad name
- `launchpad_platform`: Launchpad platform

## Example Output

```
{
  "wallet": "BTE7ByMLfboYRY63kszkGB5PkoRNNuqcgZmFXaEvjdq",
  "chain": "sol",
  "tx_hash": "3vZkRrQn7v7MSNewQj5uMEhqHTfNi6AegoA4aweWzp8yaiALM51Y1vcp3wcnT4x64N5M55Ks1vpGzF7Y7yafdnAF",
  "timestamp": 1773324712,
  "event_type": "sell",
  "token": {
      "address": "8uwkAnjSsavdCZY3b6iutYmnRPU3r1eEpejQeAu8pump",
      "symbol": "Legoify",
      "logo": "https://gmgn.ai/external-res/80b07bad5a5c8e1b33099c19a5a3e816_v2.webp",
      "total_supply": "1000000000"
  },
  "token_amount": "47947159.859651",
  "quote_amount": "1.960454006",
  "cost_usd": "170.93198478314",
  "buy_cost_usd": "156.76266673665",
  "price_usd": "0.000003565007508694",
  "price": "0.0000000408878026",
  "is_open_or_close": 1,
  "quote_token": {
      "token_address": "So11111111111111111111111111111111111111112",
      "name": "Solana",
      "symbol": "SOL",
      "decimals": 9,
      "logo": "https://gmgn.ai/external-res/6e2204e89a7b3704476a44f3ffccde58_v2.webp"
  },
  "quote_address": "So11111111111111111111111111111111111111112",
  "from_address": "",
  "to_address": "",
  "gas_native": "0.000115",
  "gas_usd": "0.01002685",
  "dex_native": "0.018624314",
  "dex_usd": "1.62385393766",
  "priority_fee": "0.00001",
  "tip_fee": "0.0001",
  "launchpad": "pump",
  "launchpad_platform": "Pump.fun"
}
```

This example output shows the structured data of a single wallet activity. The actual output will be a list of similar objects for all processed activities.

## Notes

- The collected data is stored in Apify's default data store.