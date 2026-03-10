# CRR Binomial Tree Option Pricing

Numerical implementation of the **Cox–Ross–Rubinstein (CRR) binomial tree model** for pricing European options.

The project demonstrates how a **discrete-time asset pricing model** approximates the continuous-time **Black–Scholes framework**.

A full derivation and implementation can be found in the accompanying Jupyter notebook.

---

## Overview

This repository implements the **CRR binomial tree model** for pricing European options under the **risk-neutral framework**.

The model represents the evolution of a stock price through a recombining tree where the asset moves **up** or **down** at each time step.

The project includes:

- construction of the binomial stock price tree
- option pricing via **backward induction**
- comparison with the **Black–Scholes analytical price**
- numerical analysis of the **convergence of CRR to Black–Scholes**

---

## Mathematical Framework

The stock price evolves according to

$$
S_{n+1} =
\begin{cases}
uS_n & \text{(up move)} \\
dS_n & \text{(down move)}
\end{cases}
$$

where

- \(u\) = up factor  
- \(d\) = down factor  
- \(n = 0,1,\dots,N\)

To avoid arbitrage opportunities, the model requires

$$
d < e^{r\Delta t} < u
$$

Under this condition we can define the **risk-neutral probability**

$$
q = \frac{e^{r\Delta t}-d}{u-d}.
$$

---

## Risk-Neutral Pricing

Under the risk-neutral measure \(Q\), the discounted stock price is a martingale:

$$
E^Q[S_{n+1} | \mathcal{F}_n] = e^{r\Delta t} S_n.
$$

The price of a derivative with payoff \(f(S_T)\) is therefore

$$
V_0 =
e^{-rT}
\mathbb{E}^Q[f(S_T)].
$$

---

## Backward Induction

The CRR model allows option pricing using a **recursive backward algorithm**.

At each node:

$$
V_n =
e^{-r\Delta t}
\left(
q V_{n+1}^{up}
+
(1-q) V_{n+1}^{down}
\right)
$$

**Procedure**

1. Build the stock price tree.
2. Compute the option payoff at maturity.
3. Work backwards through the tree to compute the option price today.

---

## Closed-Form Binomial Pricing

Using the binomial distribution, the CRR price can also be written as

$$
V_0 =
e^{-rT}
\sum_{k=0}^{N}
\binom{N}{k}
q^k(1-q)^{N-k}
f(S_0 u^k d^{N-k}).
$$

For a European call option

$$
f(S_T) = \max(S_T - K,0).
$$

---

## Convergence to Black–Scholes

Using the CRR parameterization

$$
u = e^{\sigma\sqrt{\Delta t}}, \qquad
d = e^{-\sigma\sqrt{\Delta t}}, \qquad
\Delta t = \frac{T}{N}
$$

as the number of time steps increases

$$
N \to \infty
$$

the binomial distribution converges to a normal distribution.

Consequently

$$
\log S_T
\sim
N\left(
\log S_0 + (r-\tfrac{1}{2}\sigma^2)T,\,
\sigma^2T
\right).
$$

Thus the stock price becomes **lognormally distributed**, matching the Black–Scholes model.

---

## Numerical Experiment

The notebook computes option prices using the CRR tree for increasing values of \(N\).

The results show that:

- the binomial price converges to the **Black–Scholes price**
- convergence improves as the number of time steps increases

A convergence plot is included in the notebook.

---

## Implementation Features

- Stock price tree construction
- Backward induction pricing algorithm
- Closed-form binomial pricing
- Black–Scholes benchmark comparison
- Convergence visualization

---

## References

- Cox, J. C., Ross, S. A., & Rubinstein, M. (1979). *Option Pricing: A Simplified Approach*. Journal of Financial Economics.
- Shreve, S. E. (2004). *Stochastic Calculus for Finance I: The Binomial Asset Pricing Model*. Springer.
- Hull, J. C. (2018). *Options, Futures, and Other Derivatives* (10th ed.). Pearson.
