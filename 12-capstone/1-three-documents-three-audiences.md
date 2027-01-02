# 12.1 – Three documents, three audiences

[← Back to Module 12](README.md)

## What I learned

One risk assessment gets written up three ways, because three different people need it for three different reasons.

An everyday picture is **looking after a car**.

| With the car | At work | Who it's for | What it does |
|---|---|---|---|
| The **maintenance list** in the glovebox: what needs doing, who's doing it, by when | The **risk register** | The people managing the risks week to week | Keeps track, long after the assessment is over |
| The mechanic's **full inspection**: what was checked, how, and what they couldn't get to | The **report** | Someone who needs to check the work, like an auditor or next year's assessor | Shows how we know |
| A **text to your partner**: "Brakes need $400. OK to pay?" | The **executive summary** | The person who can say yes or no | Gets a decision |

Nobody texts their partner the full inspection. And nobody can check a mechanic's work from a one-line text.

Two more things I took from this lesson:

- **Say what you didn't check.** If the mechanic writes "I couldn't see the back brakes", I trust the rest more. If I find out later that they never looked, I doubt all of it. It's easiest to write this down early, while I still remember what I skipped.
- **AI risks go in the same register, with the same scoring.** On a separate list, they'd never get compared with everything else that needs money.

**In short:**

> The register tracks, the report proves, and the summary asks.

## My example

At [Harbor Lane Pet Clinic](../00-company), here is **one risk, ransomware on the Microsoft 365 files (R-04), in all three documents**:

| Document | What it says about R-04 |
|---|---|
| **Register** | Ransomware could lock files that have no separate backup. Score 15, High. Owner: operations manager. Fix: automatic patching and a separate backup |
| **Report** | How we got to 15, where the $60,000 estimate comes from, and what we didn't check |
| **Executive summary** | "Please approve about $6,850 a year for a separate backup and automatic patching. Without it, invoicing and ordering could stop for up to a week." |

It's the same risk and the same facts each time. What changes is the reader, and what they need to do next.

## How I applied it

I checked what this portfolio already has for each of the three:

| Document | Do I have it? | What's missing |
|---|---|---|
| **Register** | Yes, the [risk register](../risk-register) has 27 risks. Every one has an owner and a control, and the X-ray assistant and chatbot risks are scored on the same scale as the rest | **Review dates.** Only R-18 has a review schedule and an end date, because it was formally accepted. The other 26 have none |
| **Report** | **Not yet.** The pieces are spread across the modules, but I haven't written a full clinic report | The whole document: what was covered, how, and what wasn't |
| **Executive summary** | Partly. [12.3](3-the-paragraph-the-board-reads.md) has the opening paragraph, and [10.4](../10-treatment-and-budget/4-asking-an-executive-for-a-decision.md) asks the practice owner for a decision on R-04 | They cover a few risks, not the whole register |

Then I did three things about it:

1. **Review dates:** I left the gap showing instead of filling in dates. A review date is a promise by the risk's owner, so the operations manager and the practice owner have to agree to them. The High risks should go first.

2. **Report:** I started with the part that's easiest to forget, **what we didn't check**:

   > - We didn't test the X-ray vendor's own systems.
   > - We didn't restore a backup of PawTrack or the Microsoft 365 files.
   > - The costs and likelihoods are estimates, not figures from the clinic's own records.
   > - The tabletop examples were made up to show the method. The clinic hasn't run one.

3. **Executive summary:** in 10.4 the request comes after the explanation, so I tried moving it to the front:

   > **Decision needed today:** approve about $6,850 a year for a separate, tested backup and automatic patching, fund part of it, or sign to accept the risk.

I **didn't add a new risk**. Missing review dates are a gap in my own register, and the fix is to agree the dates.

## Practice

**The question:** where does each of these go: the register, the report or the executive summary?

| What it says | My answer | Why |
|---|---|---|
| "We didn't test the X-ray vendor's own systems" | **Report** ✅ | It tells a later reader what the work didn't cover |
| "R-04, ransomware, score 15, owner: operations manager, next review in March" | **Register** ✅ | It's one line to keep track of: a score, a name and a date |
| "Please approve $6,850 a year for backups and updates" | **Executive summary** ✅ | It asks someone for a decision |

*("Next review in March" was made up for the question. R-04 doesn't have a review date yet.)*

## Common mistake

**Writing a summary that's just a shorter report.** If it never asks for anything, the boss reads it, nods, and nothing happens.

**Keeping a register with no owners.** Then it's a list of worries, and nobody has to do anything about them.

**Hiding what wasn't checked.** It feels safer to leave it out, but it does far more damage when somebody else finds it.
