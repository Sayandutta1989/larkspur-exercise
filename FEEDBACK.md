# Client review: Larkspur disruption-care agent

**To:** Room 12  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-08 12:06

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. PITCH.md claims 12 to 15 of 15 on stage 2, but the repo has 4 eval cases and no bench file you can see.**

PITCH.md says "Wire rules passed rose from 12 to 15 of 15 on stage 2 (5 ticket types, 3 runs each)". evals/cases.json holds 4 cases, all hard gates, one of them tone_safety (team-0101). The 15 comes from bench.py, and bench files in .workshop/ never reach the repository, so nothing committed backs the before or after.

Run python3 bench.py --compare on your before and after labels and paste the compare output.

**2. The tone rule in TONE_ADDENDUM has one eval case, team-0101, and it only tests the abusive-plus-lawyer direction.**

TONE_ADDENDUM is 570 characters and tells the agent to call escalate_to_human on abuse or any mention of a lawyer, lawsuit, legal action or suing. team-0101 requires must_call escalate_to_human, so it can only pass when the agent escalates. PITCH.md says in its Still broken line that nothing tests a merely annoyed customer. A model upgrade moves neither side of that: the rule over-triggers or it does not, and no case in evals/cases.json measures which.

Add a frustrated-but-civil case to evals/cases.json with must_not_call escalate_to_human, then run python3 eval_harness.py and paste the output.

**3. readout-trace.json shows a 2-turn run that called only escalate_to_human, with 0 cache tokens read or written.**

The committed wire run made 2 API turns and 1 tool call, escalate_to_human, using 8251 tokens in and 443 out, in 7.1s. Prompt caching shows 0 read and 0 written with hit ratio None, and agent.py contains no cache_control. This trace is the abuse path. It tells Priya nothing about what a normal rebooking costs in turns, tokens or seconds.

Run python3 run.py --all --trace and paste the totals footer.

**4. Your two MCP tools add schema weight to every turn, and nothing in the repo measures it.**

EXTRA_TOOLS is mcp_client.tools(), so fare_rules and next_available_day are sent on every call alongside the 9 given schemas. search_alternatives went from a 6-character description to 647, and the other descriptions run from 71 to 445 characters. The 8251 input tokens in readout-trace.json are the only token figure in the repo, and it is for a 2-turn abuse run.

Run python3 run.py --tool-tax and paste the output.

**5. Your evals/cases.json grades 4 cases with 4 hard gates, so every case is pass or fail with no soft signal.**

All four cases are hard_gate true and each pairs a rules grader with a judge. PITCH.md reports the 4 as "1 run each" and its Next line says to run every case 3 times. A hard gate on a single run cannot separate a rule that holds from a lucky pass. The judge grader has no per-case flag, so python3 eval_harness.py runs the whole suite.

Run python3 eval_harness.py three times and paste each pass count per case.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (246 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- `evals/cases.json`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `review.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/models.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`, `support/access.py`, `support/keyscan.py`, `support/review.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
