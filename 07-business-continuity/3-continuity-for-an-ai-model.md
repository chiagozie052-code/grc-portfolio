# 07.3 – Continuity for a model in the decision path

[← Back to Module 07](README.md)

## What I learned

My everyday picture is a **GPS on a road trip**. It can let me down in two ways:

1. **The screen goes dead.** I know right away, so I pull over and get out a map.
2. **It's on, but wrong.** It calmly sends me down a closed road. This is worse, because **I keep trusting it**.

An AI model that people rely on for decisions has the same two bad days:

| | Bad day 1: it's down | Bad day 2: it's up but wrong |
|---|---|---|
| **Who notices?** | Everybody, straight away | Maybe nobody, for weeks |
| **Common cause** | The vendor's service or the internet fails | The model is out of date, a bad update went in, or the data going into it changed |
| **What the plan needs** | A **fallback**: another way to do the work, chosen ahead of time | A way to **notice**, then a **rollback** to the last good version |

### Fail open or fail closed?

When the model goes down, one of two things happens to the work waiting for it:

| Choice | Plain meaning | The risk |
|---|---|---|
| **Fail open** | Work carries on **without** the check | Something bad gets through |
| **Fail closed** | Work **stops and waits** for another check | Delays, and a line that keeps growing |

Neither is always right. It's a **business** decision, and it has to be made **before** the bad day, not during it.

### Two checks people forget

- **Can the fallback cope with a busy day?** What works on a quiet Tuesday can collapse on a Saturday.
- **Has anyone practiced it?** Until someone has tried it, nobody knows that it works.

**My own summary:**

> There are two ways an AI model can fail. One, it goes down completely, and everybody will notice. Two, it's still up but its output is wrong. The first can be handled with a backup, like a human taking charge, or by choosing to fail open (it keeps going, but unchecked) or fail closed (it stops completely). For the second, you can roll back to a known good version, or have a way to notice, like a vet checking the results every now and then. One thing people forget: can the backup really handle the load?

**What feedback added to my summary:**

- **Fail open and fail closed aren't repairs.** They're a choice, made ahead of time by the business, about what happens the moment the model goes down. The person taking over is the backup.
- **Notice first, then roll back.** Nobody goes back to a good version until they know the current one is wrong.
- **Practice it.** A backup nobody has tried might not work on the day.

## My example

At [Harbor Lane Pet Clinic](../00-company), the **X-ray reading assistant** flags possible fractures for the vet to check, and flagged X-rays go to the front of the vet's line. The vet always makes the final call. It runs in the vendor's cloud, so the clinic can't fix it when it breaks.

| | What it looks like | What the plan says |
|---|---|---|
| **It's down** | No flags appear, so nobody knows which X-rays to read first | **Fail closed:** no pet goes home on an X-ray until a vet has read it. Staff put the sickest pets first |
| **It's up but wrong** | After an update, it marks X-rays "no fracture found" in the same neat format as always | A vet **spot-checks** results against X-rays with known answers. If it's wrong, switch it off, use the "down" plan, and ask the vendor to **roll back** |

**Can the fallback cope with a busy Saturday?** (My estimates, for all three clinics together.)

| | X-rays |
|---|---|
| X-rays taken on a busy Saturday | 40 |
| One vet with 3 free hours, at 10 minutes each | 18 |
| **Left waiting** | **22** |
| Add a second, on-call vet with 3 hours | 18 more |
| Still left: send the least urgent to the partner clinic | 4 |

"A vet will read them" sounds like a plan, but one vet covers **less than half** of a busy Saturday. The sums are what show that a second vet is needed.

## How I applied it

1. I wrote a **one-page fallback plan** for the X-ray assistant: fail closed, sickest pets first, a second vet on call, and the partner clinic for the overflow.
2. I named **who decides**: the practice owner signs off "fail closed" in advance. The vendor doesn't choose it, and neither does the IT contractor.
3. I set a **practice run twice a year**: switch the assistant off for a morning and see if the line keeps moving.
4. I checked the [risk register](../risk-register) for overlap:
   - **"Up but wrong" is already covered** by R-06 (a vet trusts a wrong reading), R-11 (nobody is watching the AI tools) and R-16 (no version record, so no rollback).
   - **"Down" wasn't covered.** No risk said what happens when the assistant stops on a busy day. I added it as **R-22**:
   - **Likelihood 3 × Impact 5 = 15 (High).** Likelihood 3 (possible: an outage landing on a busy day and delaying an urgent case about once every 2–10 years). Impact 5 because the register's scale counts **harm to an animal** as severe, even though the cost is about $10,000–$30,000.
   - Owner: practice owner.

## Practice

**The question:** the X-ray assistant goes down on a busy Saturday. Should the clinic fail open or fail closed, and why?

**My answer:**

> The X-rays should wait until a vet reads them, especially the urgent ones. Since it's a busy day, there's more business impact that could happen.

**What feedback added to my answer:**

- **Name the damage.** Instead of "business impact", say what happens: an urgent X-ray could be missed, a pet could be hurt, and the clinic could lose the owner's trust.
- **Waiting has a cost too.** An urgent X-ray could get stuck at the bottom of a long line, so the plan needs the sickest pets first and a second vet to call in.

## Common mistake

**Planning only for "it's down".** A model can be online, fast and wrong. "Is it up?" and "is it right?" are two different checks.

**Leaving fail open or fail closed to the tech team.** It decides whether the clinic risks a missed injury or a long wait, so the business has to choose.

**Writing "a person will do it" without counting.** Work out how many the person can really handle on the busiest day.

**Never trying the fallback.** The first time staff use it shouldn't be the day they need it.
