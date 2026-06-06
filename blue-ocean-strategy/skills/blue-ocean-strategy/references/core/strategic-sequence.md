# The Strategic Sequence

## Problem framing

You have a brilliant idea for a blue ocean. Now what? The common mistake is to lead with what you can build cheaply, or with a clever technology, and only later wonder whether buyers want it, whether they'll pay the price, and whether the organization can deliver it. That sequence breeds expensive failures: products nobody adopts, prices the mass of buyers can't afford, cost structures that bleed margin, and internal resistance that sinks an otherwise unbeatable model.

Blue ocean strategy fixes this by imposing a **strategic sequence**: validate buyer utility first, set a strategic price second, work back to a target cost third, and clear adoption hurdles last. Each step is a pass/fail gate. Move forward only when the answer is yes; loop back and rethink when it's no. The result, when all four gates pass, is **value innovation** — a business model built in the sequence of exceptional utility, strategic pricing, and target costing.

_source: ch02 §Get the Strategic Sequence Right_

## The four gates, in order

### 1. Buyer utility

Does your offering deliver exceptional utility to buyers? Is there a compelling reason for the mass of people to buy it? If not, there is no blue ocean potential — park the idea or rethink it until the answer is yes. Utility comes first because no amount of pricing or cost cleverness rescues an offering buyers don't want.

### 2. Strategic price

Is your offering priced to attract the mass of target buyers so they have a compelling ability to pay? Strategic price is not a price you back into from costs — it's the price that captures the mass of buyers and makes your offering hard to imitate. You set it from the buyer's side of the equation, deliberately, before you know your costs.

### 3. Target cost

Can you produce your offering at the target cost and still earn a healthy profit margin? The **target cost** is the figure you arrive at by beginning with your strategic price and deducting your target profit margin. This is the inverse of conventional pricing, which starts from cost and adds a margin. Here, price and margin are fixed first; cost must conform.

> The target cost is the cost figure a company arrives at by beginning with its strategic price and deducting its target profit margin. Companies hit this target through streamlining/cost innovations and partnering.

_source: ch02 §Pricing Innovation_

Three levers close the gap to the target cost, in order:

- **Streamlining and cost innovations** — redesign operations and eliminate cost the offering doesn't need.
- **Partnering** — collaborate with others to secure needed capabilities and economies at low cost rather than building everything in-house. _source: ch02 §Partnering; ch11 index "target costing, partnerships and, 133–134"_
- **Pricing innovation** — the lever a company turns to when the target cost cannot be met despite all efforts to build a low-cost business model, used to profitably meet the strategic price. It can be pursued even when the target cost can be met.

The principle is firm: when the target cost cannot be met despite all efforts to build a low-cost business model, turn to pricing innovation to profitably meet the strategic price. _source: ch02 §Pricing Innovation_ For the mechanics of all three levers, see [strategic-pricing-and-target-cost.md](../topics/strategic-pricing-and-target-cost.md).

### 4. Adoption

What are the adoption hurdles in actualizing your business idea? Are you addressing them up front? **Adoption** is the final step, in which a company overcomes the fear and resistance a blue ocean idea provokes among its three main stakeholders — **employees, business partners, and the general public**. An unbeatable business model is not enough to guarantee commercial success if stakeholder resistance is not addressed.

The book is blunt about the cost of skipping this gate: before investing in a new idea, the company must first overcome stakeholder fears by educating the fearful, because the idea threatens the status quo. Failure to engage employees early can be expensive — Merrill Lynch's stock dropped 14 percent (illustrative) when it disclosed plans for online brokerage without first defusing employee fears. _source: ch02 §Employees; §From Utility, Price, and Cost to Adoption_ The full playbook of fair process lives in [adoption-and-fair-process.md](../topics/adoption-and-fair-process.md).

## Why the order matters

Each gate is sequenced so that a failure surfaces before you've spent money downstream. Lead with cost and you may build something cheap that nobody wants. Lead with technology and you may dazzle without delivering buyer utility. The sequence forces the cheap questions first and the expensive commitments last. Unlike conventional technology innovation, value innovation built this way is **based on a win-win game among buyers, companies, and society** — buyers get exceptional utility at an accessible price, the company earns a healthy margin, and society benefits from the demand the model unlocks. _source: ch02 §Get the Strategic Sequence Right_

## When to use / When NOT to use

**Use the strategic sequence when:**
- You are pressure-testing a blue ocean idea before committing investment.
- You want a disciplined way to decide whether to proceed, rethink, or abandon an idea.
- You need to convert a value proposition into a sustainable, profitable business model — not just a clever product.

**Do not use it as:**
- A cost-plus pricing routine. The sequence deliberately fixes strategic price before cost; reversing that order collapses it back into competition-centered thinking.
- A one-time checklist. Each "no" loops you back to an earlier gate. Treat it as iterative.
- A substitute for the adoption step. Passing utility, price, and cost still leaves you exposed if stakeholder resistance is not addressed before launch.

## Code example: the sequence as a decision gate

```yaml
strategic_sequence:
  - gate: buyer_utility
    test: "Is there exceptional utility and a compelling reason to buy?"
    on_no: "Rethink until yes; no blue ocean potential otherwise."
  - gate: strategic_price
    test: "Is the price accessible to the mass of target buyers?"
    on_no: "Reset the price to capture the mass of buyers."
  - gate: target_cost
    # target_cost = strategic_price - target_profit_margin
    test: "Can we profit at the target cost?"
    levers: [streamlining_cost_innovation, partnering, pricing_innovation]
    on_no: "Apply levers in order; if still unmet, turn to pricing innovation."
  - gate: adoption
    test: "Are adoption hurdles addressed for all three stakeholders?"
    stakeholders: [employees, business_partners, general_public]
    on_no: "Educate the fearful via fair process before launch."
result_when_all_pass: value_innovation   # win-win among buyers, company, society
```

## Related references

- [value-innovation.md](value-innovation.md) — the cornerstone the sequence is built to produce
- [make-competition-irrelevant.md](make-competition-irrelevant.md) — why strategic price is set from buyers, not rivals
- [strategic-pricing-and-target-cost.md](../topics/strategic-pricing-and-target-cost.md) — the three levers for hitting the target cost
- [adoption-and-fair-process.md](../topics/adoption-and-fair-process.md) — clearing the fourth gate with the three stakeholders
- [noncustomers-and-alternatives.md](../topics/noncustomers-and-alternatives.md) — sizing the buyer utility and mass-of-buyers tests
- [../../../../commands/hit-target-cost.md](../../../../commands/hit-target-cost.md) — work backward from strategic price to target cost
- [../../../../commands/plan-adoption.md](../../../../commands/plan-adoption.md) — build a fair-process adoption plan
