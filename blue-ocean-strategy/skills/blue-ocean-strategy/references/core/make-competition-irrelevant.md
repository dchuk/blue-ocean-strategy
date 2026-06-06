# Making the Competition Irrelevant

## Problem framing

You sit down to plan next year's strategy and reach, almost by reflex, for the competitor benchmark. What are the leaders charging? What features do they ship? Where are we behind, and what would it take to catch up and pull ahead? This is the natural posture of a practitioner under pressure — and it is a trap.

A focus on benchmarking and beating the competition leads to imitative, not innovative, approaches to the market. When everyone races against everyone else by watching what rivals do, the offerings converge. Convergence produces price pressure, and price pressure produces commoditization. You have worked hard and ended up looking like everyone else, only cheaper. _source: ch03 note 16, note 17_

The blue ocean answer is to stop playing that game. The formula for success is not to position against the competition but rather to go around it. Companies should strive to make the competition irrelevant by offering buyers a leap in value and reconceiving the existing industry model — not by out-benchmarking rivals on the terms the industry already accepts. _source: ch03 note 17_

## Why competition-centered strategy commoditizes

The structuralist view of strategy — for which Joe S. Bain is a forerunner — treats industry structure as given and asks how a firm should position itself within it. Inside that frame, strategy becomes a contest over a fixed pie. Michael Porter's productivity frontier curve captures the conventional dogma of that contest: the value-cost trade-off, the belief that a company must choose between differentiation and low cost. _source: ch03 note 21_

Two reinforcing trends make this contest progressively worse. Intensifying competition and accelerating commoditization mean that market creation is essential if firms are to grow. Holding position on a crowded frontier is not a growth strategy; it is a slow erosion. _source: ch03 note 2_

So the pain is real, but the diagnosis matters: the problem is not that your execution is weak. The problem is that you accepted the industry's existing definition of the problem and competed inside it.

## Value innovation versus value creation

It is tempting to reframe the goal as "creating value." But value creation is too broad a concept of strategy, because no boundary condition specifies *how* value should be created. Given that loose objective, companies tend to focus on incremental improvements at the margin — lowering costs by 2 percent, doing similar things in a modestly improved way. This creates some value, but it is insufficient to make a company stand out. _source: ch03 note 18_

Value innovation is sharper. It is a fundamental redefinition of the problem an industry focuses on, rather than finding solutions to existing problems. You cannot create value innovation by improving the same activities; you create it by **stopping old things, doing new things, or doing similar things in a fundamentally new way**. _source: ch03 note 18, note 22_

That distinction — redefining the problem rather than solving the inherited one — is what lets you go around the competition instead of meeting it head-on. For the foundational treatment of this idea, see [value-innovation.md](value-innovation.md); for how value innovation breaks the value-cost trade-off rather than honoring it, see [economic-foundations.md](economic-foundations.md).

## Going around, not against

To go around the competition is to reconceive the existing industry model so that the basis of comparison shifts. NetJets (illustrative) did not try to beat first-class commercial airlines or out-price whole-aircraft ownership; it reconceived business travel so that those comparisons no longer framed the buyer's decision. The competitors did not lose the race — the race they were running was made irrelevant.

A caution travels with this ambition. Going around the competition is not the same as pioneering beyond what buyers will accept. Market pioneering that shoots past what buyers are ready to accept and pay for fails badly: fewer than 10 percent of market pioneers became business winners, with more than 90 percent turning out to be business losers. The aim is a leap in value buyers are ready to accept and pay for — not novelty for its own sake. _source: ch03 note 19_

This is why making the competition irrelevant is disciplined by the strategic sequence: buyer utility first, then a strategic price the mass of buyers will pay. See [strategic-sequence.md](strategic-sequence.md).

## When to use / When NOT to use

**Use this stance when:**

- Your planning starts from competitor benchmarks and your offering is converging with rivals'.
- You see the signals of commoditization — price pressure, imitative feature races, shrinking margins on the same terms everyone competes on.
- Growth has stalled inside a defined industry and incremental improvement is not moving the needle.

**Do NOT mistake this for:**

- A license to ignore buyers. Going around the competition still requires a leap in value buyers will *accept and pay for*, not pioneering past their willingness. _source: ch03 note 19_
- Incremental "value creation" rebranded. A 2 percent cost reduction or a modestly improved version of the same activity is not value innovation. _source: ch03 note 18_
- Abandoning cost discipline. Value innovation pursues value *and* cost together; it does not honor the value-cost trade-off but it does not ignore cost either.

## Code examples

The distinction the chapter draws is best held as a decision rule:

```yaml
# Diagnostic: is this strategy competition-centered or value-innovating?
inputs:
  starting_point: "competitor benchmarks"     # red flag
  objective: "value creation (unbounded)"      # too broad -> incremental drift
signals_of_the_trap:
  - racing against competitors by watching what they do
  - price pressure
  - commoditization
  - imitative approaches to the market
fix: make the competition irrelevant
  by:
    - stop old things
    - do new things
    - do similar things in a fundamentally new way
  test: offer a leap in value buyers are ready to accept and pay for
  not: market pioneering beyond buyer acceptance   # >90% of pioneers lose
```
_source: ch03 note 17, note 18, note 19_

```ruby
# The same rule, stated as the question to ask before every plan
def strategy_posture(plan)
  if plan.benchmarks_competitors?
    :imitative # leads to price pressure and commoditization
  elsif plan.improvements_at_the_margin?
    :value_creation # creates some value, insufficient to stand out
  elsif plan.redefines_the_industry_problem? && plan.buyers_will_pay?
    :value_innovation # makes the competition irrelevant
  end
end
```

## Related references

- [value-innovation.md](value-innovation.md) — the cornerstone concept of redefining the industry problem.
- [strategic-sequence.md](strategic-sequence.md) — the discipline that keeps a value leap within buyer acceptance and a viable price.
- [economic-foundations.md](economic-foundations.md) — why value and cost need not trade off.
- [noncustomers-and-alternatives.md](../topics/noncustomers-and-alternatives.md) — where new demand comes from once you stop fighting over existing customers.
- [anti-patterns.md](../anti-patterns.md) — the consolidated catalog of benchmarking, incremental creation, and overshooting traps.
- [strategy-advisor](../../../../agents/strategy-advisor.md) — review a plan against these traps.
