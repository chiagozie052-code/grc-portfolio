# 10.2 – What a control really costs

[← Back to Module 10](README.md)

## What I learned

An everyday picture is **adopting a puppy**. The adoption fee is the price everyone talks about, but it's the smallest part of what the puppy really costs:

| With the puppy | The risk word | For a security control |
|---|---|---|
| The adoption fee | **One-off cost** | Buying it and setting it up |
| Food and vet bills, every year | **Running cost** | The subscription, plus the **people** who run it, check it and keep the proof |
| Walks before work, even in the rain | **Friction** | Extra steps or waiting for the people who have to live with it |
| A trained dog still chews a shoe sometimes | **Residual risk** | What can still go wrong after the control is in place |

Two of these are easy to leave out. **Running cost** gets missed because the quote only shows the price of the product, not the hours. **Friction** gets missed because a different team pays it: IT buys the tool, and the front desk does the waiting.

### What the control gives back

The benefit is **the part of the yearly loss that goes away**, not the whole loss:

> **Benefit = average yearly loss before − average yearly loss after**

"Average yearly loss" is the ALE from [05.1](../05-risk-scoring/1-annualised-loss-expectancy.md).

### The trap: counting the worst case every year

Say I have a **$1,000 phone**, and I break one about **once every 5 years**.

| | What it says | Over 5 years |
|---|---|---|
| **Wrong** | "This case saves me $1,000 **a year**" | Claims $5,000 saved, but only one $1,000 phone would have broken |
| **Right** | $1,000 ÷ 5 = **$200 a year** | $1,000, which matches what really happens |

So even a perfect case can't save me more than **$200 a year**. If the case costs $300 a year, the wrong math says "buy it" and the right math says "don't".

### When the rules say we have to

Some controls are there because a rule or contract requires them. Then the honest reason is **"we have to do this"**. I don't need to invent a savings number to back it up.

**In short:**

> Count what it costs to buy, to run and to live with. Count only the yearly loss it removes. Say what's left. And if it's required, just say so.

## My example

In [05.1](../05-risk-scoring/1-annualised-loss-expectancy.md), I priced a fix for **ransomware** at [Harbor Lane Pet Clinic](../00-company) (risk **R-04**): automatic patching plus a separate Microsoft 365 backup, quoted at **$3,000 a year**. That was the puppy's price tag. Here's the full cost:

| Cost | How I worked it out | Per year |
|---|---|---|
| The quote from 05.1 | Patching and backup service | **$3,000** |
| One-off setup | $1,500, spread over 3 years | **$500** |
| Checking it worked | 15 minutes a week to check and write it down = 13 hours × $100 | **$1,300** |
| Testing the backup | 2 practice restores a year × 4 hours × $100 | **$800** |
| Friction: restarts after patches | 25 computers × 10 minutes a month = 50 staff hours × $25 | **$1,250** |
| **Real yearly cost** | | **$6,850** |

*(Everything below the quote is my **estimate**, including the $100 an hour for the IT contractor and $25 an hour for staff. I'd check these with the contractor and the finance lead.)*

Now the benefit, using the same numbers as 05.1:

| | Price tag only | Real cost |
|---|---|---|
| Average yearly loss before | $12,000 | $12,000 |
| Average yearly loss after (**residual**) | $1,500 | $1,500 |
| **Benefit** | **$10,500** | **$10,500** |
| Yearly cost | $3,000 | **$6,850** |
| **Better off by** | $7,500 | **$3,650** |

It's **still worth it**, but by about half as much as I first said.

**The trap, with these numbers:** one ransomware attack costs about $60,000. Writing "saves $60,000 a year" would be almost **6 times** the real benefit of $10,500, because I expect an attack about once every 5 years, not every year.

## How I applied it

1. I **rechecked my own answer from 05.1**. There I said the fix pays for itself even if my guesses are too high. With the real cost, that's no longer true:
   - At my lowest guess ($40,000 per attack, once every 10 years), the average yearly loss is only $4,000. A control that costs $6,850 can't pay for itself by saving $4,000.
   - At $60,000 per attack, it pays for itself if attacks happen more often than about **once every 7 or 8 years**. My best guess is once every 5.

   So I'd still recommend it, but I'd show the practice owner that the answer depends on those guesses. I added a note to 05.1 pointing here.

2. I wrote the **request** the way I'd send it:

   > We're asking for about **$6,850 a year** for automatic patching and a separate, tested backup. About half of that is people's time, not the product. It cuts our average yearly ransomware loss from about $12,000 to about $1,500. It doesn't remove the risk: an attack could still get through and cost about a day of downtime. Staff will also need to restart their computers about once a month. These are estimates, and the ranges are attached.

3. I separated **"worth it"** from **"required"**:

   | Control | Why we do it |
   |---|---|
   | Patching and backup (R-04) | It saves more than it costs, on our best guess |
   | Yearly card-payment (PCI) check | We have to, because we take card payments. No savings number needed |

4. I updated the [risk register](../risk-register): **R-04** now shows the real yearly cost. I **didn't add a new risk**, because **R-20** already covers controls that exist on paper but nobody has the time or the job to run. The scores stay the same.

## Common mistake

**Only showing the price tag.** When the people cost turns up in year two, the boss stops trusting the next request too.

**Counting the worst case as a yearly saving.** Divide it by how often it happens first.

**Forgetting who pays the friction.** If a step slows down the front desk, ask the front desk before buying it, or they'll find a way around it.

**Claiming the risk goes to zero.** Say what's left. It makes the rest of the numbers easier to believe.

**Making up savings for something that's required.** "We have to" is a good enough reason.
