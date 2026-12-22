# Universal Completion and the Cost of Superhedging

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Universal_Completion_and_Superhedging.pdf) · [LaTeX source](Universal_Completion_and_Superhedging.tex)

A seller who must trade the same strategy under every volatility model can need one dollar for a claim whose expected exercise payoff under any individual model is at most 1/m of a dollar. Here m is any integer at least two. The variance rate stays between one and two, and the payoff has Lipschitz paths in time.

This paper answers the completed-filtration formulation of [MathFinLib MF-OP-010](https://github.com/formal-applied-math/mathfinlib/issues/546). The payoff can use universally measurable functions of realized variances. [Rodrigues](https://arxiv.org/abs/2506.14553) and the [earlier irregular-payoff paper](https://github.com/ffxrqyzby954-create/Robust-Hedging-of-American-Options-with-Irregular-Payoffs) impose measurability before completion. The distinction is essential.

| Result | Location |
| --- | --- |
| The largest expected payoff is 1/m, the minimum hedge costs one and the robust Snell values fail to aggregate at a single date. | Theorem 1.1 and Section 5 |
| Exact prices for a family of variance claims and an attaining strategy | Theorem 2.1 and Section 3 |
| A necessary and sufficient condition for aggregation at the intermediate date | Theorem 4.1 |
| Equality of prices with a minimum hedge can hold even when aggregation fails. | Corollary 5.3 |

The construction uses ordinary ZFC and non-Borel sets. It addresses the mathematical scope of the pricing result. It gives no evidence for such a price discrepancy in exchange-traded contracts.

## Build

Run `latexmk -pdf Universal_Completion_and_Superhedging.tex` with a current TeX Live installation. The bibliography is included in the source.

