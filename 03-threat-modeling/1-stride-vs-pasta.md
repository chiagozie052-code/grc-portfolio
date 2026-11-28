# 03.1 – STRIDE vs PASTA: which one, when

[← Back to Module 03](README.md)

## What I learned

**Threat modeling** means sitting down before (or after) something is built and asking, in an organized way, "what could go wrong here?" Two common methods are STRIDE and PASTA. They aren't competitors. They answer different questions at different speeds.

**STRIDE is a checklist of 6 common threat types.** You walk through each part of a system, especially the points where data crosses from one zone to another (for example, from the public internet into your system), and check each type:

| Letter | Threat | Plain question |
|---|---|---|
| **S** | Spoofing | Can someone pretend to be someone else? |
| **T** | Tampering | Can someone change data they shouldn't? |
| **R** | Repudiation | Can someone do something and later deny it, because there's no record? |
| **I** | Information disclosure | Can data leak to the wrong person? |
| **D** | Denial of service | Can someone knock it offline? |
| **E** | Elevation of privilege | Can someone get more access than they should have? |

**PASTA is a 7-stage process that starts from the business.** In my words, it:

1. defines the **business objectives** (what the business needs this system to do),
2. understands the **system** (what it's built from and how data moves),
3. researches the **threats that matter** to those objectives, including how real attackers actually behave,
4. tests for **weaknesses** those attackers could use,
5. models the **attacks** step by step, and
6. ends with the **risk and fixes**, described as business cost.

| | STRIDE | PASTA |
|---|---|---|
| Starts from | The **system**: its parts | The **purpose** (business goals) and the **attacker** |
| Speed | Hours to a couple of days | Weeks, and needs threat research |
| Output | A list of possible threats | Risks and fixes already written in terms of business impact |
| Says how likely? | No | Yes, using real attacker behavior |
| Best for | Design reviews, quick checks | Big, high-stakes systems where you need a business case |

**Memory trick:** STRIDE starts from the **S**ystem. PASTA starts from the **P**urpose and the **A**ttacker.

**Neither one is "better".** If there are two days before a design review, a **finished STRIDE beats an unfinished PASTA**. And a STRIDE list with no likelihood on it is still useful: it's the **input** to the risk-scoring step, not the final answer.

## My example

Harbor Lane is adding **online deposits** to its booking page, and the design review is in two days.

**Quick STRIDE pass** on the booking page:

| Letter | Threat to the booking page |
|---|---|
| **S** | Someone logs into the booking admin panel with a stolen staff password |
| **T** | Someone edits the deposit link so payments go to their account |
| **R** | Staff cancel or change bookings with no log of who did it |
| **I** | The admin panel shows every owner's name, phone and pet details to anyone logged in |
| **D** | A flood of fake bookings fills the calendar so real owners can't book |
| **E** | A front-desk login can change site settings meant only for the web agency |

**Later, a PASTA view** (with more time) started from the business goal: *"owners can book and pay online, and trust us with their details."* Researching real attacks showed that **small vet clinics are often hit by attackers reusing passwords leaked from other websites**. Harbor Lane's admin panel has **no multi-factor login**. PASTA put a price on it: a breach of owner details could cost around **$150,000**, while multi-factor login costs around **$2,000 a year**. That's an easy decision for the owner.

## How I applied it

1. I used **STRIDE** for the two-day design review and handed the 6 threats to the team as a checklist.
2. I took the scariest one (S, stolen password) and used the **PASTA** thinking to put a cost on it.
3. I added it to the [risk register](../risk-register) as **R-10**, scored like every other risk.

## Common mistake

**Thinking one method is always better**, like "a mature team always uses PASTA." PASTA gives a richer answer but takes weeks. If the deadline is two days, it won't be done, and half a PASTA is worth less than a whole STRIDE. Pick the method that fits the decision and the time you have.

Another trap is throwing away a STRIDE list because "it doesn't say how likely anything is." It isn't supposed to. It's the starting list that scoring works from.
