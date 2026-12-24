<img src="assets/banner.svg" alt="Shark Panel: four sharks for Finance, Market and Brand, Product and Operations, and Founder and Risk" width="100%">

# Shark Panel

A Claude Code skill that helps founders rehearse an investor pitch. Four agents each examine one side of your business, ask what you left out, make a decision and negotiate. You get their conditions and the three things to fix first.

It answers in English, or in Arabic when you ask.

[Install](#install) · [Use it](#use-it) · [See an example](#example) · [Where the evidence comes from](docs/evidence.md)

## The four sharks

| Shark | Asks | Withdraws when |
|---|---|---|
| [**Finance**](skills/shark-panel/references/shark-finance.md) | Does my money come back, and when? | Debt would swallow the funding, every unit loses money with no fix, or you refuse to discuss terms |
| [**Market and Brand**](skills/shark-panel/references/shark-market.md) | Who buys, and why from you? | Nobody has paid and no purchase test is planned, you can't name a segment, or customers have no reason to switch |
| [**Product and Operations**](skills/shark-panel/references/shark-product.md) | Does it work, and can it grow? | The problem can't be explained, a safety risk is untested, or growth depends on something you can't secure |
| [**Founder and Risk**](skills/shark-panel/references/shark-founder.md) | Can I trust this person and this company? | Material facts were hidden, a core asset sits outside the company, or the law is being broken |

The sharks are ways of thinking. They do not imitate real investors.

## How a session runs

```mermaid
flowchart LR
    A[You describe<br>the business] --> B[Four sharks review it<br>independently]
    B --> C[You answer up to<br>eight questions]
    C --> D[Each shark decides]
    D --> E[One round of<br>negotiation]
    E --> F[Report and<br>top three fixes]
```

Each shark reaches one of three decisions: **I'll invest, with conditions**, **I need evidence**, or **I'm out**. Every judgment is marked as documented, your own claim, or unknown. Missing information leads to a question, never to a rejection.

## What the report tells you

- **Why each shark would accept or refuse.** Every factor is listed as a reason to accept, a reason to refuse or not known yet, with the fact from your business behind it.
- **What investors would say first.** Each shark ranks its strongest objections before it lists any strength, so you can prepare the answers.
- **What decided it.** Each shark names the one factor or withdrawal condition behind its decision.
- **How to turn a "no" around.** Every reason to refuse comes with the evidence that would change it.
- **How often real investors raised the same point** in the pitches we studied. These counts are context. They do not decide the result or show your chance of funding.

## Install

You need [Claude Code](https://claude.com/claude-code) and access to this repository.

**Windows (PowerShell)**

```powershell
gh repo clone Folkex/shark-panel
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force shark-panel\skills\shark-panel "$HOME\.claude\skills\"
```

**macOS and Linux**

```bash
gh repo clone Folkex/shark-panel
mkdir -p ~/.claude/skills
cp -R shark-panel/skills/shark-panel ~/.claude/skills/
```

Start a new Claude Code session afterwards.

## Use it

Type `/shark-panel`, or just ask:

```text
Run the shark panel on my business. I make a battery-powered sleeve that warms
baby bottles. I'm in Jordan and I want 100,000 JOD for 10%.
```

For Arabic, add "answer in Arabic" at any point.

Have these ready. "I don't know" is an acceptable answer to any of them:

- the idea and who it is for
- country and currency
- amount asked and stake offered
- sales, and over what period
- costs and debts

## Example

The founder and the business in this test are made up. These are the decisions after negotiation:

| Shark | Decision | Main reason |
|---|---|---|
| Finance | I need evidence | The valuation is about 10 times yearly sales, and advertising cost is unknown |
| Market and Brand | I'll invest, with conditions | People are paying and sales are growing |
| Product and Operations | I'm out | A heater for baby milk has had no independent safety test |
| Founder and Risk | I need evidence | No testing or insurance, and the brand is registered outside the company |

Negotiation changed the terms. The Market Shark first tied its money to selling 400 more units. After reading the Product Shark's card, it put the safety test before any money or sales.

[Read the full report (Arabic)](examples/daffaya-report.ar.md). It was written before the accept and refuse breakdown was added.

## What it can and can't tell you

- **It gives no score or probability of funding.** The data behind it does not prove any factor that predicts a deal.
- **Decisions can vary.** In a second test on nearly the same facts, the Market Shark asked for evidence instead of investing.
- **It is not proven to think like real investors.** In a [test on ten real pitches](docs/real-pitch-test.md) with names hidden, the sharks raised 23 of the 26 objections the investors raised, but they also raised 46 others. On the five pitches no shark recognised, they did little better than chance.
- **It uses more of your plan than a normal chat,** because four agents work through up to three rounds.
- **It is pitch practice,** not investment or legal advice.

## What's inside

```text
skills/shark-panel/
  SKILL.md                    how the panel is run
  references/
    rules.md                  shared rules, rounds and card format
    shark-*.md                mindset, questions and limits of each shark
    evidence-*.md             real pitches each shark may cite, with links
docs/evidence.md              how the evidence was gathered, and its limits
docs/real-pitch-test.md       test against real investor objections
docs/design.ar.md             the approved design (Arabic)
examples/                     a full sample report (Arabic)
```
