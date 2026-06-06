# Sustaining the Value Curve

## Problem framing

You did the hard work. You mapped buyer utility, set a strategic price, hit your target cost, and won over your stakeholders. The strategy canvas shows a divergent value curve that makes the competition irrelevant. The launch succeeds. Then, slowly, it begins to erode — not from a competitor's frontal attack, but from inside, one reasonable-sounding concession at a time.

A blue ocean strategy is not realized at a single moment. The Joint Strike Fighter (JSF F-35), used as a strategy example in the book, spanned roughly ten years from conception to realization (to 2010). _(illustrative; source: ch07 note 4)_ Over a horizon that long, leadership changes, branches and partners come and go, and the original strategic profile is handed from people who designed it to people who merely inherited it. The pain a practitioner hits is this: **the agreed value curve gets diluted before it is ever fully realized.**

The Rails-developer instinct here would be to "just accommodate the request" — to bolt on one more option because a stakeholder asked nicely. That instinct is exactly the trap. The trigger that should prompt you to stop and hold the line is the phrase *"just a little more."* When you hear it repeatedly, you are no longer executing a strategy; you are negotiating it away.

## Holding the value curve

**Holding the value curve** is the ongoing challenge of adhering to the strategic profile agreed to in the strategy canvas as leadership changes over time, so the strategy is not diluted before realization. _(source: ch07 note 4)_

The strategy canvas is not a launch document you file away. It is the contract every stakeholder signs up to. Once a divergent value curve is agreed — which factors to *eliminate*, *reduce*, *raise*, and *create* — that profile becomes the standard against which every subsequent request is judged. The discipline is not in drawing the curve. It is in refusing to redraw it quietly, deal by deal, after the ink is dry.

The governing principle is direct: **to sustain a blue ocean strategy over time, each stakeholder must adhere to the strategic profile agreed to in the strategy canvas and resist customization creep.** Customization bargaining balloons costs and blurs the value curve, undermining the original strategy. _(source: ch07 note 4)_

Note the win-win framing that makes this work. A divergent value curve makes the competition irrelevant precisely *because* it is sharp — it offers leaps in value on the few factors that matter while stripping out the factors the industry over-serves. Blur the curve and you forfeit both halves of the bargain: costs climb (you no longer eliminate and reduce) and differentiation fades (you no longer create and raise). The strategy collapses back toward the industry average, the very red-ocean position it was built to escape.

## The defense deal spiral

The **defense deal spiral** is the trap of behind-the-scenes bargaining for "just a little more" customization that leads to ballooning costs and a resultant blurred value curve. _(source: ch07 note 4)_

It is called a *spiral* because each concession lowers the cost of the next. Once one branch or partner secures a bespoke tweak, the next request looks reasonable by comparison, and saying no gets harder. No single deal looks like a strategic error. The damage is cumulative and only visible when you re-plot the value curve months later and discover it has flattened toward the industry norm.

### Signals you are in the spiral

Watch for these early warning signs:

- Repeated requests for **"just a little more"** customization.
- **Ballooning costs** that no longer trace cleanly back to the target cost you set.
- A **blurred value curve** — the profile on the strategy canvas drifting toward the competition's shape rather than diverging from it.

### The fix

Ensure each branch or stakeholder adheres to the strategic profile agreed in the strategy canvas. Treat maintaining the value curve as an *ongoing mission* and do not relax. _(source: ch07 note 4)_ The strategy canvas remains the arbiter: a request that does not fit the agreed profile is not a small favor to be granted off the record — it is a proposal to change the strategy, and it must be evaluated as one, in the open, against the original divergence and target cost.

## When to apply this guidance

**Apply it when:**

- A blue ocean strategy has a long conception-to-realization horizon, so leadership and stakeholders will turn over before the strategy is fully realized (as in the JSF F-35 example).
- Multiple branches, partners, or stakeholders can independently request changes to the offering.
- You start hearing "just a little more" and seeing costs drift above the target cost.

**This guidance does not apply when:**

- You are still *designing* the strategy and the value curve is not yet agreed — divergence and creation are the goal at that stage, not preservation. Use the strategic-sequence work first.
- A genuine, market-wide shift in buyer utility calls for a deliberate, openly re-agreed redraw of the strategy canvas. Holding the value curve means resisting *quiet erosion*, not refusing all strategic evolution. The test is whether the change is a behind-the-scenes deal or an explicit, collective re-commitment.

## Illustrative example: customization creep as cost creep

The mechanism is easiest to see when you treat the value curve as the spec and each "just a little more" deal as an off-spec amendment:

```yaml
# The agreed strategic profile (the strategy canvas contract)
value_curve:
  eliminate: [factors the industry over-serves]
  reduce:    [factors above what buyers need]
  raise:     [factors below the industry standard]
  create:    [factors the industry has never offered]
target_cost: set_by_working_back_from_strategic_price

# The defense deal spiral — each amendment looks harmless in isolation
amendments:
  - branch_a: "just a little more customization"   # cost += small
  - branch_b: "just a little more, like branch_a"  # cost += small
  - branch_c: "just a little more, like branch_b"  # cost += small
# Result: ballooning costs; value curve blurred toward the industry average

# The fix: every amendment is judged against value_curve, in the open.
# If it does not fit the agreed profile, it is rejected — not granted off the record.
sustaining_rule: "adhere to the agreed strategic profile; resist customization creep"
```

The point of the snippet is structural, not technical: when the agreed value curve is the single source of truth, a creeping request is *localized* — it shows up as one amendment to evaluate and reject — rather than spreading silently through a dozen private deals that no one ever plots together until the strategy has already eroded.

## Related references

- [strategic-sequence.md](../core/strategic-sequence.md) — how buyer utility, strategic price, and target cost set the profile you must later hold.
- [strategic-pricing-and-target-cost.md](strategic-pricing-and-target-cost.md) — the target cost that customization creep balloons past.
- [adoption-and-fair-process.md](adoption-and-fair-process.md) — how fair process secures the stakeholder commitment that holding the value curve depends on.
- [../anti-patterns.md](../anti-patterns.md) — the consolidated catalog, including the defense deal spiral.
- [make-competition-irrelevant.md](../core/make-competition-irrelevant.md) — why a blurred curve drifts back toward the competition you were trying to escape.
- [plan-adoption.md](../../../../commands/plan-adoption.md) — prepare a fair-process adoption plan so stakeholders commit to the agreed profile.
