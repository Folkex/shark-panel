<img src="assets/banner.svg" alt="Shark Panel, a skill for Claude Code, Codex and Google Antigravity: four sharks for Finance, Market and Brand, Product and Operations, and Founder and Risk" width="100%">

# Shark Panel

A skill for Claude Code, OpenAI Codex and Google Antigravity that helps founders rehearse an investor pitch. You give your 90-second pitch and four sharks question you live, one question at a time. Then each sets its own price, and they negotiate. You get a one-page report: their decisions, what could end the meeting early, your weakest answers and how to strengthen them, and what to do next.

**It asks before it starts agents.** With your yes, each shark runs as a separate helper agent in your session, so that they judge independently. Without it, one assistant plays all four sharks. [How this works](#helper-agents).

It answers in English, or in Arabic when you ask. The same skill works in all three apps.

[Install](#install) · [Use it](#use-it) · [See an example](#example) · [Where the evidence comes from](docs/evidence.md) · [Privacy](PRIVACY.md) · [Terms](TERMS.md)

## The four sharks

| Shark | Asks | Withdraws when |
|---|---|---|
| [**Finance**](plugins/shark-panel/skills/shark-panel/references/shark-finance.md) | Does my money come back, and when? | Debt would swallow the funding, every unit loses money with no fix, or you refuse to discuss terms |
| [**Market and Brand**](plugins/shark-panel/skills/shark-panel/references/shark-market.md) | Who buys, and why from you? | Nobody has paid and no purchase test is planned, you can't name a segment, or customers have no reason to switch |
| [**Product and Operations**](plugins/shark-panel/skills/shark-panel/references/shark-product.md) | Does it work, and can it grow? | The problem can't be explained, a safety risk is untested, or growth depends on something you can't secure |
| [**Founder and Risk**](plugins/shark-panel/skills/shark-panel/references/shark-founder.md) | Can I trust this person and this company? | Material facts were hidden, a core asset sits outside the company, or the law is being broken |

The sharks are ways of thinking. They do not imitate real investors.

## How a session runs

```mermaid
flowchart LR
    A[You give your pitch<br>and choose: agents or not] --> B[Four sharks<br>review it]
    B --> C[Live questions,<br>one at a time]
    C --> H[Second try at your<br>weakest answers]
    H --> D[Each shark decides]
    D --> E[One round of<br>negotiation]
    E --> F[Vote on the top<br>three objections]
    F --> G[One-page report]
```

### Helper agents

Running four helper agents is a main part of what this skill does, so it tells you and asks first:

- **When:** only after you say yes, and only for that session. It asks again next time.
- **What:** four agents, one per shark, for up to three rounds each. They work inside your session, with nothing scheduled and nothing left running.
- **What they get:** your pitch, answers and documents. They are told to read only the skill's files and your brief, not to search the web and not to change files.
- **Your app's permission prompts stay on.** The skill has no hooks and changes no permission setting.
- **If you say no,** one assistant plays all four sharks. It uses less of your plan, but the sharks do not judge independently, and the report says so.

### The questions

**The live rehearsal** is the default. The sharks ask up to eight questions, one per message, and follow up once when an answer is vague or two numbers do not agree. They give no hints until the end. Then you see your three weakest answers and can try them again. In a hurry? Say "quick" and you get all the questions in one message.

Each shark reaches one of three decisions: **I'll invest, with conditions**, **I need evidence**, or **I'm out**. Every judgment is marked as documented, your own claim, or unknown. Missing information leads to a question or a condition, never to a rejection. Sharks can say no: a business that loses money on every sale was refused by all four in our test.

## What the report tells you

The first page has the result, each shark's decision and offer, what could end the meeting early, the fact to open your pitch with, the top three reasons to invest, the top three objections, and up to three next steps. The detail follows:

- **Your answers.** What an investor would conclude from your weakest answers, and a stronger version built only from facts you gave. Whatever is missing stays in [brackets].
- **What was not asked.** Common topics the sharks had no time for.
- **Why each shark would accept or refuse.** Every factor is listed as a reason to accept, a reason to refuse or not known yet, with the fact from your business behind it.
- **What to prepare for first.** Each shark ranks its strongest objections, then all four vote on the three that matter most.
- **Your price, and how to defend it.** Each shark sets its own price with its own method. You see the range, never an average, and how to answer when an investor questions yours.
- **What decided it.** Each shark names the one factor or withdrawal condition behind its decision.
- **How to turn a "no" around.** Every reason to refuse comes with the evidence that would change it.
- **How often real investors raised the same point** in the pitches we studied. These counts are context. They do not decide the result or show your chance of funding.

## Coming back

Save the report. When you return with new evidence, bring it along: fresh sharks judge the business again, and the report shows what improved, what got worse and what is still open.

## Install

You need [Claude Code](https://claude.com/claude-code), [Codex](https://developers.openai.com/codex) or [Google Antigravity](https://antigravity.google). It is the same skill for all three.

Open a terminal in the folder where you will work and run this. It needs [Node.js](https://nodejs.org):

```text
npx skills add Folkex/shark-panel
```

It installs the skill for Claude Code, Codex, Antigravity and other apps that read skills. If it asks which apps to use, choose yours. Then start a new session in the same folder.

- **To use it in every folder,** add `-g`: `npx skills add Folkex/shark-panel -g`
- **To update later,** run `npx skills update shark-panel`

The `skills` installer is a separate tool that [counts installs anonymously](https://www.skills.sh/docs).

<details>
<summary>Install as a plugin, without Node.js</summary>

Use this instead of the command above, not as well, or the skill appears twice.

In Claude Code, type these two lines, one after the other:

```text
/plugin marketplace add Folkex/shark-panel
/plugin install shark-panel@folkex
```

For Codex, run these two lines in a terminal:

```text
codex plugin marketplace add Folkex/shark-panel
codex plugin add shark-panel@folkex
```

Then start a new session.

</details>

<details>
<summary>Install by hand</summary>

1. On the [repository page](https://github.com/Folkex/shark-panel), choose **Code**, then **Download ZIP**, and unpack it.
2. Copy the folder `plugins/shark-panel/skills/shark-panel` into `.claude/skills` in your home folder for Claude Code, or into `.agents/skills` in your home folder for Codex and Antigravity. Create the folder if it does not exist.
3. Start a new session.

To update later, download it again and replace the folder.

</details>

## Use it

In Claude Code, type `/shark-panel` and pick it from the list. In Antigravity, type `/shark-panel`. In Codex, type `$shark-panel`. You can also just ask, although Codex finds the skill more reliably by name:

```text
Run the shark panel on my business. I make a battery-powered sleeve that warms
baby bottles. I'm in Jordan and I want 100,000 JOD for 10%.
```

For Arabic, add "answer in Arabic" at any point.

Have your pitch ready as you would say it in the room: about 200 words, with your country, the amount and the stake. These help too, and "I don't know" is an acceptable answer to any of them:

- the idea and who it is for
- what the money is for
- sales, and over what period
- costs and debts

## Example

[A live rehearsal in English](examples/loopjar-rehearsal.md): the questions, the second try and the report, for a made-up founder with weak answers.

[A full report in English](examples/coldline-report.md) for a made-up business that all four sharks would back, written before the live rehearsal existed.

The next one went less well. The founder and the business in this test are made up. These are the decisions after negotiation:

| Shark | Decision | Main reason |
|---|---|---|
| Finance | I need evidence | The valuation is about 10 times yearly sales, and advertising cost is unknown |
| Market and Brand | I'll invest, with conditions | People are paying and sales are growing |
| Product and Operations | I'm out | A heater for baby milk has had no independent safety test |
| Founder and Risk | I need evidence | No testing or insurance, and the brand is registered outside the company |

Negotiation changed the terms. The Market Shark first tied its money to selling 400 more units. After reading the Product Shark's card, it put the safety test before any money or sales.

[Read the full report (Arabic)](examples/daffaya-report.ar.md). It was written with an earlier version, before the one-page report.

## What it can and can't tell you

- **It gives no score or probability of funding.** The data behind it does not prove any factor that predicts a deal.
- **The live rehearsal has only been tested on made-up founders** [played by Claude](docs/test-5-live-rehearsal.md). It works as designed, but nobody has measured whether real founders do better after it. It cannot judge voice, nerves or body language.
- **Decisions can vary.** In a second test on nearly the same facts, the Market Shark asked for evidence instead of investing.
- **Its objections are relevant, but not more accurate than plain Claude's.** In a [test on 31 new pitches](docs/test-4-valuation-and-prices.md), the panel's top three matched 40 of 98 real objections. Chance gives about 30, and Claude without the skill matched 43. The skill's value is in the questions, terms and preparation, which this test did not measure. No person has checked the real objections yet.
- **It may leave valuation out of the top three.** Real investors raised it more often than the panel did, so always prepare the "Your price" item.
- **The four prices use different methods, but come from one model** that sees your asking price. Treat them as practice.
- **It has been tested less in Codex.** All the tests above ran in Claude. In Codex we checked that the skill installs and loads, and that four sub-agents can be started and continued the way it describes, using scripted replies in place of a real model. No full session has been run there yet, so the quality of the questions and decisions is not known.
- **It has not had a full session in Google Antigravity.** In the Antigravity command line app we checked that the skill installs and loads, and that four sub-agents can be started, continued and stopped the way it describes, using scripted replies in place of a real model. The desktop app has not been tried.
- **It uses more of your plan than a normal chat,** because four agents work through up to three rounds. Say no to the agents to use less.
- **It is pitch practice,** not investment or legal advice.

## Tell us how it went

This is an early version and we want to hear from real founders. [Open an issue](https://github.com/Folkex/shark-panel/issues) and say which app you used, which question or advice helped, and what was wrong or confusing. Issues are public, so leave out names, numbers and anything confidential about your business.

The skill has no server and collects nothing. Your pitch stays in the app you run it in, under that app's own privacy terms.

## What's inside

```text
plugins/shark-panel/skills/shark-panel/
  SKILL.md                    how the panel is run
  references/
    rehearsal.md              how the live questions are run
    codex.md                  how the four sharks are started in Codex
    antigravity.md            how the four sharks are started in Google Antigravity
    rules.md                  shared rules, rounds and card format
    shark-*.md                mindset, questions and limits of each shark
    evidence-*.md             real pitches each shark may cite, with links
  agents/openai.yaml          name and description shown in Codex
docs/evidence.md              how the evidence was gathered, and its limits
docs/test-5-live-rehearsal.md   latest test, the live rehearsal
docs/test-4-valuation-and-prices.md   earlier test, 31 new pitches
docs/test-3-lesser-known-pitches.md   earlier test, 31 lesser-known pitches
docs/real-pitch-test.md       earlier test, ten pitches
docs/design.ar.md             the approved design (Arabic)
examples/                     full sample reports (English and Arabic)
plugins/shark-panel/          the plugin: the skill above, its own README, license and icon
.claude-plugin/               lists the plugin so the apps can install it
```

## License

[MIT](LICENSE). Details from the Shark Tank Egypt Directory are used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [where the evidence comes from](docs/evidence.md#arab-pitches).

This is an independent project. It is not connected to or endorsed by Shark Tank, Dragons' Den, their broadcasters or their investors.
