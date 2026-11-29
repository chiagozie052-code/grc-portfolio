# 03.2 – What PASTA adds, and what it costs

[← Back to Module 03](README.md)

## What I learned

**PASTA is a 7-stage process that starts from the business.** In my words, it:

1. defines the **business objectives** (what the business needs this system to do),
2. understands the **system** (what it's built from and how data moves),
3. researches the **threats that matter** to those objectives, including how real attackers actually behave,
4. tests for **weaknesses** those attackers could use,
5. models the **attacks** step by step, and
6. ends with the **risk and fixes**, described as business cost.

**What PASTA adds** over STRIDE: it says **how likely** a threat is (based on real attacker behavior) and puts it in **business terms**, so an owner can make a decision.

**What it costs:** time. PASTA takes weeks and needs threat research.

| | STRIDE | PASTA |
|---|---|---|
| Starts from | The **system**: its parts | The **purpose** (business goals) and the **attacker** |
| Speed | Hours to a couple of days | Weeks, and needs threat research |
| Output | A list of possible threats | Risks and fixes already written in terms of business impact |
| Says how likely? | No | Yes, using real attacker behavior |
| Best for | Design reviews, quick checks | Big, high-stakes systems where you need a business case |

**Memory trick:** STRIDE starts from the **S**ystem. PASTA starts from the **P**urpose and the **A**ttacker.

**Neither one is "better".** If there are two days before a design review, a **finished STRIDE beats an unfinished PASTA**.

## My example

After the quick STRIDE pass on Harbor Lane's booking page ([part 1](1-stride-over-a-model-pipeline.md)), there was more time to look deeper at the scariest threat: a stolen staff password.

The PASTA view started from the business goal: *"owners can book and pay online, and trust us with their details."* Researching real attacks showed that **small vet clinics are often hit by attackers reusing passwords leaked from other websites**. Harbor Lane's admin panel has **no multi-factor login**. PASTA put a price on it: a breach of owner details could cost around **$150,000**, while multi-factor login costs around **$2,000 a year**. That's an easy decision for the owner.

## How I applied it

1. I took the stolen-password threat from the STRIDE list and used **PASTA** thinking to put a likelihood and a cost on it.
2. I added it to the [risk register](../risk-register) as **R-10**, scored like every other risk. It came out **High (15)**.

## Common mistake

**Thinking one method is always better**, like "a mature team always uses PASTA." PASTA gives a richer answer but takes weeks. If the deadline is two days, it won't be done, and half a PASTA is worth less than a whole STRIDE. Pick the method that fits the decision and the time you have.
