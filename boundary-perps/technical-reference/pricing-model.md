# Pricing Model

This page describes the technical pricing model for Vanilla Boundaries. The accepted onchain quote remains the binding value for every position.

## Price Basis

All quoting, validation, position marking, and settlement use the underlying asset's HyperCore mark price.

Let:

* `S` be the current mark price.
* `U` be the upper boundary.
* `L` be the lower boundary.
* `p` be the probability of the chosen boundary crossing first.

Using the launch model's linear touch-probability approximation:

```text
Upper-first p = (S - L) / (U - L)
Lower-first p = (U - S) / (U - L)
```

The contract caps the probability used for marking to the interval `[0, 1]`.

## Fair Payout

Ignoring costs, the fair gross payout is:

```text
fair payout = stake / p
```

This is equivalent to pricing the position as a standalone perpetual that uses the stake as isolated margin, places liquidation at the non-chosen boundary, and places take profit at the chosen boundary. The replication is a pricing device only. The protocol hedges the net book rather than creating one hedge for every user position.

## Quoted Payout

The Upfront Fee is taken from the stake at open. The rest is scaled by the chosen outcome's probability to give the implied value at target:

```text
stake after fee = stake - upfront_fee
implied value at target = stake after fee / p
payout at target = implied value at target - spread
```

The Upfront Fee is the 1% protocol fee plus the Hyperliquid taker fee on the hedge, charged twice (open and close). It is kept whatever the outcome.

The Spread is only collected when the position is in profit. A position that resolves at the non-chosen boundary pays no Spread.

### Spread

The Spread is fixed at open and includes:

* **Skew:** a charge if the position adds to the book's imbalance, or a discount if it reduces it.
* **Estimated funding:** the expected funding cost of the hedge over the position's life.
* **Estimated slippage:** for opening and closing the hedge.
* **LP fee:** a fee paid to the liquidity pool.

Skew is priced on the normalized book imbalance before and after the position:

```text
skew = lambda * (I_post^2 - I_pre^2)
I = underlying net hedge notional / capacity
capacity = c * max_book_leverage * NAV
```

The discount from a position that reduces imbalance can make its quote better than the standalone fair payout.

Estimated funding uses the position's expected life:

```text
E[tau] approximately equals d_up * d_down / sigma^2
```

Where:

* `d_up` is the fractional distance from the mark to the upper boundary.
* `d_down` is the fractional distance from the mark to the lower boundary.
* `sigma` is the configured daily volatility for the asset.
* `tau` is measured in days.

## Early Close

An early close starts from the position's implied value now:

```text
implied value now = current chosen-outcome probability * implied value at target
profit now = implied value now * 0.99 - stake after fee
```

If the position is in profit, a share of the Spread is charged in proportion to how far it is toward target:

```text
spread share = spread * profit now / (implied value at target - stake after fee)
```

At a loss or break-even, the spread share is zero.

The early-close fee is 1% of `implied value now - spread share`. The user receives:

```text
received = implied value now - spread share - early-close fee
```

No other charge is applied at close. Opening and closing straight away costs about the Upfront Fee plus the 1% early-close fee.

## Quote Acceptance

The initial quote is indicative. During acceptance, the contract:

1. Reads the current mark and book state.
2. Revalidates every position constraint.
3. Recomputes the binding payout.
4. Compares it with the user's `minPayout`.
5. Reverts if the new payout is below `minPayout`.

The accepted payout is fixed as the book's recorded liability for the life of the position. A last-resort socialized-loss adjustment can reduce the final amount paid if the book becomes insolvent.

## Leverage Padding

The protocol may optionally quote a position whose non-chosen boundary implies leverage above the venue limit. In that case, the LP buffer supplies additional hedge margin beyond the user's stake.

Leverage padding changes which boundary configurations are eligible. It does not change the payout formula. The amount of permitted padding is controlled by a configured cap and may be zero.
