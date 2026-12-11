# **Financial Python**

## 📚 Volume: Options

## 🎲📈 Conceptualizing and Visualizing Options

## Options: The Non-Linear Derivative

Futures payoffs are usually linear; option payoffs are usually non-linear. Futures math is basic algebra, while option math can quickly befuddle intuition. Yet a few core ideas unlock how options work—and we start there. Combining present value with simple simulations, we show how option payoffs and values rest on simple foundations. That builds the bridge to formal pricing models and option strategies. The subject of future chapters.

#### 

## 📈 Payoff, Price, and Option Sensitivities

This notebook introduces simple simulations to show how options behave. To keep things clear, we make a few simplifying assumptions:

* **Common discount rate:** Both stock and option present values use a shared rate—5% here.  
* **Log-normal prices:** Stock prices follow a log-normal distribution, so returns are normal.  
* **European exercise:** Options can be exercised only at expiration.

With those assumptions in place, we simulate call and put payoffs and discount them at 5%. That gets to the heart of option valuation. Using arc derivatives on our simulated prices, we compute the Greeks. Simplified assumptions produce real intuition. The analysis highlights:

* **Delta and Gamma:** How option prices shift as the stock price moves.  
* **Vega:** How option prices respond to stock volatility.  
* **Theta:** How option prices decay as expiration nears.  
* **The Interplay of Attributes:** How spot price, volatility, and time interact.

We close with a callback to futures: being long a call and short a put—a synthetic position that, like a long future, mirrors a leveraged bet on the underlying stock.

## 🧩 Traditional Option Strategies: Combining Legs on Simulated Paths

The next notebook uses our simulations to examine classic option strategies. These include:

* **Covered Calls:** Going long the stock and writing a call with a strike price above the current stock price.  
* **Covered Short:** Buying a call with a strike price above the current price and shorting the stock.  
* **Protective Put:** Going long the stock and buying a put with a strike price below the current stock price.  
* **Bull and Bear Spreads:** Directional strategies that combine buying and writing options with strike prices above and below the current stock price.  
* **Long Straddle:** Buying a put and a call at the same strike price—a bet on rising volatility.  
* **Call Butterfly Spread:** Buying calls with strikes above and below the current stock price while writing two calls at the current price. It pays off when the stock finishes between the lower and higher strikes—a bet on low volatility.

These strategies are more than textbook exercises; they mimic real financial contracts. Merger agreements, for example, often feature exchange ratios that act like **Bull Spreads**. Despite the name, **Bull Spreads** actually trim **Delta**—dampening stock price risk.

## 🎓 Capstone: Test Your Intuition With Real-World Twists

The Capstone Challenge pushes you to stretch the chapter's examples. Reason it through first—then confirm your answers with simulation. You will tackle:

* **Dividends:**  
  * How they affect option prices.  
  * How they alter put-call parity for European options.  
  * When they do—or don't—encourage early exercise when allowed.  
* **Early put exercise:** How stock price and time to expiration shape the incentive to exercise a put early.  
* **Bull and bear spreads:** How **Delta** and **Gamma** shift with changes in:  
  * Volatility.  
  * Strike prices.  
* **Implied repo rates:**  
  * How to calculate a term repo rate.  
  * How to calculate an instantaneous repo rate.

Think and discuss first. Simulate second. Stuck? Click the suggested solution when you're ready.

## 🎯 The Jupyter Book Experience

Think of this Jupyter Book as a unique hybrid learning tool. It navigates like a modern website and reads with the narrative flow of an ebook, but packs the interactive computational power of Jupyter and Google Colab. By allowing you to manipulate real-world data and execute live code directly on the page, it seamlessly bridges the gap between abstract financial theory and applied modeling.

:::{dropdown} 🪐 How to Interact with Jupyter Books (Click to Expand)
:color: primary

```{include} jupyter_instructions.md
:::

