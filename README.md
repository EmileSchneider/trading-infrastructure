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
Macro Indicators - 17 
Crypto - 2 
ETF - 5 
Futures - 10
FX - 7

## Roadmap

## Design Decisions
