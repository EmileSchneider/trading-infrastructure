# Trading Infrastructure

My personal retail trading infrastructure to help me research trades, run my strategies, spend less time,

## Executive Summary
Trading activities. They include 
- a fully automated long/short volatility targeted trend-following system on crypto perpetual futures trading on Hyperliquid
- a long/short mid-frequency equity global macro portfolio management system with discretionary execution via Interactive Brokers
- buy-and-hold deep value investments in equities

The unified infrastructure will help me manage risk and capital allocation across all three strategies.

This repo's role is to be the architecture hub linking out to individual component repos.

![Global Macro Dashboard in Excel pulling data form MS SQL Server Views](global_macro_dashboard_v1.PNG)

## Architecture
MS SQL Server as the primary data store
Excel as the Dashboard and data exploration tool
C#/F#/Python for algorithms and data analysis with a preference for F#

All running on my home server, deployed with Nix, managed by systemd.



```mermaid
flowchart LR
    subgraph Sources["Data Sources"]
        YF["Yahoo Finance"]
        FRED["FRED Macro Data"]
        HL_DATA["Hyperliquid Market Data"]
        FUND["Fundamentals / IBKR"]
    end

    subgraph Ingestion["Ingestion (NixOS + systemd)"]
        DG["DataGatherer (Daily ETL)"]
        HL_ING["Perp / Funding Ingestion"]
    end

    subgraph Storage["Storage & Semantic Layer (MS SQL Server)"]
        DB[("MarketData.Database (SSDT Schema-as-Code)")]
        VIEWS["Analytical SQL Views"]
    end

    subgraph Analytics["Research & Portfolio UI"]
        EXCEL_RET["Excel: Return Distributions"]
        EXCEL_MACRO["Excel: Global Macro Dashboard"]
    end

    subgraph Execution["Execution"]
        TF_ENGINE["Trend-Following Engine (F# / Carver)"]
        HL_EXEC["Hyperliquid (Automated)"]
        IBKR_EXEC["Interactive Brokers (Manual)"]
    end

    %% Live flows (solid)
    YF --> DG
    FRED --> DG
    DG -->|daily sync| DB
    DB --> VIEWS
    VIEWS --> EXCEL_RET
    VIEWS --> EXCEL_MACRO

    %% Planned flows (dashed)
    HL_DATA -.-> HL_ING
    FUND -.-> DG
    HL_ING -.-> DB
    VIEWS -.-> TF_ENGINE
    TF_ENGINE -.->|orders & risk| HL_EXEC
    EXCEL_MACRO -.->|trade ideas| IBKR_EXEC
```

*Solid arrows = live; dashed arrows = planned.*

## Current State 
### Components
| Component | Repo | Stack | Status |
|---|---|---|---|
| DataGatherer | https://github.com/EmileSchneider/data-infrastructure | Python, Powershell, NixOS | LIVE | 
| MarketData.Database | https://github.com/EmileSchneider/database-infra | TSQL, MS SQL Server | LIVE |
| Dashboards | -- | Excel | Live |
| TF Strategy | -- | F#, MS SQL, Excel | WIP |

### Data & Ops Snapshot 
| SeriesCode | Category | LeadLag | Source |
| :--- | :--- | :--- | :--- |
| `US_CCSA` | Labor | Coincident | FRED |
| `US_CPI` | Inflation | Coincident | FRED |
| `US_DGORDER` | Activity | Coincident | FRED |
| `US_HY_OAS` | Credit | Leading | FRED |
| `US_ICSA` | Labor | Coincident | FRED |
| `US_IG_OAS` | Credit | Leading | FRED |
| `US_INDPRO` | Activity | Coincident | FRED |
| `US_M2` | Liquidity | Leading | FRED |
| `US_NFP` | Labor | Coincident | FRED |
| `US_PERMITS` | Survey | Leading | FRED |
| `US_PPI` | Inflation | Coincident | FRED |
| `US_REAL_10Y` | Rates | Leading | FRED |
| `US_REAL_GDP` | GDP | Lagging | FRED |
| `US_T10Y2Y` | Rates | Leading | FRED |
| `US_T10Y3M` | Rates | Leading | FRED |
| `US_UMCSENT` | Survey | Leading | FRED |
| `US_UNRATE` | Labor | Coincident | FRED |
| `US_USD_BROAD` | FX | Leading | FRED |

| Instrument | Asset Class |
| :--- | :--- |
| ASX 200 (Australia) | Index |
| Sensex (India) | Index |
| Bovespa (Brazil) | Index |
| Dow Jones Industrial Average | Index |
| CAC 40 (France) | Index |
| FTSE 100 (UK) | Index |
| DAX (Germany) | Index |
| S&P 500 | Index |
| Hang Seng (Hong Kong) | Index |
| KOSPI (South Korea) | Index |
| IPC MEXICO | Index |
| Euronext 100 Index | Index |
| Nikkei 225 (Japan) | Index |
| Nasdaq 100 | Index |
| Russell 2000 | Index |
| SMI (Switzerland) | Index |
| STI Index | Index |
| Euro Stoxx 50 | Index |
| CBOE Volatility Index | Index |
| CSI 300 (China) | Index |
| AUD/USD | FX |
| Bitcoin | Crypto |
| Brent Crude Oil | Future |
| WTI Crude Oil | Future |
| Invesco DB Commodity Index | ETF |
| US Dollar Index (DXY) | FX |
| Ethereum | Crypto |
| EUR/USD | FX |
| GBP/USD | FX |
| Gold | Future |
| Copper | Future |
| High Yield Corporate Bond ETF | ETF |
| Investment Grade Corp Bond ETF | ETF |
| Natural Gas | Future |
| Global Metals & Mining ETF | ETF |
| Platinum | Future |
| Silver | Future |
| 20+ Year Treasury Bond ETF | ETF |
| USD/CHF | FX |
| USD/CNY | FX |
| USD/JPY | FX |
| Corn | Future |
| Soybeans | Future |
| Wheat | Future |
## Roadmap

## Design Decisions
