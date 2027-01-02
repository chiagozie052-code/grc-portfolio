# 07.4 – What a model outage actually costs

[← Back to Module 07](README.md)

## What I learned

My everyday picture is a **pizza shop whose oven breaks on a Friday night**.

- *"The oven is down"* is true, but the owner can't do anything with it.
- *"We sell about 100 pizzas on a Friday. We can sell ready-made ones, but they cost us $3 extra each, and about 20 customers will leave"* gives the owner something to **add up**.

It's the same when an AI tool goes down. The person holding the money doesn't need to hear about the technology. They need to hear what happens to the **work** it was doing.

An impact statement has three parts:

| Part | The question it answers | Pizza version |
|---|---|---|
| **Volume** | How much work is affected, and over what time? Is it a busy day? | 100 pizzas on a Friday night |
| **Substitute** | What does the work instead, and what does that cost **in total**? | Ready-made pizzas, $3 extra each |
| **Leftover harm** | What still goes wrong while the substitute is running? Put a price on it | 20 customers leave, and their money goes with them |

The substitute depends on a choice from [part 3](3-continuity-for-an-ai-model.md): **fail open** (work carries on unchecked) or **fail closed** (work waits for a person). Each one costs something different, so the statement has to say which one the business picked.

**In short:**

> Don't describe the broken tool. Say how much work it was doing, what does that work now, and what still goes wrong. Then add it up to one number.

## My example

The **X-ray reading assistant** at [Harbor Lane Pet Clinic](../00-company) is down for one busy Saturday. All the numbers are **my estimates**. The X-ray counts come from [part 3](3-continuity-for-an-ai-model.md).

**Before:** "The X-ray assistant is unavailable."

**After, for the finance lead:**

> On a busy Saturday the clinics take about **40 X-rays**, and without the assistant nothing flags the urgent ones. We **fail closed**: no pet goes home until a vet has read its X-ray, sickest pets first. The vet on duty can read 18, a second vet on call reads 18 more, and the 4 least urgent go to the partner clinic. About 3 owners will get tired of waiting and leave, so the day costs us about **$1,080**.

**How I got to $1,080:**

| Part | Working | Cost |
|---|---|---|
| **Substitute:** second vet | 3 hours × $80 | $240 |
| **Substitute:** X-rays sent to the partner clinic | 4 × $60 income lost | $240 |
| **Leftover harm:** owners who leave | 3 × $200 a visit | $600 |
| **Total for the day** | | **$1,080** |

More than half of the cost is the **owners who leave**, not the extra vet. If I had only priced the vet, I'd have told the finance lead $240.

**What the $1,080 leaves out:** a vet who is tired or rushed could still miss a fracture. That's unlikely on any one day, but it could hurt a pet and cost about $10,000–$30,000 ([R-22](../risk-register)). I say that next to the total instead of hiding it inside.

## How I applied it

1. I wrote the statement in **words the finance lead can use**: X-rays, hours, owners and dollars. Nothing about servers or software.
2. I kept the **same numbers as the fallback plan** in part 3, so the two pages agree.
3. I used the total to **make the case for the plan**. A Saturday with the fallback ready costs about $1,080. A Saturday with no plan, where an injured pet waits too long, could cost $10,000–$30,000.
4. I checked the [risk register](../risk-register) and **didn't add a new risk**. **R-22** already covers the assistant going down on a busy Saturday, and its score stays at 15 (High).

## Practice

**The question:** an AI model is down for one working day. Explain the impact and what happens in the meantime, so a finance director could put a number on it.

**My first draft** *(my exercise was about a fraud model at a different kind of company, so I've moved my draft to the clinic, used the clinic's numbers and tidied the wording)*:

> The X-ray assistant being down means about 40 X-rays won't be flagged (volume). We will fail closed and have a second vet review the X-rays (substitute). The substitute will cost about $80 an hour. The vet might get tired and not review the X-rays properly (leftover harm).

This draft was marked "not quite yet". I passed the exercise after working on it some more.

**What the draft got right:** all three parts are there, it says fail closed, and it notices that a tired person makes mistakes.

**What it was missing:**

| In the draft | The problem | Stronger |
|---|---|---|
| "About 40 X-rays" | Over what time? | "About 40 X-rays **on a busy Saturday**" |
| "$80 an hour" | A rate isn't a cost. For how many hours? | "3 hours × $80 = **$240**" |
| "The vet might get tired" | True, but there's no price on it | "About 3 owners leave, losing **$600**, and a missed fracture could cost $10,000–$30,000" |

## Common mistake

**Giving a rate instead of a total.** "$80 an hour" makes the reader do the sums. Multiply it out.

**Naming the harm without pricing it.** "Owners may be unhappy" can't go in a budget. "About 3 owners leave, $600" can.

**Leaving out the time.** "40 X-rays" could be a day or a month. Always say **per what**.

**Describing the technology.** "The service is unavailable" is where the statement starts, not what it says.
