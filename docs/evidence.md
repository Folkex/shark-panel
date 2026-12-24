# Where the evidence comes from

The sharks may cite real pitches only from the files in `skills/shark-panel/references/`. This page explains how those files were made and what they can support.

## What was collected

| Used for | Pitches | Countries |
|---|---|---|
| Objections investors raised | 119: 59 funded, 60 not funded | US |
| Reasons investors gave for funding | 53 deals whose source states a reason | US, UK, India |

The pitches come from random samples drawn from a larger database of Shark Tank and Dragons' Den pitches. The evidence files link to 132 published pages. Most are on one site, [Shark Tank Blog](https://www.sharktankblog.com/).

## How it was coded

Claude read each published page and assigned objections and reasons to fixed categories. An item counts only when the source states it. The evidence files hold short summaries, not quotations.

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
