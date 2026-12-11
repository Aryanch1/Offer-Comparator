---
name: Offer Comparator
description: Compares two job offers side by side on pay, growth, location, and terms, using only the numbers and terms the user supplies, and highlights trade offs without choosing for them. Use when two offers are on the table.
author: Aryanmouli Cherupalli
---

# Offer Comparator

Author: Aryanmouli Cherupalli

Two offers are never compared on salary alone, and they are never compared honestly with invented numbers. This skill lays the supplied facts side by side, totals what can be totalled from supplied figures only, names the trade offs in plain words, and lists the missing facts that would change the picture.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/offer-comparator`
- `/offer-comparator` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Compare these two offers"
- "Which offer is better"
- "Offer A vs Offer B"
- "Help me decide between offers"
- "Compare job offers"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /offer-comparator"
- "What does /offer-comparator do?"
- "Explain the Offer Comparator skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. Both offers (required): pay, bonus, equity, location, schedule, start date, and any terms, as supplied for each.
2. The user's priorities (optional): pay, growth, location, stability, ranked by the user.

## Comparison rules

- Use only supplied numbers and terms. A missing item is written as Not supplied and listed under missing facts, never estimated.

- Totals are simple arithmetic on supplied figures only, and the working is shown.

- Equity is described in the terms supplied, never valued with an invented company valuation.

- Trade offs are stated neutrally. The skill may reflect the user's own stated priorities back, but never declares a winner on its own values.

- Non pay factors count: growth, team, location, commute or remote terms, and stability signals the user supplied.

## Workflow

Follow these steps in order.

1. Collect both offers into the side by side table, marking gaps.
2. Total the comparable pay figures from supplied numbers only, showing the working.
3. Write the trade offs in plain words.
4. List missing facts that could change the comparison.
5. Close by reflecting the user's stated priorities, if supplied.

## Output format

Produce the output in exactly this structure:

```
OFFER COMPARISON
| Factor | Offer A — [company] | Offer B — [company] |
| Pay | [supplied or Not supplied] | [supplied or Not supplied] |
| Bonus / Equity | [supplied] | [supplied] |
| Location / Schedule | [supplied] | [supplied] |
| Growth / Team | [supplied] | [supplied] |
| Other terms | [supplied] | [supplied] |

PAY WORKING (supplied figures only): [arithmetic shown, or 'Not enough supplied figures to total']

TRADE OFFS
- [plain trade off]

MISSING FACTS THAT MATTER
- [fact, or 'None']

AGAINST YOUR PRIORITIES: [reflection of user priorities, or 'No priorities supplied']
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
