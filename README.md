# Agricultural Commodity Price Analysis: AGMARKNET APMC Mandi Data (2021 to 2025)

A data-driven analysis of wholesale prices, arrivals and market patterns across India's regulated agricultural markets (mandis).

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | Plotly | Jupyter Notebook

---

## Project Overview

This project cleans a very large AGMARKNET mandi dataset and then explores it to understand how crop prices and arrivals behave across crops, states, markets, seasons and years.

The work is split into two notebooks:

1. **Data cleaning:** turns the raw file into a clean 23-crop analysis dataset.
2. **Exploratory analysis:** answers 26 questions in a seven-part storyline, with charts, short interpretations and key takeaways.

## Aim

To clean and prepare the APMC dataset, then study price levels, price changes over time, seasonality, supply, regional differences and risk, so the findings can support better buying, storage and planning decisions.

## Dataset

- **Source:** [AGMARKNET](https://ckandev.indiadataportal.com/dataset/apmc-arrivals-and-prices/resource/a83bd1ad-ba46-41c7-9a80-c75537ce1172), Ministry of Agriculture & Farmers Welfare, Government of India
- **Raw file:** about 22.6 million daily records, 20 columns
- **Analysis file:** about 8.5 million records for 23 major crops, January 2021 to October 2025
- **Main fields:** state, district and market details, coordinates, commodity and variety, arrivals, and minimum, maximum and modal prices

> The raw and cleaned CSV files are too large for GitHub. Download the raw file from AGMARKNET, update the file path in the cleaning notebook, and run it to regenerate the cleaned file.

## Repository Structure

```
.
├── data_cleaning.ipynb
├── EDA_Visualization.ipynb
├── docs/
│   ├── SRS_AGMARKNET_APMC.pdf
│   └── Project_Report.pdf
└── README.md
```

## What the Project Does

### 1. Data Cleaning (`data_cleaning.ipynb`)

- Inspects the raw data: shape, types, duplicates and summary statistics
- Treats zero prices as missing and fills missing prices from the other price columns, with a flag on every filled value
- Fixes data types for dates, prices and unit columns
- Standardizes state, district, market and commodity names, and corrects commodity types
- Fixes markets recorded under more than one district
- Removes invalid records (unsupported units, impossible price ranges, rarely reported commodities)
- Keeps 23 major crops across cereals, pulses, vegetables, oilseeds, spices and cash crops
- Flags price and arrival outliers using a log-scale IQR method and compares before and after

### 2. Exploratory Analysis (`EDA_Visualization.ipynb `)

| Part                           | Focus                                                                               |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| Know the data                  | Crops, states, months and varieties covered                                         |
| Price levels                   | Price distribution and top crop, state, district and market each year               |
| Prices over time               | Trends, volatility and seasonality                                                  |
| Supply and price               | Arrivals by crop and their link to price                                            |
| Price variation                | Daily gap between minimum and maximum price                                         |
| Geography and Kerala           | Producing vs consuming states, price vs distance from the hub                       |
| Decisions (interactive Plotly) | Storage returns, reliable mandis, co-movement, supply concentration, monsoon impact |

## Key Insights

- Prices fall into three tiers: bulk staples, pulses and oilseeds, and spices. Prices should be compared within a crop, not across all crops.
- Cumin is the most expensive crop every year, and its supply depends on only two states, so a single shock can reprice it for years.
- State, district and market rankings mostly reflect which crops a place trades, not whether it is expensive.
- Perishables such as tomato, garlic and onion are far more volatile than support-priced grains such as paddy and wheat.
- Arrivals are a useful early warning for storable crops, but a weak predictor for tomato and cereals.
- Kerala pays a large premium for bulky perishables, so direct sourcing helps for those but not for compact spices or cereals.
- Storage pays for potato and onion, but not for cumin.
- The monsoon is a supply shock for perishables but a buying chance for early-Kharif pulses and oilseeds.

## Recommendations

1. Match contract terms to crop volatility
2. Use crop-specific storage plans
3. Follow a seasonal buying calendar
4. Reduce dependence on a few states and mandis
5. Source bulky perishables closer to origin

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/MeghaDaniel04/APMC_Data_Analysis.git
   cd APMC_Data_Analysis
   ```
2. Install the libraries
   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
   ```
3. Download the raw AGMARKNET file and set its path
4. Run `data_cleaning.ipynb` top to bottom to create the cleaned CSV
5. Run `EDA_Visualization.ipynb ` top to bottom for the analysis and charts

## Author

**Megha Daniel**
Program in AI Driven Data Analytics
