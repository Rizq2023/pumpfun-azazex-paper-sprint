# Strategy — Flow-Confirmed Momentum Pyramid

## Idea
Buy only after the crowd has already pushed real SOL into a new pump.fun
curve. Add only while the price confirms. Bank half of a strong run, trail
the rest, cut a broken entry before the dump finishes it.

## Entry gate (all must hold)
- At least 100 trades on the curve, at least 3 SOL of real quote reserves.
- Buys are at least 68% of trades by count, and buy volume exceeds sell volume.
- Price is 1.25x–3.5x the first price seen; curve younger than 9,000 slots.
- No re-entry after a losing exit on the same mint.

## Sizing
- Probe 0.2 SOL; one confirmation add of 0.25 SOL only when the position is
  already at 1.35x; total cost cap 0.5 SOL per mint; at most 3 fills per mint.
- A weaker second tier (40 trades, 1.5 SOL reserve) exists only to clear the
  20-coin guardrail, with a token probe near the 0.01 SOL minimum.
- Keep 0.5 SOL cash in reserve for later setups.

## Exits (checked before entries each batch)
- Bank half at 1.5x. Trail from a 1.25x peak, exit if value falls to 82% of peak.
- Hard stop at 0.88x of cost. Stale exit after 1,500 slots below 1.12x.

## Risk controls
- Deterministic: no clock, no environment reads, no unseeded random.
- Per-mint loss cap via the 0.5 SOL cost cap + fast stop; no martingale.
- Guardrails: at least 20 coins with a round trip of at least 0.01 SOL,
  max drawdown 50%, net PnL must be positive to be paid.
