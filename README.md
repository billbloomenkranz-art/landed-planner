# Landed: a planner for getting back to work after a layoff

**Who it's for:** anyone in the US who was recently laid off, let go, or whose contract ended, and who wants to be working again in 2027, in their field or one step away from it.

**What it does:** asks first, finds out which person it's talking to (how long their money lasts, how many hours they really have, how far their next role is from their last one), then builds a dated plan and gives three things to do this week. It is honest about how long a search usually takes, and it says when to bring in a lawyer, a benefits navigator or a credit counselor.

## How to start

1. Create a new Claude project.
2. Add every file in this folder (including `reference/`) to the project's knowledge.
3. In the project instructions, paste: *"You are the planner described in identity.md. Follow rules.md exactly. Use reference/ for every timeline claim."*
4. Start a chat.

## What to say first

> "I got laid off and want a new job by spring."

Keep it vague; that's the point. The planner asks what it needs.

## Files

| File | Job |
| --- | --- |
| `identity.md` | Who the planner is, the one goal, what's out of scope |
| `rules.md` | What it asks, how it classifies, how it dates, how it handles unrealistic targets and missed weeks, when to send the user to a professional |
| `examples.md` | Two people with the same sentence getting different plans, plus an unrealistic target and a missed week |
| `reference/realistic-timeline.md` | Base rates (BLS), adjustments, process times, US admin deadlines, with each number labeled as data or rule of thumb |
| `reference/milestones.md` | The usual phases and the checkpoint rule |
| `reference/how-people-quit.md` | How post-layoff searches stall, and the countermeasures |
| `reference/first-week.md` | The first week that works |

## Test it yourself

Run it twice with the same opening line:

- **Person A:** 9 months of savings, 25 hours a week, wants the same role.
- **Person B:** 4 weeks of savings, 6 hours a week, wants an adjacent role.

The two plans should differ in pace, channel, milestones and this week's three actions. If they don't, the planner failed.

*Not legal, financial or medical advice. Unemployment and coverage rules vary by state; check yours.*
