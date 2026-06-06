# Strategic Pricing and Target Cost

## Problem framing

You have nailed buyer utility and set a strategic price that captures the mass of target buyers. Now the trap springs: the price is fixed by what buyers will pay, not by what your costs happen to be. A Rails-minded operator's instinct is to price up from cost — tally what the offering costs to build, add a margin, and quote the result. In a blue ocean that logic is fatal. If you build the business model first and price second, you either overshoot the strategic price (and lose the mass market) or accept a thin, unsustainable margin.

Blue ocean strategy inverts the arithmetic. You begin with the strategic price, deduct the profit margin you require, and arrive at the **target cost** — the cost figure the business model must hit, not negotiate. The discipline that follows is the work of closing the gap between where your costs sit today and where the target says they must land.

_source: ch02 §Pricing Innovation_

## Working backward to the target cost

The **target cost** is "the cost figure a company arrives at by beginning with its strategic price and deducting its target profit margin." The two inputs are fixed before you look at your own cost structure:

- **Strategic price** — the price point you start from; the price required to win the mass of target buyers.
- **Target profit margin** — the margin you deduct from the strategic price to arrive at the target cost.

This reversal matters because it imposes the discipline of value innovation: cost is something you engineer down to a number the market has already set, not a floor you mark up from. Companies hit the target through three successive levers — streamlining and cost innovation, partnering, and (when those fall short) pricing innovation.

## Lever 1 — Streamlining and cost innovation

The first move is to redesign the business model itself so cost falls without compromising the strategic profile. This is cost innovation, not cost-cutting at the margin: rethinking how the offering is produced, delivered, and supported so that whole categories of cost disappear. The aim is to reach the target cost from the inside before you reach outward for help.

## Lever 2 — Partnering

When streamlining alone cannot close the gap, turn to **partnering**: "collaborating with others to secure needed capabilities at low cost rather than building or doing everything in-house." Partnering lets a company "secure capabilities and economies cost-effectively through partners to hit the cost target without compromising strategic price."

The error partnering corrects is the build-everything reflex — the assumption that hitting the target cost means owning every step. Where another party already has the capability, the asset, or the scale, partnering buys it in at a fraction of what building it in-house would cost, and the saved cost goes straight toward the target.

_source: ch02 §Partnering; ch11 index entries 'partnerships' and 'target costing'_

## Lever 3 — Pricing innovation

When the target cost "cannot be met despite all efforts to build a low-cost business model," the company turns to **pricing innovation** to profitably meet the strategic price. Pricing innovation is the third lever — a different way of charging for the offering (subscriptions, leasing, time-shares, usage models) that lets you hit the strategic price profitably even when unit cost will not come down far enough.

Crucially, pricing innovation is not only a rescue lever. It "can be pursued even when the target cost can be met" — it is an additional option, not just a fallback. NetJets' fractional-ownership model, which sold shares of a jet rather than the whole aircraft, is an _illustrative_ example of pricing innovation expanding the reachable market.

_source: ch02 §Pricing Innovation_

## The hit-target-cost workflow

The book's workflow for hitting the target cost runs straight through the three levers in order:

1. Begin with the strategic price.
2. Deduct the target profit margin to arrive at the target cost.
3. Apply streamlining and cost innovations to reach the target cost.
4. Apply partnering to reach the target cost.
5. If the target cost still cannot be met, turn to pricing innovation to profitably meet the strategic price.

_source: ch02 §Pricing Innovation_

The `../../../../commands/hit-target-cost.md` command walks this sequence as an interactive exercise.

```yaml
# Hitting the target cost — work backward, then close the gap
strategic_price:        # price that wins the mass of target buyers
target_profit_margin:   # margin you require, deducted from price
target_cost:            # = strategic_price - target_profit_margin

close_the_gap:
  - lever: streamlining_and_cost_innovation   # redesign the model from within
  - lever: partnering                         # buy capability cheaply, don't build
  - lever: pricing_innovation                 # if cost still won't meet target,
                                              # change HOW you charge to hit the
                                              # strategic price profitably
```

## When to use / When NOT to use

**Use this sequence when** you are building the low-cost business model that must support an already-set strategic price — that is, when the strategic price and target profit margin are fixed and your job is to engineer cost down to the target.

**Turn to pricing innovation when** the target cost cannot be met despite all efforts to build a low-cost business model, when you want to profitably meet the strategic price, or as an additional option even when the target cost can be met.

**Do NOT** price up from your existing cost structure, and do NOT relax the strategic price to accommodate costs you were unwilling to innovate away — that abandons the mass market the strategic price was set to capture. The levers exist precisely so the price stays fixed while the cost moves.

_source: ch02 §Pricing Innovation; decision rule ch02 §Pricing Innovation_

## Related references

- [Strategic Sequence](../core/strategic-sequence.md) — where strategic price and target cost sit in the utility → price → cost → adoption sequence.
- [Value Innovation](../core/value-innovation.md) — the win-win game that target costing serves.
- [Adoption and Fair Process](adoption-and-fair-process.md) — the step that follows a viable cost model: overcoming stakeholder resistance.
- [Anti-Patterns](../anti-patterns.md) — the traps of cost-plus pricing and relaxing the strategic price.
- [Hit Target Cost command](../../../../commands/hit-target-cost.md) — run the workflow above interactively.
