<div align="center">

# 🪙 Precious & Base Metals Historical Dataset
### Safe Havens, Industrial Demand Proxies & Global Macro-Health Indicators

[![Kaggle](https://img.shields.io/badge/Platform-Kaggle-blue?logo=kaggle)]()
[![Files](https://img.shields.io/badge/Files-35_Metals-9b59b6)]()
[![Domain](https://img.shields.io/badge/Domain-Quantitative_Metallurgy-e67e22)]()
![Date](https://img.shields.io/badge/date-2026--07--04-blue)

*From Gold futures to industrial Copper—tracking the physical assets that drive wealth preservation and global manufacturing.*

</div>

## 📖 1. Executive Summary & Market Context
The metals market is fundamentally bifurcated into two distinct economic roles, and this dataset captures both with high fidelity:
1.  **Precious Metals (Gold, Silver, Platinum, Palladium):** Traded as zero-yield safe-haven assets, inflation hedges, and stores of value. Their price action is inversely correlated with real interest rates.
2.  **Base Metals (Copper, Aluminum, Zinc, Iron Ore):** Traded as industrial inputs. Their price action is a highly reliable leading indicator for global manufacturing PMI, infrastructure spending, and economic health (famously termed "Dr. Copper").

This dataset includes global futures contracts (COMEX/LME specifications) and specialized regional metrics (e.g., Silver 925 vs 999 purity). It is critical for constructing inflation-hedged portfolios, forecasting global GDP growth, and executing statistical arbitrage between highly correlated industrial alloys.

---

## 🗂️ 2. Dataset Architecture & Exhaustive File Inventory

The data is split across two directories to segregate the distinct financial logics of these metals:

### A. Precious Metals (`gold-global/`)
Focused on wealth preservation and jewelry/industrial demand for rare metals.
*   **Gold:** `us-metals-gold-contracts.json` (COMEX Futures), `us-metals-gold-kilo.json` (Kilo contracts), `gold_world_futures.json`
*   **Silver:** `us-metals-silver-contracts.json`
*   **Platinum Group Metals (PGMs):** `us-metals-palladium-contracts.json` (Highly sensitive to auto-catalyst demand), `us-metals-platinum-contracts.json`

### B. Base & Industrial Metals (`basemetal/`)
The backbone of global construction, electronics, and manufacturing.
*   **The "Dr. Copper" Complex:** `basemetal-copper.json`, `basemetal-london-copper.json`, `base-us-copper.json`, `copperp.json`
*   **Light Metals & Alloys:** `basemetal-aluminum.json`, `base-us-aluminum.json`
*   **Battery & Specialized Metals:** `basemetal-nickel.json` (Crucial for EV batteries), `basemetal-tin.json`, `base_global_tin.json`, `cobalt.json`
*   **Heavy Metals & Steel:** `basemetal-lead.json`, `basemetal-zinc.json`, `base-us-zinc.json`, `base-us-iron-ore.json`, `base-us-steel-coil.json`
*   **Nuclear & Specialty:** `base-us-uranium.json` (The new energy transition frontier)
*   **Regional Purity Specifications:** `silver.json`, `silver_999.json`, `silver_925.json`

---

## 🧬 3. Deep Data Schema & Ingestion Logic

Standardized JSON wrapper with OHLC and Change metrics. As with other datasets in this series, the `Change%` column utilizes HTML `<span>` tags to visually denote positive/negative days in the original source system, which must be sanitized for numerical analysis.

### 🛠️ Advanced Python Ingestion & Stat-Arb Prep
```python
import json
import pandas as pd
import re
import numpy as np

class MetalsIngestor:
    @staticmethod
    def load_and_engineer(filepath: str) -> pd.DataFrame:
        with open(filepath, 'r', encoding='utf-8') as f:
            raw = json.load(f)
            
        df = pd.DataFrame(raw['data'], columns=[
            'Open', 'Low', 'High', 'Close', 'Abs_Change', 'Pct_Change', 'Gregorian_Date', 'Jalali_Date'
        ])
        
        # Cleaning pipeline
        for col in ['Open', 'Low', 'High', 'Close', 'Abs_Change']:
            df[col] = pd.to_numeric(df[col].astype(str).str.replace(',', ''), errors='coerce')
            
        df['Pct_Change'] = pd.to_numeric(
            df['Pct_Change'].astype(str).str.replace(r'<[^>]+>', '', regex=True).str.replace('%', ''),
            errors='coerce'
        )
        df['Gregorian_Date'] = pd.to_datetime(df['Gregorian_Date'])
        
        # Quant Feature Engineering: True Range (for ATR calculation)
        df['Prev_Close'] = df['Close'].shift(1)
        df['True_Range'] = np.maximum(
            df['High'] - df['Low'],
            np.maximum(abs(df['High'] - df['Prev_Close']), abs(df['Low'] - df['Prev_Close']))
        )
        
        return df.set_index('Gregorian_Date')

# Example usage for calculating Gold/Silver ratio later:
# gold = MetalsIngestor.load_and_engineer('gold-global/us-metals-gold-contracts.json')
# silver = MetalsIngestor.load_and_engineer('gold-global/us-metals-silver-contracts.json')
```

---

## 🔬 4. Advanced Quantitative & Scientific Applications

### A. "Dr. Copper" as a Global GDP Proxy
Copper is so sensitive to economic infrastructure that it's called "Dr. Copper." You can use this dataset to build a **Vector Autoregression (VAR)** model using Copper prices, Iron Ore, and Steel Coil to forecast emerging market GDP growth or global Manufacturing PMI releases *before* the official data is published.

### B. Gold/Silver Ratio (GSR) Macro Signals
The ratio of Gold to Silver is a classic macroeconomic indicator. During economic expansions, Silver (industrial demand) outperforms Gold, dropping the ratio. During recessions, Gold (safe-haven) outperforms, spiking the ratio. You can calculate the rolling Z-score of the GSR to build a mean-reversion trading algorithm that switches between holding Gold futures and Silver futures.

### C. Cointegration & Pairs Trading (Industrial Metals)
Industrial metals like Zinc and Lead are often mined together and used in similar manufacturing processes, meaning their prices are highly cointegrated. You can apply the **Engle-Granger Two-Step Method** on `basemetal-zinc.json` and `basemetal-lead.json`. When the spread between these two assets deviates by more than 2 standard deviations from the mean, you can short the overperformer and long the underperformer, creating a market-neutral, delta-hedged portfolio.

---

## 📚 5. Rigorous Academic Citation

**BibTeX Format:**
```bibtex
@misc{amani_2024_metals,
  author       = {Mohammadreza Amani},
  title        = {Precious and Base Metals Historical Dataset},
  year         = {2024},
  publisher    = {Kaggle},
  url          = {https://www.kaggle.com/datasets/mohammadrezaamani/precious-base-metals-historical-dataset},
  note         = {Features LME/COMEX futures, industrial base metals, and PGMs.}
}
```
**APA Format:**
> Amani, M. (2024). *Precious and Base Metals Historical Dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/mohammadrezaamani/precious-base-metals-historical-dataset

**MLA Format:**
> Amani, Mohammadreza. "Precious and Base Metals Historical Dataset." *Kaggle*, 2024, www.kaggle.com/datasets/mohammadrezaamani/precious-base-metals-historical-dataset.

---

## 👤 6. Author & Contact
**Mohammadreza Amani**  
🔗 [GitHub Profile](https://github.com/MohammadrezaAmani)  
✉️ [more.amani@yahoo.com](mailto:more.amani@yahoo.com)

---

<div align="center">

**⚖️ Disclaimer:** *This dataset is provided for educational, research, and algorithmic backtesting purposes only. While every effort has been made to ensure data quality and consistency, no guarantee is made regarding its completeness or accuracy. This dataset does not constitute financial, investment, or trading advice.*

<br>

**🙏 Acknowledgements:** *The documentation for this project was prepared with the assistance of **Zhipu AI - GLM-4.7**. AI was used to improve the writing, structure, and readability of the documentation, while the dataset, data collection, processing, validation, and maintenance were carried out by the author.*

<br>

*If this dataset saves you hours of data collection or proves useful in your research or projects, please consider giving it an ⭐ on GitHub and an ⬆️ **Upvote** on Kaggle. Your support helps keep the dataset actively maintained and regularly updated.*

</div>
