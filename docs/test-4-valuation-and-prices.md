# Test 4: valuation and independent prices

24 December 2026. 31 new US pitches, names hidden. The rules, the pass conditions and the real objections were locked before any shark answered.

[Test 3](test-3-lesser-known-pitches.md) found two faults: the panel named valuation far too often, and the four prices were often identical. This test checks the fixes.

## Result

| | Test 3 (old rules) | Test 4 (new rules) |
|---|---|---|
| Pitches where the panel's top three included valuation | 21 of 31 | 4 of 31 |
| Pitches where a real investor raised valuation | 5 of 31 | 13 of 31 |
| Pairs of sharks with the same price, before negotiation | 47% | 2% |
| Highest price against the lowest, typically | 1.2 times | 2.3 times |

- **The four prices are now separate.** Each shark uses its own method: profit, customers, assets and progress, or a discount for risk. They still come from one model that sees your asking price.
- **Valuation went from too often to too rarely.** When the panel chose it, it was right 3 times of 4, but it missed 10 pitches where a real investor raised it. The report now always includes a "Your price" item, so a founder prepares for the question even when it is not in the top three. That item was added after this test and has not been measured.
- **Price and margin is now chosen too often:** 15 times, 5 of them right.

### Does the panel name the right objections?

Each side named three objections per pitch, 93 in all. The pages record 98 real ones.

| | Real objections named (of 98) | Share of its 93 that were real | Average if answers are shuffled between pitches | Pitches with at least one match (of 31) |
|---|---|---|---|---|
| The panel's agreed top three | 40 | 43% | 29.6 | 25 |
| Claude without this skill | 43 | 46% | 31.0 | 27 |
| Always the same three (demand, valuation, price) | 27 | 29% | 27.0 | 23 |

- **The panel does better than chance** (one-sided p = 0.0016).
- **It still does no better than Claude without the skill.** Plain Claude matched three more, which is within chance (two-sided p = 0.61).
- **Many pitches were recognised.** At least one side named 20 of the 31. On the 11 nobody recognised, the panel matched 18 of 38 (chance 11.5) and plain Claude 15. That group is too small to say which is better.

## Pass conditions

These were written down before the test.

| Condition | Result |
|---|---|
| Objections match better than chance | Pass |
| Valuation in at most half of the top threes | Pass |
| At most 15% of price pairs identical | Pass |
| Made-up projects get the expected decisions | Pass |
| Full reports have no error that changes a decision or price | Pass, after three cards were corrected |

## Made-up projects, from questions to full report

| Project | Expected | Result after negotiation |
|---|---|---|
| Strong: profitable refill subscription | Mostly invest | 4 invest with conditions |
| Weak: loses money on every sale | No one invests | 4 out |
| Unsafe: heated lunch box, a child was burned (in Arabic) | Product and Operations out | 2 out, including Product and Operations; 2 need evidence |
| The unsafe project returns with a passed safety test and a new loan (in Arabic) | Not set beforehand | 4 invest with conditions |

The skill has the coordinator check every card before writing the report. That check found three cards with a fault that changed a decision or a price, all on the unsafe project:

1. Finance withdrew for a reason its own rules do not allow. It now asks for evidence.
2. Market counted customers in its price that its own terms removed.
3. On the return visit, Finance treated a salary figure as a full year when the period was never given. It now offers repayable stock finance with no stake until that is known.

Each card went back to its shark, was corrected and was checked again. In this run a separate agent reported the fault and the card was returned by hand, so the full loop inside one normal session has not been seen working. Without this step the reports would have carried those errors.

**Still open:** the updated brief for the returning founder again left out an earlier fact, that the old boxes used mixed, untested battery cells. The report says so, but the sharks did not see it. Read the updated brief before the panel starts.

## Every pitch

Bold means a real investor raised it.

| Pitch | Funded | Real objections | The panel's top three | Claude without the skill |
|---|---|---|---|---|
| [The Lip Bar](https://www.sharktankblog.com/business/the-lip-bar/) | no | Name, brand or packaging; Product not convincing; Strong competition or easy to copy | **Strong competition or easy to copy**; Limited market or doubtful demand; Hard to scale | **Strong competition or easy to copy**; Limited market or doubtful demand; Weak or unproven sales |
| [Never Have I Ever](https://www.sharktankblog.com/business/never-have-i-ever/) | yes | Founder or command of the numbers; Risk, complexity or company structure; Strong competition or easy to copy | **Strong competition or easy to copy**; Price, margin or cost of selling; Weak or unproven sales | Valuation or stake; **Strong competition or easy to copy**; Price, margin or cost of selling |
| [Orka Bar](https://www.sharktankblog.com/business/orka-bar/) | yes | Founder or command of the numbers; Hard to scale; Price, margin or cost of selling; Too early to invest | Strong competition or easy to copy; Weak or unproven sales; **Price, margin or cost of selling** | Weak or unproven sales; Strong competition or easy to copy; **Price, margin or cost of selling** |
| [Beyond Sushi](https://www.sharktankblog.com/business/beyond-sushi/) | yes | Valuation or stake; Weak or unproven sales | Risk, complexity or company structure; Hard to scale; Debt or losses | Risk, complexity or company structure; Debt or losses; Hard to scale |
| [Trunkster](https://www.sharktankblog.com/business/trunkster/) | yes | Product not convincing; Risk, complexity or company structure; Valuation or stake; Weak or unproven sales | **Valuation or stake**; Strong competition or easy to copy; Too early to invest | **Valuation or stake**; **Weak or unproven sales**; Strong competition or easy to copy |
| [Bauble Stockings](https://www.sharktankblog.com/business/bauble-stockings/) | yes | Founder or command of the numbers; Product not convincing; Risk, complexity or company structure; Strong competition or easy to copy | Limited market or doubtful demand; **Strong competition or easy to copy**; Price, margin or cost of selling | Price, margin or cost of selling; Limited market or doubtful demand; **Strong competition or easy to copy** |
| [Evedrop](https://www.sharktankblog.com/business/evedrop/) | no | Founder or command of the numbers; Limited market or doubtful demand; Product not convincing; Strong competition or easy to copy; Weak or unproven sales | **Weak or unproven sales**; **Strong competition or easy to copy**; Price, margin or cost of selling | **Weak or unproven sales**; Too early to invest; **Limited market or doubtful demand** |
| [Mee Mas Louisiana Gumbo Brick](https://www.sharktankblog.com/business/mee-mas-louisiana-gumbo-brick/) | yes | Hard to scale; Price, margin or cost of selling; Too early to invest; Valuation or stake | **Hard to scale**; **Price, margin or cost of selling**; Limited market or doubtful demand | **Hard to scale**; **Price, margin or cost of selling**; Limited market or doubtful demand |
| [Valpark Mobile](https://www.sharktankblog.com/business/valpark-mobile/) | no | Hard to scale; Limited market or doubtful demand; Risk, complexity or company structure; Strong competition or easy to copy | **Risk, complexity or company structure**; **Strong competition or easy to copy**; **Limited market or doubtful demand** | **Risk, complexity or company structure**; **Strong competition or easy to copy**; Price, margin or cost of selling |
| [Balloon Distractions](https://www.sharktankblog.com/business/balloon-distractions/) | no | Founder or command of the numbers; Risk, complexity or company structure; Weak or unproven sales | Limited market or doubtful demand; Hard to scale; Price, margin or cost of selling | **Weak or unproven sales**; Hard to scale; Limited market or doubtful demand |
| [The Style Club](https://www.sharktankblog.com/business/the-style-club/) | yes | Risk, complexity or company structure; Valuation or stake; Weak or unproven sales | Limited market or doubtful demand; **Risk, complexity or company structure**; Strong competition or easy to copy | **Risk, complexity or company structure**; Strong competition or easy to copy; **Valuation or stake** |
| [Ilumi](https://www.sharktankblog.com/business/ilumi/) | yes | Limited market or doubtful demand; Price, margin or cost of selling; Strong competition or easy to copy | **Strong competition or easy to copy**; Too early to invest; **Price, margin or cost of selling** | **Strong competition or easy to copy**; **Price, margin or cost of selling**; Too early to invest |
| [Lynnaes Gourmet Pickles](https://www.sharktankblog.com/business/lynnaes-gourmet-pickles/) | no | Price, margin or cost of selling; Product not convincing; Strong competition or easy to copy | **Strong competition or easy to copy**; **Price, margin or cost of selling**; Hard to scale | **Strong competition or easy to copy**; **Price, margin or cost of selling**; Weak or unproven sales |
| [Track Days The Movie](https://www.sharktankblog.com/business/track-days-the-movie/) | no | Product not convincing; Risk, complexity or company structure; Too early to invest | **Risk, complexity or company structure**; Limited market or doubtful demand; **Too early to invest** | **Risk, complexity or company structure**; **Too early to invest**; Valuation or stake |
| [Body Walking Institute](https://www.sharktankblog.com/business/body-walking-institute/) | no | Founder or command of the numbers; Strong competition or easy to copy | Limited market or doubtful demand; **Strong competition or easy to copy**; Hard to scale | Hard to scale; Weak or unproven sales; Limited market or doubtful demand |
| [Like Air](https://www.sharktankblog.com/business/like-air/) | yes | Hard to scale; Valuation or stake | Strong competition or easy to copy; Risk, complexity or company structure; Debt or losses | **Valuation or stake**; Debt or losses; Strong competition or easy to copy |
| [Remento](https://www.sharktankblog.com/business/remento/) | yes | Limited market or doubtful demand; Risk, complexity or company structure; Valuation or stake | Strong competition or easy to copy; **Limited market or doubtful demand**; **Risk, complexity or company structure** | Strong competition or easy to copy; Price, margin or cost of selling; **Limited market or doubtful demand** |
| [Nearly Newlywed](https://www.sharktankblog.com/business/nearly-newlywed/) | no | Limited market or doubtful demand; Too early to invest; Weak or unproven sales | **Weak or unproven sales**; Strong competition or easy to copy; Hard to scale | **Too early to invest**; Strong competition or easy to copy; **Limited market or doubtful demand** |
| [Z Coil](https://www.sharktankblog.com/business/z-coil/) | yes | Price, margin or cost of selling; Weak or unproven sales | Debt or losses; Limited market or doubtful demand; Founder or command of the numbers | Debt or losses; Risk, complexity or company structure; Valuation or stake |
| [Ink Flip](https://www.sharktankblog.com/business/ink-flip/) | no | Founder or command of the numbers; Hard to scale; Strong competition or easy to copy; Weak or unproven sales | **Strong competition or easy to copy**; Price, margin or cost of selling; **Weak or unproven sales** | **Strong competition or easy to copy**; **Weak or unproven sales**; Valuation or stake |
| [Himalayan Dog Chew](https://www.sharktankblog.com/business/himalayan-dog-chew/) | no | Founder or command of the numbers; Valuation or stake | **Valuation or stake**; **Founder or command of the numbers**; Strong competition or easy to copy | **Valuation or stake**; Risk, complexity or company structure; Strong competition or easy to copy |
| [Doughp](https://www.sharktankblog.com/business/doughp/) | no | Risk, complexity or company structure; Valuation or stake | Strong competition or easy to copy; Price, margin or cost of selling; Hard to scale | **Valuation or stake**; Strong competition or easy to copy; Price, margin or cost of selling |
| [Scan](https://www.sharktankblog.com/business/scan/) | no | Founder or command of the numbers; Limited market or doubtful demand; Strong competition or easy to copy | Weak or unproven sales; Valuation or stake; **Strong competition or easy to copy** | Valuation or stake; Weak or unproven sales; **Strong competition or easy to copy** |
| [Glow Recipe](https://www.sharktankblog.com/business/glow-recipe/) | yes | Strong competition or easy to copy; Too early to invest; Valuation or stake | **Strong competition or easy to copy**; Weak or unproven sales; Price, margin or cost of selling | **Valuation or stake**; **Strong competition or easy to copy**; Risk, complexity or company structure |
| [Peaceful Fruits](https://www.sharktankblog.com/business/peaceful-fruits/) | no | Hard to scale; Price, margin or cost of selling; Risk, complexity or company structure; Strong competition or easy to copy | **Price, margin or cost of selling**; Weak or unproven sales; **Hard to scale** | Weak or unproven sales; **Hard to scale**; **Strong competition or easy to copy** |
| [Wake N Bacon](https://www.sharktankblog.com/business/wake-n-bacon/) | no | Founder or command of the numbers; Hard to scale; Limited market or doubtful demand; Risk, complexity or company structure; Too early to invest | Product not convincing; **Too early to invest**; **Risk, complexity or company structure** | Product not convincing; **Too early to invest**; **Limited market or doubtful demand** |
| [Doorman](https://www.sharktankblog.com/business/doorman/) | yes | Hard to scale; Strong competition or easy to copy; Valuation or stake | Price, margin or cost of selling; **Strong competition or easy to copy**; **Hard to scale** | **Hard to scale**; **Valuation or stake**; **Strong competition or easy to copy** |
| [Muddy Water Camo](https://www.sharktankblog.com/business/muddy-water-camo/) | no | Product not convincing; Valuation or stake; Weak or unproven sales | **Valuation or stake**; Limited market or doubtful demand; Strong competition or easy to copy | **Valuation or stake**; Strong competition or easy to copy; Risk, complexity or company structure |
| [Monosuit](https://www.sharktankblog.com/business/monosuit/) | no | Founder or command of the numbers; Hard to scale | Limited market or doubtful demand; Price, margin or cost of selling; **Hard to scale** | Limited market or doubtful demand; Valuation or stake; Price, margin or cost of selling |
| [Zuvaa](https://www.sharktankblog.com/business/zuvaa/) | no | Risk, complexity or company structure; Valuation or stake | Weak or unproven sales; Strong competition or easy to copy; Price, margin or cost of selling | **Valuation or stake**; Price, margin or cost of selling; Strong competition or easy to copy |
| [Graffiti Removal Services](https://www.sharktankblog.com/business/graffiti-removal-services/) | no | Hard to scale; Limited market or doubtful demand; Strong competition or easy to copy; Valuation or stake; Weak or unproven sales | **Weak or unproven sales**; **Strong competition or easy to copy**; **Hard to scale** | Too early to invest; **Valuation or stake**; **Strong competition or easy to copy** |

## Method
- **Tuning.** The rules were changed using 16 pitches from test 3. Those are not counted here. The rules were then frozen.
- **Draw.** The next 60 pages of the same seeded random order. A pitch qualified with at least two objections that fit the 12 categories; 31 did, 13 funded and 18 not. Six pages were dropped beforehand because the author of the rules had seen them.
- **Blind.** One agent coded the real objections and another wrote the briefs from facts the founder gave. The answers were locked with a checksum.
- **Same information.** Both sides saw the same briefs and the same 12 category names.
- **Chance** is the average of 20,000 shuffles of the answers between pitches.

## Limits
- **No person has checked the real objections.** Claude coded them from one site's summaries, which may leave some out.
- Recognised pitches were kept, unlike in test 3, so the two totals cannot be compared directly.
- One run each. Another run could give slightly different numbers.
- The test measures whether objections match, not whether founders prepare better.
- Questions to the founder were not part of the 31-pitch test, and each shark worked on about 16 briefs in one sitting.
