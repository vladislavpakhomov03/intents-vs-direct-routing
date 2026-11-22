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
avoiding pool fees and price impact. Intents also shield users from front-running, including sandwich 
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