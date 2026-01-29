# Trader Behavior Analysis & Market Sentiment Correlation

**Author:** Shreyas Mahangade  
**Date:** January 29, 2026  
**Project:** Junior Data Scientist Assignment - Web3 Trading Team

---

## 📋 Project Overview

This project analyzes the relationship between trader behavior and market sentiment using historical trading data from Hyperliquid and Bitcoin Fear & Greed Index. The analysis explores how trading performance, risk appetite, leverage usage, and strategy execution correlate with market sentiment (Fear vs Greed).

## 🎯 Objectives

- Analyze trader performance across different market sentiment periods
- Identify patterns in trading behavior during Fear vs Greed conditions
- Evaluate risk management practices and their effectiveness
- Uncover hidden trends that could influence trading strategies
- Provide data-driven recommendations for optimal trading approaches

## 📂 Project Structure

```
ds_shreyas_mahangade/
├── notebook_1.ipynb                 # Main analysis notebook (Google Colab compatible)
├── csv_files/                       # Data storage
│   ├── historical_trader_data.csv   # Raw trading data from Hyperliquid
│   ├── fear_greed_index.csv        # Bitcoin sentiment data
│   ├── merged_trader_sentiment_data.csv  # Combined dataset
│   ├── trader_performance_metrics.csv    # Aggregated trader metrics
│   ├── sentiment_trading_analysis.csv    # Sentiment-based analysis
│   ├── trader_sentiment_preference.csv   # Trader behavior patterns
│   ├── daily_sentiment_pnl.csv     # Daily time series data
│   ├── key_findings.txt            # Summary of findings
│   └── trading_recommendations.txt  # Strategic recommendations
├── outputs/                         # Visualizations and charts
│   ├── sentiment_distribution.png
│   ├── top_traded_symbols.png
│   ├── pnl_analysis.png
│   ├── leverage_analysis.png
│   ├── trade_size_analysis.png
│   ├── trader_performance.png
│   ├── sentiment_vs_trading_behavior.png
│   ├── pnl_by_sentiment_boxplot.png
│   ├── trading_side_by_sentiment.png
│   ├── winning_vs_losing_sentiment_preference.png
│   ├── sentiment_pnl_timeline.png
│   └── correlation_matrix.png
├── ds_report.pdf                    # Comprehensive analysis report
├── requirements.txt                 # Python package dependencies
└── README.md                        # This file
```

## 📊 Datasets

### 1. Historical Trader Data (Hyperliquid)
- **Source:** Hyperliquid DEX trading records
- **Columns:** account, symbol, execution price, size, side, time, start position, event, closedPnL, leverage, etc.
- **Records:** Large-scale trading history with multiple accounts and symbols

### 2. Bitcoin Fear & Greed Index
- **Source:** Market sentiment indicator
- **Columns:** Date, Classification (Fear/Greed)
- **Coverage:** Daily sentiment classifications

## 🔧 Technologies Used

- **Python 3.8+**
- **Data Analysis:** pandas, NumPy
- **Visualization:** matplotlib, seaborn
- **Statistical Analysis:** scipy
- **Reporting:** reportlab
- **Environment:** Google Colab (primary), Jupyter Notebook (compatible)

## 🚀 Getting Started

### Prerequisites

```bash
# Core libraries
pip install pandas numpy matplotlib seaborn scipy

# For PDF generation
pip install reportlab

# Optional: For enhanced visualizations
pip install plotly
```

### Running the Analysis

#### Option 1: Google Colab (Recommended)

1. Upload the notebook to Google Colab
2. Upload the datasets to the `csv_files/` folder in Colab
3. Run all cells sequentially
4. Download generated outputs and CSVs

#### Option 2: Local Jupyter Notebook

```bash
# Navigate to project directory
cd ds_shreyas_mahangade/

# Launch Jupyter Notebook
jupyter notebook notebook_1.ipynb

# Run all cells
```

#### Option 3: Install Dependencies

```bash
# Install all required packages
pip install -r requirements.txt
```

## 📈 Key Analysis Sections

1. **Data Loading & Preprocessing**
   - Data cleaning and validation
   - Date/time standardization
   - Missing value handling

2. **Exploratory Data Analysis (EDA)**
   - Sentiment distribution analysis
   - Trading behavior patterns
   - PnL distribution and statistics
   - Leverage and position size analysis

3. **Trader Performance Metrics**
   - Account-level aggregation
   - Win rate calculations
   - Risk-adjusted performance

4. **Sentiment-Behavior Correlation**
   - Merging trading data with sentiment
   - Performance comparison across sentiments
   - Statistical significance testing

5. **Advanced Pattern Recognition**
   - Winning vs losing trader behavior
   - Temporal pattern analysis
   - Sentiment transition effects

6. **Statistical Analysis**
   - Hypothesis testing (t-tests, Mann-Whitney U)
   - Correlation analysis
   - Significance evaluation

## 📊 Key Findings

### Market Sentiment Impact
- Trading performance varies significantly between Fear and Greed periods
- Distinct behavioral patterns emerge in different sentiment regimes
- Win rates show sentiment-dependent variations

### Trader Segmentation
- Profitable traders exhibit different sentiment preferences than losing traders
- Risk management practices vary across performance tiers
- Trading volume and leverage usage correlate with sentiment

### Strategic Insights
- Sentiment-aware strategies can improve risk-adjusted returns
- Contrarian approaches may be viable in certain conditions
- Adaptive risk management enhances overall performance

## 💡 Recommendations

1. **Sentiment-Adaptive Trading**
   - Adjust position sizing based on current sentiment
   - Implement sentiment-triggered entry/exit rules

2. **Risk Management**
   - Monitor leverage usage across sentiment periods
   - Use sentiment-specific stop-loss strategies

3. **Strategy Development**
   - Analyze winning traders' sentiment preferences
   - Consider contrarian approaches when appropriate

4. **Real-Time Implementation**
   - Integrate sentiment tracking into trading systems
   - Set up automated alerts for sentiment changes

## 📝 Output Files

### CSV Files
- `merged_trader_sentiment_data.csv`: Complete merged dataset
- `trader_performance_metrics.csv`: Trader-level statistics
- `sentiment_trading_analysis.csv`: Performance by sentiment
- `daily_sentiment_pnl.csv`: Time series data

### Visualizations
- All charts saved as high-resolution PNG files (300 DPI)
- Ready for presentation and publication

### Report
- `ds_report.pdf`: Comprehensive analysis report with findings and recommendations

## 🔍 Methodology

1. **Data Collection:** Downloaded datasets from Google Drive
2. **Data Cleaning:** Handled missing values, standardized formats
3. **Feature Engineering:** Created date keys for merging, calculated derived metrics
4. **Analysis:** Performed statistical tests, correlation analysis, segmentation
5. **Visualization:** Created comprehensive charts and graphs
6. **Reporting:** Compiled findings into PDF report

## 📧 Contact & Submission

This project was completed as part of the Junior Data Scientist application for a Web3 Trading Team.

**Submission Details:**
- Email: saami@primetrade.ai, nagasai@primetrade.ai, chetan@primetrade.ai
- CC: sonika@primetrade.ai
- Subject: "Junior Data Scientist – Trader Behavior Insights"

## 🙏 Acknowledgments

- Hyperliquid for providing trading data
- Bitcoin Fear & Greed Index for sentiment data
- Web3 Trading Team for the opportunity

## 📄 License

This project is submitted as part of a job application. All rights reserved.

---

**Note:** This analysis uses real market data and provides actionable insights for cryptocurrency trading strategies. All findings are based on historical data and should be validated before live implementation.

## 🔗 Links

- **Google Colab Notebook:** [To be shared with "Anyone with the link can view" access]
- **GitHub Repository:** [To be updated with repository URL]

---

*Generated on January 29, 2026*
