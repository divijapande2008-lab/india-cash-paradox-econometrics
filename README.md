
# India's Cash Paradox: Has UPI Actually Replaced Cash? (2019–2026)

I built this project to test a simple puzzle in the Indian economy: **if almost everyone is paying with UPI, why is physical cash still growing?**

Using monthly Reserve Bank of India (RBI) data from 2019 to 2026, I looked at both **aggregate cash held by the public (CWP)** and **day-to-day transactional cash (ATM withdrawals)** to see where digital payments are actually displacing cash—and where they aren't.

---

## 1. Key Takeaways

1. **UPI has not reduced total physical cash:** Even after controlling for COVID-19 and the 2023 ₹2,000 note withdrawal, UPI value growth has **no statistically significant negative effect** on Currency with the Public growth ($\hat{\beta}_1 = 0.016, p = 0.315$).
2. **UPI is replacing cash for small, everyday payments:** Monthly ATM withdrawals have started softening after 2023, the `CWP_to_ATM_Ratio` is rising, and the average UPI transaction size has dropped steadily. In short, people are using UPI for daily spending while still holding physical cash as a store of value and for precautionary needs.

---

## 2. Data & Variables

* **Source:** Reserve Bank of India (RBI) Database on Indian Economy (DBIE) — Monthly Monetary Aggregates and Payment System Indicators.
* **Period:** Monthly data from **2019 to 2026** ($N = 71$ observations in the main regression).

| Variable | How It's Calculated | Why I Used It |
| :--- | :--- | :--- |
| `CWP_YoY` | Year-on-year % growth in Currency with the Public | Stationary measure of total cash demand |
| `UPI_YoY` | Year-on-year % growth in UPI transaction value | Stationary measure of UPI growth |
| `ATM_YoY_diff` | Month-to-month change in `ATM_YoY` | Stationary measure of ATM withdrawal trends |
| `UPI_Ticket_Size_Rs` | $(\text{UPI Value in ₹ Cr} \times 100) / \text{UPI Volume in Lakhs}$ | Shows if UPI is moving into small retail payments |
| `CWP_to_ATM_Ratio` | $\text{CWP} / \text{ATM Cash Withdrawals}$ | Compares cash held vs. cash withdrawn for spending |
| `D_COVID` | `1` for Mar 2020 – Mar 2021, `0` otherwise | Controls for pandemic cash hoarding |
| `D_2000Note` | `1` for May 2023 – Oct 2023, `0` otherwise | Controls for the ₹2,000 note withdrawal |

---

## 3. Visual Evidence

### A. Total Cash vs. UPI Value
![CWP vs UPI]
Both Currency with the Public and UPI values climb steadily from 2019 to 2026—this is the Cash Paradox in one chart.

### B. UPI vs. ATM Cash Withdrawals
![UPI vs ATM]
While UPI grows rapidly, monthly ATM withdrawals flatten out and begin dipping after 2023, pointing to gradual cash replacement at the retail level.

### C. Cash Held vs. Cash Withdrawn (`CWP_to_ATM_Ratio`)
![CWP to ATM Ratio]
The rising ratio shows that total cash in the economy is growing faster than the cash people actually pull out of ATMs to spend.

### D. Average UPI Ticket Size
![UPI Ticket Size]
The steady drop in average UPI transaction size confirms that UPI has moved from larger bank-to-bank transfers into small, everyday merchant payments.

---

## 4. Econometric Approach & Diagnostics

Running OLS on raw macro levels can produce fake (spurious) results, so I checked every series with the **Augmented Dickey-Fuller (ADF)** test first:
* `CWP_YoY` and `UPI_YoY` were stationary (p < 0.01), so I used them directly in **Model 1**.
* `ATM_YoY` was non-stationary (p = 0.371), so I took its first difference (`ATM_YoY_diff`, ADF p = 0.000) for **Model 2**.

### Main Model (Model 1)
\text{CWP\_YoY}_t = \beta_0 + \beta_1 \text{UPI\_YoY}_t + \gamma_1 D_{\text{COVID}, t} + \gamma_2 D_{\text{2000Note}, t} + u_t

### Diagnostic Checks (Model 1)
| Test | Result | What It Means |
| :--- | :---: | :--- |
| **Multicollinearity (VIF)** | All VIF < 5| No multicollinearity issues |
| **Heteroskedasticity (Breusch-Pagan)** | \text{LM} = 3.291 (p = 0.349) | Error variance is constant (homoskedastic) |
| **Normality (Jarque-Bera)** | $\text{JB} = 1.361$ ($p = 0.506$) | Residuals are normally distributed |
| **Autocorrelation (Breusch-Godfrey, 4 lags)** | p = 0.000 (\text{DW} = 0.384) | Strong serial correlation from overlapping 12-month YoY windows → **Fixed using Newey-West (HAC) standard errors (4 lags)** |

---

## 5. Regression Results (Newey-West HAC Standard Errors)

| Variable / Metric | Model 1: `CWP_YoY` (Total Cash) | Model 2: `ATM_YoY_diff` (ATM Change) |
| :--- | :---: | :---: |
| **Constant ($\beta_0$)** | `7.685***` (`1.320`) | `-5.903` (`4.174`) |
| **`UPI_YoY` ($\beta_1$)** | `0.016` (`0.016`, $p = 0.315$) | `0.106` (`0.082`, $p = 0.197$) |
| **`D_COVID` ($\gamma_1$)** | `11.837***` (`1.601`, $p = 0.000$) | `-1.707` (`5.946`, $p = 0.774$) |
| **`D_2000Note` ($\gamma_2$)** | `-3.293***` (`0.890`, $p = 0.000$) | `0.632` (`1.706`, $p = 0.711$) |
| **Observations ($N$)** | `71` | `70` |
| **$R^2$ / Adjusted $R^2$** | `0.647` / `0.631` | `0.060` / `0.017` |
| **$F$-statistic ($p$-value)** | `95.20` ($p < 0.001$) | `0.832` ($p = 0.481$) |

*Notes: Newey-West HAC standard errors (4 lags) in parentheses. `***` = statistically significant at the 1% level.*

### What the Numbers Say
1. **No aggregate cash displacement:** In Model 1, `UPI_YoY` ($\hat{\beta}_1 = 0.016, p = 0.315$) is statistically indistinguishable from zero. Even as UPI boomed, aggregate cash kept growing at a steady baseline of about **7.7% per year** (\hat{\beta}_0 = 7.685).
2. **Shocks drive short-run cash swings:** During COVID-19, `CWP_YoY` jumped by **+11.84 percentage points** as people hoarded cash for safety. During the 2023 ₹2,000 note withdrawal, `CWP_YoY` slowed by **-3.29 percentage points** as notes were deposited back into banks.
3. **Why Model 2 (`ATM_YoY_diff`) came out flat:** Two massive lockdown spikes (April 2020 and April 2021) dominate the variance of month-to-month ATM changes, and first-differencing strips out the slow, multi-year shift from ATM cash to UPI. So **Model 1** is the main econometric result, while the ATM and ticket-size charts show the gradual transactional shift.

---

## 6. Limitations & Next Steps

* **Missing macro controls:** This is a simple baseline model—it doesn't yet control for monthly inflation (CPI), economic activity (IIP), or interest rates (RBI Repo Rate).
* **Next step:** Adding CPI and IIP data to see how much of the 7.7% baseline cash growth is driven purely by inflation and nominal income growth.

---

## 7. Folder Structure

```text
├── README.md       # Project report and findings
├── data/           # Raw RBI files and cleaned CSV
├── images/         # 4 charts used in this README
└── notebooks/      # Full Google Colab Python notebook
