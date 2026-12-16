# Should-Cost Model: CNC-Machined 6061 Aluminium Bracket

An Excel model that estimates what a supplier's price per part **should** be for a small CNC-machined 6061 aluminium bracket, built up from material, machining, setup, SG&A and margin. A procurement team can use it to challenge a supplier's quote and to see which cost drivers are worth negotiating.

**Base case: about US$5.47 per part at an order of 500 parts.**

## Why I built it

Procurement teams often compare quotes without knowing what a part should cost. A should-cost model gives them a reference point: if a quote is far above it, they can ask which input explains the gap. I built this to learn how that reasoning works in practice, using a part simple enough to model end to end.

## The part and the assumptions

- Bracket cut from a 1.1" x 1.1" x 1.35" block of 6061 aluminium, with two slots. Stock weight is about 0.072 kg, calculated from the block volume and a density of about 2.70 g/cm3.
- Prices are in US$. All inputs have a low, base and high value on the `Inputs` sheet, each with its source or reasoning.

| Input | Base | Low to High | Source |
|---|---|---|---|
| Aluminium price | US$4.21/kg | 2.75 to 6.61 | Public bar and block listings; LME price of US$2.69/kg as a cross-check |
| Shop rate (charged) | US$57.50/hour | 40 to 75 | Online range for 3-axis CNC work; assumed to include SG&A and margin |
| SG&A | 18% of selling price | 16% to 29% | Micro-Mechanics and Proto Labs financial reports |
| Operating margin | 15% of selling price | 8% to 22% | Same reports; Proto Labs before R&D is about 15% |
| Cycle time | 5 minutes | 3 to 8 | My estimate, unverified |
| Setup time | 2 hours | 1 to 3 | My estimate, unverified |
| Batch size | 500 parts | 100 to 2,000 | Placeholder order quantity |

## How the price is built

1. **Cost rate** = charged shop rate x (1 - SG&A - margin). This strips the supplier's markup out of the published rate to get its own cost per machine hour.
2. **Aluminium** = stock weight x aluminium price (US$0.303).
3. **Machining** = cycle time in hours x cost rate (US$3.210).
4. **Setup** = setup hours x cost rate / batch size (US$0.154).
5. **Factory cost** = aluminium + machining + setup (US$3.668).
6. **Selling price** = factory cost / (1 - SG&A - margin) = **US$5.474**.

SG&A and margin are shares of the selling price (as they are in annual reports), so I divide by (1 - SG&A - margin) instead of multiplying the cost by a markup. Adding 33% on top of cost would give US$4.88; the correct same-base calculation gives US$5.47.

## What the sensitivity analysis shows

![Sensitivity chart](images/sensitivity-chart.png)

I moved each input from its low to its high value, one at a time, with everything else at base.

- **Cycle time, shop rate and batch size are the biggest drivers** (swings of about US$4.79, US$3.05 and US$1.09 per part). Machining is most of the cost.
- **Aluminium is under 6% of the price**, so its swing is only about US$0.42, even across a wide price range.
- **SG&A and margin look unimportant (about US$0.10 each).** That is a result of how the model is built: they are removed from the shop rate and added back at the end, so they only mark up the aluminium. This depends on the assumption that the published shop rate already includes them.
- **Batch size is the only major driver that lowers the price as it rises.** Going from 100 to 500 parts cuts the price by about 14%, but going from 500 to 2,000 cuts it by only about 3%.

## Using it against a quote

The `Goal-seek` sheet works backwards from a **hypothetical** US$6.50 quote. It finds the single input that would explain the gap: a shop rate of about US$69/hour, a cycle time of about 6.1 minutes, or an order of about 92 parts. Aluminium, SG&A, margin or setup time would have to take extreme values, so they are not credible explanations. In practice, that points to three questions for a supplier: what is your hourly rate, how many minutes per part, and what quantity does the quote assume?

## Workbook guide

| Sheet | Contents |
|---|---|
| `Overview` | Headline result, key findings, sheet guide and main limitations |
| `Inputs` | Every assumption (low, base, high), with sources |
| `Cost Build-up` | The step-by-step calculation and a check that the breakdown adds up |
| `Sensitivity Table` | Price at each input's low and high value, ranked by effect, with chart |
| `Goal-seek` | Which single input would explain a hypothetical quote |

Inputs are named cells (for example `Cycle_time`, `Shop_rate`), so formulas read in plain terms. Blue text marks typed-in assumptions, black marks formulas and green marks links to another sheet.

## Limitations

- **Cycle time and setup time are my own estimates and are unverified.** They drive the result, so they are the first inputs to check against a real quote.
- The shop rate comes from one online range and is assumed to include SG&A and margin.
- SG&A and margin come from two public companies (a Singapore build-to-print manufacturer and a US digital manufacturer), not from a real supplier of this part.
- The Low and High prices in the sensitivity table are pasted values and must be re-run if the base inputs change.
- The supplier quote in the Goal-seek sheet is hypothetical.
- Freight, duty, finishing and scrap are not modelled.

## What I would do next

- Get a real quote, or an instant-quote result for the same part, and compare it with the model.
- Replace the cycle-time and setup-time estimates with supplier or engineering data.
- Add freight and duty, and feed the result into a total-cost-of-ownership comparison across suppliers and countries.
- Add a buyer-side view of ordering and holding costs to choose an order size.
