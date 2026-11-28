## 1. Introduction

A user who wants to swap one token for another has two broad options. The 
first is a **direct on-chain swap**: an aggregator or router finds a route 
through on-chain liquidity, and the user signs and submits a transaction that 
executes it. The second is an **intent**: the user signs a message describing 
the desired outcome ("sell amount x of token A for at least y of token B"), 
and a third party fills the trade.

Intent-based protocols promise better prices than direct swaps. Their argument
rests on three advantages the third party has over an individual user: (1) it 
can source liquidity off-chain, from its own inventory or centralized exchanges, which
is often deeper than on-chain pools; (2) it can settle many orders in a single transaction,
lowering the gas cost per order; and (3) it can match orders against each other (coincidence of wants), 
avoiding pool fees and price impact. In practice the last advantage is rare: in
2026 CoW Protocol settled 2.56 million orders in 2.34 million settlements across five
chains, about one order per settlement on Ethereum and BNB Chain [[1]](#ref-1), so most
batches have no counterparty to match against, and the gas savings from batching
are small for the same reason. Intents also shield users from front-running, including sandwich 
attacks, since the user never broadcasts a swap to the public mempool; settlement transactions 
can still be attacked, but the loss falls mainly on the third party. On the other hand, 
the user delegates execution to agents with an information advantage. The third party 
can keep part of the price improvement as profit, and an order that waits to be filled 
gives it a free option on the price movement in the meantime. As a result, the user may
not benefit from the better execution the third party achieves, and may end up
worse off than with a direct swap.

At the same time, direct routing keeps improving: DEXs increasingly route through
each other's liquidity, and builder-integrated solvers re-optimize routes against
the actual block state and combine routes from multiple aggregators. Any advantage
of intents must therefore be measured against a moving baseline.

This work asks a single question: **do intent-based executions give users a
better price than a direct on-chain swap, net of gas and fees?** We take the best
available direct route as the baseline and compare atomic spot swaps under a range
of conditions.

## 2. Background

### 2.1 Direct routing

A user sells $q$ units of token $A$ for token $B$. A router splits the trade
across paths $j = 1, \dots, n$ through on-chain venues: AMM pools, oracle-based
AMMs, on-chain order books. Let $F_j(\Delta; s)$ be the amount of $B$ received
for sending $\Delta$ of $A$ along path $j$ when the chain is in state $s$,
before gas, and $G_j$ the gas cost of using path $j$. Gas is paid separately in
the chain's native token; we convert it into units of $B$ at the market price,
so that direct swaps are comparable with intents, where the third party pays gas
and recovers it through the price. The routing problem is

$$
V_d(s) = \max_{\Delta,\, z} \; \sum_{j=1}^{n} \big( F_j(\Delta_j; s) - G_j z_j \big)
\quad \text{s.t.} \quad
\sum_{j=1}^{n} \Delta_j = q, \qquad
0 \le \Delta_j \le q\, z_j, \qquad
z_j \in \{0, 1\}.
$$

where $z_j \in \{0, 1\}$ indicates whether path $j$ is used; its gas cost is
paid only if it is. The value $V_d(s)$ is the best net output of a direct swap
in state $s$.

The formulation does not depend on the venue type: any venue enters only through
its output function $F_j$. Without gas ($G_j = 0$) the problem is convex
whenever every $F_j$ is concave in $\Delta$, that is, whenever each additional
unit sold along a path yields no more than the previous one. This holds for all
constant function market makers [[2]](#ref-2). For example, for a
constant-product pool with reserves $(x, y)$ and fee $f$,

$$
F(\Delta) = \frac{y\,(1-f)\,\Delta}{x + (1-f)\,\Delta}.
$$

It also holds for on-chain order books, where each price level is worse than the
previous one, and typically for oracle-based AMMs.

With a fixed gas cost per path the problem becomes mixed-integer
[[3]](#ref-3): on small trades an extra path may cost more in gas than it
saves in price impact, while on large trades splitting across many paths pays
off. Production aggregators solve this problem heuristically.

The problem is defined over pools, not venues: a pool of another DEX is just
another path $j$. Aggregators have always solved it over all available pools;
some DEXs now do the same, routing swaps through competitors' liquidity
[[4]](#ref-4). For the best direct route this changes nothing, but
it narrows the gap between a swap on a single DEX and an aggregated one.

A more substantive change concerns the state $s$ in which the route is computed.
A conventional aggregator computes the route at quote time, in state $s_t$, but
the transaction executes later, in state $s_e$. Builder-integrated solvers
[[5]](#ref-5) recompute the route against the actual state of the block in which the
swap lands. Writing $x^*(s)$ for the optimal route in state $s$ and
$v(x; s)$ for its value,

$$
V_{\text{in-block}} = V_d(s_e) = \max_x v(x; s_e) \;\ge\; v\big(x^*(s_t);\, s_e\big) = V_{\text{stale}}.
$$

The difference is the cost of a stale quote; it grows with volatility and with
the delay between quote and inclusion. The same argument covers combining routes
from several aggregators: the best of a set of candidate routes is at least as
good as each of them. Because this advantage appears only at execution, it is
invisible in quote snapshots taken in a single state $s_t$.

## References

<a id="ref-1"></a>[1] Bitquery Research. *CoW Swap Solver Auctions: The \$23.3B Market Settling
Your Swap.* 2026. [bitquery.io](https://www.bitquery.io/investigations/cow-swap-solver-auctions)

<a id="ref-2"></a>[2] G. Angeris, T. Chitra, A. Evans, S. Boyd. *Optimal Routing for Constant
Function Market Makers.* ACM EC 2022. [arXiv:2204.05238](https://arxiv.org/abs/2204.05238)

<a id="ref-3"></a>[3] C. Escudero, F. Lara, M. Sama. *Optimal Routing across Constant Function
Market Makers with Gas Fees.* 2026. [arXiv:2603.02844](https://arxiv.org/abs/2603.02844)

<a id="ref-4"></a>[4] Uniswap Labs. *Aggregator Hooks Are Live.* 2026.
[blog.uniswap.org](https://blog.uniswap.org/aggregator-hooks-are-now-live)

<a id="ref-5"></a>[5] Propeller Heads. *Fynd: real-time DeFi routing engine built on Tycho.*
[github.com/propeller-heads/fynd](https://github.com/propeller-heads/fynd)
