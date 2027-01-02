# 10.4 – Asking an executive for a decision

[← Back to Module 10](README.md)

## What I learned

An everyday picture is **asking my parents for money to fix my brakes**.

- *"My brakes are kind of bad"* gets me "be careful, then." Nobody decided anything.
- *"My brakes could fail on the highway. The repair is $800 and makes the car safe again. If we don't fix it, I'm driving on bad brakes. Can you pay for it, pay half, or agree that I stop driving until March?"* gets me an answer.

The second one works because it's easy to say yes, no or "part of it" to.

### My 4-part template

| Part | What it says | With the brakes |
|---|---|---|
| **1. What could happen** | The bad day, in words the boss cares about | "They could fail on the highway" |
| **2. The ask, and what it buys** | The amount, and what will be different | "$800, and the car is safe again" |
| **3. What we carry if we don't** | The risk we'd be choosing to keep | "I'm driving on bad brakes" |
| **4. The decision** | Fund it, fund part, or accept it with a name and a date | "Pay, pay half, or agree I stop driving until March" |

Part 4 is what turns a warning into a decision. And "no" is a fair answer, as long as somebody signs for it (see [05.3](../05-risk-scoring/3-risk-acceptance.md)). My job is to make the choice clear, not to win.

**In short:**

> Say what could happen, what I need and what it buys, what we keep if the answer is no, and exactly what I need decided today.

## My example

At [Harbor Lane Pet Clinic](../00-company), the practice owner has to decide about **ransomware on the Microsoft 365 files** (risk **R-04**). The numbers come from [05.1](../05-risk-scoring/1-annualised-loss-expectancy.md) and [10.2](2-what-a-control-really-costs.md), and they're all estimates.

> **What could happen:** Ransomware could stop invoicing and ordering at all three clinics for up to a week and cost about $60,000. We don't have a separate backup, so whoever locks our files locks the only copy.
>
> **The ask:** We need about $6,850 a year for a separate backup that we test twice a year, and automatic patching. That would take us from up to a week down to about a day, and make an attack less likely.
>
> **If we don't:** We're choosing to carry up to a week without invoicing or ordering.
>
> **The decision we need today:**
> 1. Fund all of it, about $6,850 a year.
> 2. Fund the backup and the tests only, about $4,000 a year, and accept that an attack stays just as likely.
> 3. Accept the whole risk. The operations manager signs for it, and we decide again by June 30, 2027.

## How I applied it

1. I wrote the **weak version** first, to see what was missing:

   | Weak | Why it doesn't work | Better |
   |---|---|---|
   | "Our backups have a critical gap" | The owner can't tell what it means for the clinic | "Invoicing and ordering could stop for up to a week" |
   | "We need money for a backup tool and restore tests" | It's a to-do list | "We'd be back in about a day, not a week" |
   | "We recommend investing in this area" | There's nothing to say yes to | Three choices, with prices |

2. I checked that the **partial option is a real one**. About $4,000 is my estimate: the full $6,850, minus about $1,250 for restarts after patches and about $1,600 for the patching service and its checks.

   | | Nothing | Backup and tests only | All of it |
   |---|---|---|---|
   | Average yearly loss | $12,000 | $15,000 × 0.2 = **$3,000** | $15,000 × 0.1 = **$1,500** |
   | Yearly cost | $0 | about $4,000 | about $6,850 |
   | **Loss + cost** | **$12,000** | **about $7,000** | **about $8,350** |

   That surprised me. The backup does most of the work, and on this risk alone it's the **cheapest** choice overall. Patching also protects against other attacks, like the card terminal flaws in R-14, so I'd still recommend all of it. But I'd tell the owner this, because "fund part" is a good answer here and not a consolation prize.

3. I asked for the decision **now**, because the [10.3 roadmap](3-a-roadmap-that-survives-delivery.md) sets the backup up in April. A late decision moves that date.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**, because this is R-04. It isn't marked as accepted, because nobody has signed anything. If the owner picks choice 3, the register gets the name and the date.

## Practice

**The question:** ask an executive to decide about a ransomware risk, in one short paragraph.

**My draft** *(my exercise was about a different kind of company, so I've moved my draft to the clinic and used the clinic's numbers)*:

> A ransomware attack could take our shared files offline for about a week, because restores are untested and the only copies can be reached from the live system. We're asking for about $6,850 a year so we can test the restores and put controls in place that keep the backups out of reach. Without it, we're choosing to carry the risk of not being able to restore our data, and of attackers getting into the live system. Please decide today: fund it, or fund only the restore tests and accept the risk of an attacker reaching the backup, with the operations manager signing and reviewing it in March.

**What makes the draft work:** all four parts are there. It has a cause, an amount, a choice, a name and a date.

**What feedback added to my draft:**

- **Say the outcome, not the to-do list.** "Test the restores" is work. "Back in about a day, not a week" is what the money buys.
- **Explain the backup problem properly.** The attacker is **already** in the live system. The danger is that they can reach the backups from there and lock those too.
- **Use business words for the consequence.** "Up to a week without invoicing or ordering" means more to the owner than "unable to restore data".
- **Add the third choice.** The owner can also say no to all of it and accept the whole risk, with a name and a date.

## Common mistake

**Warning without asking.** "This is a serious risk" leaves everyone worried and nothing decided.

**Only offering one choice.** If it's "all or nothing", a tight budget makes it nothing.

**Hiding the cost of saying no.** Saying no is also a choice, so say what it means.

**Treating "no" as a failure.** A signed "no" with a review date is a real decision. A "maybe later" isn't.
