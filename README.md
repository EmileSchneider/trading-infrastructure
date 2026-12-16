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
| Dashboards | -- | Excel | LIVE |
| TF Strategy | -- | F#, MS SQL, Excel | WIP |

### Data & Ops Snapshot 
<details>
    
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

#### Indices (20)

| Instrument | Source |
| :--- | :--- |
| ASX 200 (Australia) | Yahoo Finance |
| Sensex (India) | Yahoo Finance |
| Bovespa (Brazil) | Yahoo Finance |
| Dow Jones Industrial Average | Yahoo Finance |
| CAC 40 (France) | Yahoo Finance |
| FTSE 100 (UK) | Yahoo Finance |
| DAX (Germany) | Yahoo Finance |
| S&P 500 | Yahoo Finance |
| Hang Seng (Hong Kong) | Yahoo Finance |
| KOSPI (South Korea) | Yahoo Finance |
| IPC MEXICO | Yahoo Finance |
| Euronext 100 Index | Yahoo Finance |
| Nikkei 225 (Japan) | Yahoo Finance |
| Nasdaq 100 | Yahoo Finance |
| Russell 2000 | Yahoo Finance |
| SMI (Switzerland) | Yahoo Finance |
| STI Index | Yahoo Finance |
| Euro Stoxx 50 | Yahoo Finance |
| CBOE Volatility Index | Yahoo Finance |
| CSI 300 (China) | Yahoo Finance |

#### Futures (10)

| Instrument | Source |
| :--- | :--- |
| Brent Crude Oil | Yahoo Finance |
| WTI Crude Oil | Yahoo Finance |
| Gold | Yahoo Finance |
| Copper | Yahoo Finance |
| Natural Gas | Yahoo Finance |
| Platinum | Yahoo Finance |
| Silver | Yahoo Finance |
| Corn | Yahoo Finance |
| Soybeans | Yahoo Finance |
| Wheat | Yahoo Finance |

#### FX (7)

| Instrument | Source |
| :--- | :--- |
| AUD/USD | Yahoo Finance |
| US Dollar Index (DXY) | Yahoo Finance |
| EUR/USD | Yahoo Finance |
| GBP/USD | Yahoo Finance |
| USD/CHF | Yahoo Finance |
| USD/CNY | Yahoo Finance |
| USD/JPY | Yahoo Finance |

#### ETFs (5)

| Instrument | Source |
| :--- | :--- |
| Invesco DB Commodity Index | Yahoo Finance |
| High Yield Corporate Bond ETF | Yahoo Finance |
| Investment Grade Corp Bond ETF | Yahoo Finance |
| Global Metals & Mining ETF | Yahoo Finance |
| 20+ Year Treasury Bond ETF | Yahoo Finance |

#### Crypto (2)

| Instrument | Source |
| :--- | :--- |
| Bitcoin | Yahoo Finance |
| Ethereum | Yahoo Finance |
</details>

## Roadmap

### Phase 1 - Global Macro & Research Layer (In Progress)
- Finish Global Macro Dashboard (regime scoring / composite Leading vs Coincident view).
- Build F# library of Excel function for reusable quantitative analysis of data series
  - also ensures no drift between Excel and execution

### Phase 2 - Automated Crypto Perp Trend-Following (Hyperliquid) (Next)
#### Market & Carry Data
- Ingest Hyperliquid perpetual OLCHV, mark/index prices, and funding rates into MarketData.Database
#### Forecast Engine 
- Modular trading rules (standard trend rules like EWMAC/breakout, custom signals such as Bollinger Band Distances, adjusted momentum
- Forecast standardization (scaled to avg |forecast| = 10, capped at +- 20), and weighted combination with forecast diversification multiplier
### Volatility Targeting and Position Sizing
- EWMA volatility estimation per instrument
- Portfolio-level vol target, instrument weights + IDM, and position buffering to avoid churning fees on tiny forecast changes
### Execution, Risk Controls, and Reconciliation
- Target-position vs actual-position diffing
- hard pre-trade risk limits
- periodic reconciliation loop comparing local DB state against live HLP positions/fills + alerting on drift

### Phase 3 - Equity L/S & Deep Value tooling
- Fundamentals & earnings ingestions for screening
- Portfolio exposure, beta/sector breakdown 
## Design Decisions
