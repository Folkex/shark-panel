# Where the evidence comes from

The sharks may cite real pitches only from the files in `plugins/shark-panel/skills/shark-panel/references/`. This page explains how those files were made and what they can support.

## What was collected

| Used for | Pitches | Countries |
|---|---|---|
| Objections investors raised | 119: 59 funded, 60 not funded | US |
| Reasons investors gave for funding | 53 deals whose source states a reason | US, UK, India |

The pitches come from random samples drawn from a larger database of Shark Tank and Dragons' Den pitches. The evidence files link to 132 published pages. Most are on one site, [Shark Tank Blog](https://www.sharktankblog.com/).

## How it was coded

Claude read each published page and assigned objections and reasons to fixed categories. An item counts only when the source states it. The evidence files hold short summaries, not quotations.

## Arab pitches

Each evidence file ends with a separate section of pitches from Shark Tank Egypt: 14 in all, 7 funded, 6 not funded and 1 whose outcome is not confirmed. They are examples to cite, not data to count.

- **Why they are separate.** The US pitches are a random sample. These were kept only because a newspaper reported what the investors said, so adding them would distort the counts.
- **Sources.** The investors' words come from two Egyptian newspapers, Al-Dostor and Youm7. Where the newspaper gives no outcome, it comes from the [Shark Tank Egypt Directory](https://shark-tank-egypt.directory/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Objections and advice.** Egyptian reports often give the panel's advice rather than a refusal. Those entries start with "Advice".
- **No reasons for funding.** No report clearly stated why an investor said yes, so none is recorded.
- **Left out: directory-only statements.** The directory describes objections in about 20 more pitches, but the newspaper pages we checked did not confirm them.
- **Left out: Dubai.** The only detailed source found was a blog that mixes its own opinions with what the investors said, and contradicts itself on basic facts.
- **Not found: other Arab countries.** Searches turned up no reports of investors' reasons on Shark Tank Lebanon, and no Saudi version.
- **Second reading.** Of the 12 newspaper pages cited, seven were read again to check the entries. Al-Dostor blocked a second reading of the other five, which cover Agrcology, Scoopy Scooters, Sporty Pro, Dajin, StepInside and Habu Arts.

## What the numbers do not show

- **They do not predict funding.** They show that a question really gets asked, not that a certain answer raises your chances.
- **Objections are normal.** 52 of the 59 funded pitches heard at least one stated objection.
- **An early pattern did not hold up.** The first 59 pitches suggested that unfunded founders heard more objections about valuation and about themselves. In 60 new pitches the valuation gap disappeared (9 against 9). The founder gap shrank to 6 against 9 and could not be told apart from chance.
- **Debt is an open question.** Debt or losses came up in 8 unfunded pitches and in no funded ones. This was not planned as a test, so the Finance Shark treats it as a reason to ask, not to withdraw.

## Limits

- No human has reviewed the coding.
- Claude could see each pitch's outcome while coding it.
- The sources are written summaries, not the episodes themselves.
- The strong and weak answers, withdrawal conditions and negotiating styles are design choices. They are not findings from the data.
