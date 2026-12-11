

# ***📝 Chapter Summary***

This chapter builds your intuition for calls and puts. Instead of jumping straight to Black-Scholes, we took a simpler path—using basic assumptions to surface the core ideas behind option payoffs and valuation without getting bogged down in heavy formulas. To do that, we did two things:

1. Simulated terminal stock prices and computed call and put payoffs.  
2. Discounted average simulated values—for both stocks and options—at a common 5% rate.

Those choices kept the math tractable so the intuition could stand out.

From there, we used our simulations to estimate option **Greeks** with finite differences—specifically, arc derivatives. Those results showed how option values respond to stock price (**Delta** and **Gamma**), volatility (**Vega**), and time to expiration (**Theta**), as well as how those effects reinforce or offset one another.

We carried that same lens into classic option strategies, focusing on how each position shapes risk through its **Greeks**..
