# 🎓 Capstone: Test Your Intuition With A Few Real-World Twists

---

**When necessary, use the simulation techniques of the Chapter to quantify your answers.**

1. **Dividends & Carry:** Suppose the underlying stock pays a cash **dividend** before expiration. What direction does that pull a **call's value** versus a **put's value**, and how does it change the **financing / carry** story of put-call parity?  
2. **Early Exercise of a Call (If Allowed):** Imagine an option *could* be exercised early rather than waiting until maturity. If you hold a **call** that is already in-the-money, what do you **give up** (both in remaining upside/time value and in interest earned on the strike price) if you exercise early instead of selling the option or waiting?  
3. **Dividends & Early Exercise:** Imagine that you own a call option on a stock with an annual volatility of `30%`.  
   - **3.1:** The option expires in one year, the stock and strike price are `$100`, and the stock pays a `$1.00` dividend in one week. Would you exercise the call if able?  
   - **3.2:** Now suppose the option expires in two days, the stock price is `$120`, the strike price is `$100`, and the stock pays a `$1.00` dividend in one day. Would you exercise the call if able?  
4. **Early Exercise of a Put:** Now flip to a **put** deep in-the-money (stock price is `$75` and strike price is `$100`).  
   - **4.1:** Assuming that the option expires in three months, would you exercise the put if able?  
   - **4.2:** Assuming that the option expires in a year, would you exercise the put if able?  
5. **Bull and Bear Spreads:** Determine the effect on the **Delta** and **Gamma** of both spreads when:  
   - **5.1:** The **Bull** strategy strikes are `($95, $110)` and **Bear** strikes are `($90, $105)`:  
     - *a.* Annual volatility is `20%`.  
     - *b.* Annual volatility is `40%`.  
   - **5.2:** Now revert to an annualized volatility of `30%`, assuming:  
     - *a.* **Bull** strikes are `($90, $115)`.  
     - *b.* **Bear** strikes are `($85, $110)`.  
6. **Implied Repo Rate (IRR) & Contract-to-Linear Pricing:** The *Futures* volume demonstrated that the **implied repo rate** is key to pricing. How might you calculate the implied repo rate for a call or put option (via its synthetic forward / delta-hedge financing leg)?  
   - **6.1:** Between now (\$t\$) and the expiration date (\$T\$).  
   - **6.2:** Over a short interval (\$\\Delta t \\to 0\$).  
   - **6.3:** Could the IRR "secret sauce" be applied to estimate the price of *any* option—or does pricing a derivative ultimately depend on specifying the **stochastic law of motion of St** (as in Black-Scholes, where St's dynamics determine the derivative's law of motion and replication), alongside real-world **arbitrage bands**?

---

:::{admonition} 🎯 Learning Objectives :class: tip

## 

By the end of this capstone project, you will be able to:

* **Model dividend timing and carry:** Quantify how cash dividends shift call and put values and reshape the financing/carry story of put-call parity around the `5%` baseline.  
* **Evaluate early-exercise trade-offs:** Weigh immediate early exercise against holding or waiting for both ITM calls (considering dividends, remaining time value, and foregone interest on strike \$K\$) and deep ITM puts across shorter and longer maturities.  
* **Reason through spread Greeks:** Predict how **Delta** and **Gamma** behave across spot prices, strike widths, and volatility regimes (`20%`, `30%`, `40%`) for \*\*bull\*\* and **bear** spreads, and check your intuition numerically.  
* **Connect contract-to-linear hedging to IRR and arbitrage bands:** Extract implied repo rates over term (\$t\$ to \$T\$) and short intervals (\$\\Delta t \\to 0\$) from a delta hedge, see why IRR alone is only part of the option-pricing story before the Black-Scholes chapter, and assess real-world arbitrage bands.


  
---

---

## ***💡*** **Hints**

1. **Dividends & Carry:** Quantify your answer by adjusting the stock price in simulated valuations.  
2. **Calculate Total Invoice Price:** Quantify your answer by simulating ITM option values.  
3. **Dividends & Early Exercise:**  
   - **3.1:** Compare the option valuation to `$1.00`.  
   - **3.2:** Compare the option valuation ex-dividend to `$20.00`.  
4. **Early Exercise of a Put:** Compare exercised values to put values.  
5. **Bull and Bear Spreads:** Use simulations and arc derivatives.  
6. **Implied Repo Rate (IRR) & Contract-to-Linear Pricing:**  
   - **6.1:** Refer to put-call parity.  
   - **6.2:** Refer to Delta.  
   - **6.3:** Can a riskless hedge be used to infer a price?  
     
:::{dropdown} 🔑 Here Is A Solution (Click to Expand)

```{include} Chapter_One.md

:::

