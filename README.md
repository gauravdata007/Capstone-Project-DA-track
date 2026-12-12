# 📈 Finance and Risk Analytics: Portfolio Recommendations for Two Investors

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Domain](https://img.shields.io/badge/Domain-Wealth_Management-0A66C2?style=flat-square)

> Two investors, two very different risk appetites. I measured the risk and return of 24 stocks and built a portfolio that fits each one's goal.

## 📌 Business problem

A wealth management firm needs to advise two clients:

| Investor | Goal | Risk appetite | Amount |
| --- | --- | --- | --- |
| **Mr. Patrick Jyenger** | Double his money in 5 years | Low | $500,000 |
| **Mr. Peter Jyenger** | High returns in 5 years to fund his company's expansion | High | $1,000,000 |

## 📊 Data

Daily price data for **24 stocks across 4 sectors**, plus the **S&P 500** as the market benchmark.

## 🛠️ Approach

1. **Clean** the price data in Python and align dates across all stocks.
2. **Calculate** for every stock: average daily return, daily risk, annualised return, annualised risk, cumulative return and **Sharpe ratio**.
3. **Compare** stocks within and across sectors in Tableau and Power BI dashboards.
4. **Match** stocks to each investor's goal and risk appetite, then test the combined portfolio's return and risk.
5. **Present** the recommendation and reasoning in a client-ready deck.

## ✅ Recommendations

| Investor | Portfolio | Projected value after 5 years |
| --- | --- | --- |
| **Patrick** (low risk) | Johnson & Johnson (JNJ), Roche (RHHBY), Alphabet (GOOG), plus a smaller share in Microsoft (MSFT) to reach the target | About **$1.15M** from $500K |
| **Peter** (high risk) | Amazon (AMZN), Microsoft (MSFT), Apple (AAPL) | More than **$5M** from $1M |

Low-risk stocks alone would not double Patrick's money, so part of his portfolio goes into Microsoft to reach his goal while keeping overall risk low.

<sub>Projections are based on historical returns from the dataset. They are a course exercise, not investment advice.</sub>

## 🖼️ Dashboards

<img src="https://github.com/user-attachments/assets/6fde3b9e-2ea0-4615-8185-450810a8891a" width="49%"/> <img src="https://github.com/user-attachments/assets/1f49423b-01b2-4ae9-b907-6150bea871ae" width="49%"/>
<img src="https://github.com/user-attachments/assets/1a75389a-7c11-4c81-b500-98ac77ea92aa" width="49%"/> <img src="https://github.com/user-attachments/assets/07ff8a6e-2c7b-4b14-8b7b-d37fb4b83008" width="49%"/>

<details>
<summary>More screenshots</summary>

<img src="https://github.com/user-attachments/assets/a09a0953-918b-4d9d-85a9-0aeb74de42d8" width="49%"/> <img src="https://github.com/user-attachments/assets/0131890f-c7e1-4e0c-b096-3a774c469445" width="49%"/>
<img src="https://github.com/user-attachments/assets/8ab71749-1203-4593-a04f-a027fa2e0312" width="49%"/> <img src="https://github.com/user-attachments/assets/ef79a7b0-2a34-4775-ae44-5dc8231363c2" width="49%"/>
<img src="https://github.com/user-attachments/assets/9728eafc-2a1c-4e21-b3e5-4e1a0e6d4c69" width="49%"/> <img src="https://github.com/user-attachments/assets/1783f131-fe53-40d2-a22d-36f984e0d45b" width="49%"/>
<img src="https://github.com/user-attachments/assets/f2f288ed-5a48-4509-acc6-0ba8dd619a78" width="49%"/> <img src="https://github.com/user-attachments/assets/172fb23b-96a8-407c-811d-c14a0963cf4d" width="49%"/>

</details>

## 📁 Files

| File | What it is |
| --- | --- |
| `Capstone Project Notebook .ipynb` | Data cleaning, metrics and portfolio maths in Python |
| `CAPSTONE TABLEAU DASHBOARD.twb` | Sector and stock dashboards |
| `FINANCIAL and RISK ANALYTICS FINAL SUBMISSION.pdf` | Client presentation |
| `Final Dataset_Cleaned_Dld.csv` | Cleaned price data |

---

**Gaurav Chaudhary** · Senior BI Data Analyst · [LinkedIn](https://www.linkedin.com/in/swarndata/) · [All projects](https://github.com/gauravdata007)
