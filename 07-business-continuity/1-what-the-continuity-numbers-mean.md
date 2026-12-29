# 07.1 – What the continuity numbers mean

[← Back to Module 07](README.md)

## What I learned

My everyday picture is a **freezer full of food in a power cut**.

- After a certain number of hours, the food is **spoiled**. No repair after that point brings it back.
- So I don't aim to fix the power at the last minute. I aim to have it back **well before** then.
- The time in between is my **safety margin**, in case the electrician is late.

A business has the same limits for each thing it does:

| Term | Plain meaning | Freezer version |
|---|---|---|
| **MTD** (Maximum Tolerable Downtime) | The point where being down does damage the business **can't accept** | The food is spoiled |
| **RTO** (Recovery Time Objective) | The **target** for being back up. Always **shorter** than the MTD | When I plan to have the power back |
| **Margin** | MTD minus RTO: room for things to go wrong | Spare time if the electrician is late |

There's a third number that isn't about downtime at all. The **RPO** (Recovery Point Objective) is how much **data** the business can afford to lose, counted back from the moment of failure. It depends on how recent the last good copy is. [Part 2](2-reading-a-schedule-against-a-target.md) shows how to check the RTO and RPO against a real backup schedule.

**Memory trick:** **M**TD is the **M**ost we can take. R**T**O is the **T**ime we aim for. R**P**O is the last good **P**oint.

### Where the numbers come from

They come from a **business impact analysis (BIA)**. For each thing the business does, ask the people who run it:

1. As the outage gets longer, **what goes wrong**, and what does it cost?
2. **When does it become unacceptable?** That's the MTD.
3. How far before that do we need to be back? That's the RTO.
4. How much data could we lose and still cope? That's the RPO.

The **business** sets these numbers, not IT alone, because every shorter target costs more money. IT's job is to say what each target would take and what it would cost.

### Not everything gets the same target

Giving every system a 1-hour target sounds safe, but it goes wrong in one of two ways: the clinic pays for expensive standby systems it doesn't need, or it writes down promises it can't keep. **Tiers** put the money where the harm grows fastest.

**In short:**

> The MTD is the limit, the RTO is the target, and the gap between them is the safety margin. The RPO is a separate question about lost data. The business sets all three by looking at how the harm grows over time, and only the most critical systems get the tightest targets.

## My example

I ran a small BIA for **PawTrack** at [Harbor Lane Pet Clinic](../00-company), asking what happens as an outage goes on:

| Time down | What happens at the three clinics |
|---|---|
| 1 hour | Annoying. Staff use printed sheets, and check-in is slow |
| 3 hours | Queues build, vets are treating pets without their history, and invoices pile up |
| **6 hours** | **Unacceptable.** Most of the day's visits are cancelled, emergencies go elsewhere, and drug-log entries are getting hard to rebuild |
| 1 day | About $24,000 in lost income (around $8,000 per clinic), plus days of typing records back in |

The harm jumps between 3 and 6 hours. So the **MTD is 6 hours** and the **RTO is 3 hours**, which leaves a **3-hour margin**. The **RPO is 1 hour**, because staff can remember and retype about an hour of visits, but not a whole day.

## How I applied it

1. I used the tiers from [02.1](../02-assets-and-criticality/1-what-makes-an-asset-critical.md) to set different targets for different systems:

   | System | Tier | MTD | RTO | Margin | RPO | Why |
   |---|---|---|---|---|---|---|
   | **PawTrack** | 1 – Critical | 6 hours | 3 hours | 3 hours | 1 hour | The clinics can't run properly without it |
   | **Online booking website** | 2 – Important | 3 days | 2 days | 1 day | 4 hours | Owners can phone instead. The 2 days matches the outage already accepted in [R-18](../risk-register) |
   | **Pet-food shop stock list** | 3 – Can wait | 2 weeks | 1 week | 1 week | 1 week | It can be done on paper, or by counting the shelves |

2. I named **who decides**: the practice owner signs off the numbers, using the impact table above, with the operations manager and finance lead. The IT contractor and vendors say what each target would cost.
3. I compared the PawTrack limit with what [part 2](2-reading-a-schedule-against-a-target.md) found. A full recovery takes about **7 hours**. That misses the 3-hour RTO and also goes past the **6-hour MTD**, so there's no margin left at all.
4. I checked the [risk register](../risk-register). That gap is already recorded as **R-21**, so I **didn't add a new risk**.

## Practice

*The 8-hour figure is made up for this exercise only. It isn't one of the clinic's real targets.*

**The question:** the clinic says it can survive **8 hours** without card payments before the damage is too much. The IT contractor sets the RTO at **8 hours**. What's wrong with that, and what would I suggest?

**My answer:**

> What's wrong is that 8 hours is the MTD, and the RTO should be shorter than the MTD. So I would make the RTO shorter, to lessen the damage.

**What feedback added to my answer:**

- **Give a number.** For example, a **4-hour RTO** leaves **4 hours of margin** before the 8-hour limit.
- **Say why the margin matters.** Something can go wrong during the recovery itself, like a restore that fails the first time. With no margin, any delay goes straight past the limit.
- **Say who decides.** The business should set the target, not the IT contractor. The contractor's part is to say what a 4-hour target would take and cost.

## Common mistake

**Setting the RTO equal to the MTD.** That leaves no margin. One late phone call and the clinic is past the point it said it couldn't accept.

**Mixing up the RTO and the RPO.** One is about time down and the other is about data lost. A quicker restore doesn't bring back records that were never copied.

**Giving everything the tightest target.** If the stock list gets the same 1-hour promise as PawTrack, the clinic wastes money or stops believing its own plan.

**Letting IT pick the numbers alone.** Show the business how the harm grows hour by hour, and let them choose. Then they own the target and the cost that comes with it.
