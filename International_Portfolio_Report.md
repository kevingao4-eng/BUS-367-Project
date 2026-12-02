# Portfolio Risk and Return Analysis: International Comparisons

**BUS 367**

**Authors:** Chelsea Yang, Kevin Gao, Xueru Tang

*Markdown edition of the original group report, formatted for reading on GitHub.*

## Part 1: Introduction & Objective

International investing allows for investors to access financial markets outside of their home country.
However, evaluating the international investments is way harder than evaluating the domestic investment because
foreign assets are priced at a different currency. From the perspective of a U.S. investor, the overall return of a
foreign investment depends on two main factors, the performance of the underlying asset and changes in the
exchange rate between the foreign currency and the U.S. dollar. Even if a foreign investment generates a positive
return in its local currency, the investor may still receive a lower amount of money when it is converting the
investment back into U.S. dollars.

The objective of this section is to examine how the exchange rate fluctuations affect international
investment returns and how the investors can evaluate foreign investments from the perspective of a U.S. investor.

### Methods

To evaluate the investments in foreign currencies, we will first calculate the return of its investments in its
local currency first, using the following formula: RL = (P1-P0)/P0. Where P0 represents the initial price of the foreign
asset and P1 represents the ending price of the asset. Then, we will calculate the percentage change in the exchange
rate using the following formula: RFX=(S1-S0)/S0. Where S0 represents the initial exchange rate and S1 represents the
ending exchange rate. In this analysis, the exchange rate is expressed as the number of the U.S. dollars per unit of
foreign currency.

After calculating both returns, we can then determine the overall investment return from the perspective of
a U.S. investor using the following formula:
$R_{USD}=R_L+R_{FX}+R_LR_{FX}$

This formula will demonstrate that the overall return of a foreign investment depends on the local currency return,
the exchange rate return, and the interaction between these two returns.

### Results and Analysis

To examine how the exchange rate fluctuations affect international investment returns, we used historical
data from the EURO STOXX 50 Index and the EUR/USD exchange rate from December 2023 to December 2025.
The historical index values were obtained from Bloomberg data reported by Morgan Stanley (2026), while the
exchange rate data were obtained from the European Central Bank.

### Table 1. Historical Data

| Year-end | EURO STOXX 50 | Exchange Rate (USD/EUR) |
|---|---:|---:|
| 2023 | 4,521.44 | 1.1050 |
| 2024 | 4,895.98 | 1.0389 |
| 2025 | 5,791.41 | 1.1750 |

### Table 2. Calculated Investment Returns

| Measurement | 2024 | 2025 |
|---|---:|---:|
| Local Currency Return | 8.28% | 18.29% |
| Exchange Rate Return | -5.98% | 13.1% |
| USD Return | 1.81% | 33.79% |

In 2024, the depreciation of the euro reduced the overall investment return from 8.28% to 1.81%. However, in 2025,
the appreciation of the euro increased the overall investment return from 18.29% to 33.79%. These results
demonstrate that exchange rate fluctuations can significantly affect international investment returns. Therefore,
when comparing American and foreign assets, it is important to evaluate their returns using a common currency.
This analysis excludes dividends, taxes, and transaction costs.

### Discussion

These results show that the exchange rate fluctuations can strongly affect the international investment
returns and introduce currency risk. Therefore, when comparing American and foreign assets, it is super important to
evaluate their returns using a common currency. These currency-adjusted returns provide the foundation for
correlation and portfolio optimization analysis. Our calculations did not account for dividends, taxes, or transaction
costs. Additionally, the two annual returns we made observations on are insufficient to reliably estimate investment
volatility.

## Part 2: Correlation Between American and Foreign Assets

### Introduction & Objective

Part 1 showed that exchange rate movements can change the return of a foreign investment, so American
and foreign assets should be compared in a common currency. This section builds on that result and asks how
correlated American and foreign assets are. Diversification works only if foreign returns do not move exactly with
U.S. returns, so the lower the correlation, the larger the possible reduction in risk. The funds used here are priced in
U.S. dollars, so the currency effect from Part 1 is already included in their returns. Part 1 examined Europe over two
years, 2024 and 2025. This section uses monthly data over a much longer period to see how much currency matters
across several markets, and how correlation changes in crises.

### Methods

We used monthly adjusted-close returns (dividends reinvested) of five U.S.-listed ETFs: SPY (U.S.), FEZ
(Euro Stoxx 50, the same index used in Part 1), EWJ (Japan), EWU (U.K.) and EEM (emerging markets). The full
sample runs from May 2003 to October 2026 (282 months), and we also report the last five years (October 2021 to
September 2026). We used monthly rather than daily data because markets close at different times, which makes
daily correlations look lower than they are. To connect to Part 1, we also computed local-currency and U.S. dollar
returns for Europe, Japan and the U.K. using the local index (Euro Stoxx 50, Nikkei 225, FTSE 100) and the
exchange rate, with the same formula as Part 1. We then examined correlations over sub-periods and separately for
months when the S&P 500 (SPY) fell or rose, and measured how much mixing foreign funds into SPY lowers
volatility.

### Results and Analysis

Currency over a longer period. Monthly data since about 2007 show that the effect found in Part 1 is not
specific to one year. For Europe, the euro explains about 37% of the variance of the U.S. dollar return, and volatility
rises from 17% in local terms to 22% in dollars. The U.K. is similar (41%). Japan is different: the yen tends to
strengthen when Japanese stocks fall (correlation of -0.40), so currency reduces risk and dollar volatility (17%) is
below local volatility (19%).

### Table 3. Local currency vs. U.S. dollar returns

| Market | Corr. with SPY (local) | Corr. with SPY (USD) | Volatility (local) | Volatility (USD) | FX share of USD variance |
|---|---:|---:|---:|---:|---:|
| Europe | 0.81 | 0.82 | 17% | 22% | 37% |
| Japan | 0.66 | 0.70 | 19% | 17% | -18% |
| U.K. | 0.73 | 0.80 | 13% | 16% | 41% |

Correlation levels. All four foreign markets are positively but not perfectly correlated with the U.S. In the last five
years, correlation with SPY was 0.75 for Europe, 0.74 for Japan, 0.66 for emerging markets and 0.64 for the U.K.
Over the full sample, the ranking changed: 0.81 for Europe, 0.80 for the U.K., 0.74 for emerging markets and 0.69
for Japan.

Crises. Correlations rose sharply during the 2007-2009 financial crisis.

### Table 4. Correlation with SPY by period

| Market | Pre-crisis (2003 to Sep 2007) | Financial crisis (Oct 2007 to Jun 2009) | 2009 to 2019 | COVID (2020–2021) | 2022 onward |
|---|---:|---:|---:|---:|---:|
| Europe | 0.85 | 0.91 | 0.79 | 0.87 | 0.75 |
| Japan | 0.34 | 0.88 | 0.66 | 0.67 | 0.77 |
| U.K. | 0.68 | 0.92 | 0.83 | 0.89 | 0.63 |
| Emerging | 0.72 | 0.91 | 0.76 | 0.76 | 0.66 |
| Months | 53 | 21 | 126 | 24 | 58 |

Down and up months. Correlations are higher when the U.S. market falls. In months when SPY was down,
correlation with SPY was 0.75 for Europe, 0.67 for Japan, 0.74 for the U.K. and 0.67 for emerging markets,
compared with 0.60, 0.42, 0.57 and 0.48 in months when SPY was up.

Diversification payoff. Over the full sample, mixing foreign funds into SPY reduced risk very little. SPY alone had
a volatility of 14.4%. The best case was Japan: with 39% in EWJ, volatility fell to 13.7%. Europe and emerging
markets never reduced volatility, the U.K. reduced it by 0.07 percentage points, and an equal-weight basket of the
four foreign funds reduced it by 0.008 points.

### Discussion

Foreign stocks are strongly but not perfectly correlated with U.S. stocks, and the correlation changes over time.
Diversification was weakest when it was most needed: correlations rose to about 0.9 in the financial crisis and were
higher in months when the U.S. market fell. Over the full sample, foreign funds were also more volatile than SPY, so
adding them barely lowered risk. Currency, the topic of Part 1, was an important part of this risk: it added risk for
Europe and the U.K. and reduced it for Japan. Because correlation, volatility and return all change with the period,
the next section uses the same returns to find the best mix of assets. The results depend on the sample period, and
the crisis and COVID periods are short. ETFs are not identical to the indexes, and the currency results use price
indexes without dividends. Splitting by the sign of the S&P 500 return also tends to exaggerate the gap between
down and up months (Forbes and Rigobon, 2002), so the direction of that result matters more than its size.

## Part 3: Optimal portfolio analysis with international investments

### Introduction & Objective

Part 2 showed that adding Japanese stocks to SPY reduced portfolio volatility. We extend that analysis by
considering all five ETFs together. Using a portfolio invested entirely in SPY as the benchmark, we ask how much
international ETFs can lower volatility and whether they can improve returns within the benchmark’s risk limit.

### Methods

We used Yahoo Finance adjusted closing prices to calculate 282 monthly U.S. dollar returns from May
2003 through October 2026 for SPY (U.S.), FEZ (eurozone), EWJ (Japan), EWU (U.K.), and EEM (emerging
markets). We multiplied the monthly mean returns and the sample covariance matrix by 12 to annualize them. The
model required nonnegative weights that sum to 100%. The first optimization minimized portfolio variance. The
second maximized annualized mean return while keeping portfolio volatility at or below SPY’s annualized volatility.
### Results and Analysis

The minimum-volatility portfolio allocated 61.45% to SPY and 38.55% to EWJ, reducing annualized
volatility from 14.41% to 13.66%. Under the SPY volatility limit, the model selected 100% SPY, so the highest
annualized mean return matched the benchmark at 11.87%.

### Table 5. Optimal Portfolio Allocations and Performance

| Portfolio | SPY | EWJ | Annualized Mean Return | Annualized Volatility |
|---|---:|---:|---:|---:|
| 100% SPY benchmark | 100.00% | 0.00% | 11.87% | 14.41% |
| Minimum volatility | 61.45% | 38.55% | 10.46% | 13.66% |
| Highest return within SPY’s risk limit | 100.00% | 0.00% | 11.87% | 14.41% |

All five ETFs were eligible. FEZ, EWU, and EEM received zero weight in both optimized portfolios. 

This result is consistent with Part 2. Japan offered the largest reduction in volatility in the two-asset
comparisons, and EWJ was still the only international ETF that received a positive weight when all five funds were
considered together.

### Discussion

The minimum-volatility portfolio’s annualized mean return was 1.41 percentage points below the
benchmark. That is the trade-off for a 0.75-percentage-point reduction in annualized volatility. We estimated and
evaluated both allocations using the same historical sample, so the optimal weights and the size of the trade-off
could change in another period.
