# 08.1 – What a standby arrangement buys

[← Back to Module 08](README.md)

## What I learned

My everyday picture is **making dinner when the stove breaks**. I can prepare for that day in three ways:

| Standby | Stove version | What's ready | Back in | Cost while nothing is wrong |
|---|---|---|---|---|
| **Cold** | An empty spot in the kitchen and a store's phone number | Space and a plan. Everything still has to be set up | Days to weeks | Low |
| **Warm** | A camping stove in the closet | The equipment, plus a slightly older copy of the data. Someone switches it on, checks it and moves people over | Hours | Medium |
| **Hot** | A second stove, already on | Everything, running all the time with up-to-date data | Minutes | High, every single day |

All three get dinner made. What I'm paying for is **a shorter wait**.

So the choice starts with the **RTO** (the target for being back up, from [07.1](../07-business-continuity/1-what-the-continuity-numbers-mean.md)). Then I pick the **cheapest option that meets it**.

### Two traps

1. **Capacity: is it big enough?** A camping stove can't cook for 20 people. A standby that's too small starts on time, then crashes when everyone uses it.
2. **Correlation: can one problem break both?** If both stoves use the same gas line, one leak stops both. Two systems that share a login service, or anything else they can't run without, can go down together, however far apart they are.

**In short:**

> A standby buys time back. Start with the RTO, pick the cheapest option that meets it, then check two things: can it carry a full day's work, and what does it share with the main system?

## My example

**PawTrack** is the cloud app that runs appointments and pet records at [Harbor Lane Pet Clinic](../00-company). Its RTO is **3 hours**, and a full recovery today takes about **7 hours**. The vendor hosts it, so "a warm site" here means the vendor keeps a second copy of PawTrack in another location, ready to switch to.

| Option | Back in | Meets the 3-hour RTO? | Decision |
|---|---|---|---|
| **Cold** | Days | ❌ No | Too slow. Vets would be without pet records for days |
| **Warm** | About 2.5 hours (worked out below) | ✅ Yes, just | **Choose this** |
| **Hot** | Minutes | ✅ Yes | The clinic would pay every day for speed it doesn't need |

**Where the 2.5 hours comes from.** These are my estimates, based on the steps in [07.2](../07-business-continuity/2-reading-a-schedule-against-a-target.md):

| Step | Today | With a warm standby |
|---|---|---|
| Find and fetch the right copy | 1 hour | Not needed, the copy is already there |
| Restore the database | 4 hours | Not needed |
| Switch the standby on | – | 30 minutes |
| Check the records are complete and correct | 1 hour | 1 hour |
| Reconnect the booking website, payments and staff sign-in | 1 hour | 1 hour |
| **Total** | **7 hours** | **2.5 hours** |

That leaves only 30 minutes to spare, so it has to be proven with a timed practice run.

**The two traps at the clinic:**

- **Capacity:** the standby has to carry **all three clinics on a busy Saturday**, not one clinic on a quiet Tuesday.
- **Correlation:** staff sign in to PawTrack with their **Microsoft 365** account. If the standby uses the same sign-in and Microsoft 365 goes down, **nobody can get into either one**. The standby would be running fine behind a locked door.

## How I applied it

1. I chose a **warm standby** for PawTrack. This fills in the standby fix already listed under **R-21** in the [risk register](../risk-register), so I didn't add that risk again.
2. I wrote down what to **prove before trusting it**. The vendor runs the test with the IT contractor, twice a year:
   - It's working in **under 3 hours**, timed from start to finish.
   - It copes with a busy Saturday's work from all three clinics.
   - Its data is **no more than 1 hour old**, which is PawTrack's RPO.
   - Staff can still get in when Microsoft 365 sign-in is down.
3. I named **who decides**: the practice owner, who set the 3-hour target, approves the cost.
4. I checked the register for the shared sign-in. [02.2](../02-assets-and-criticality/2-single-point-of-failure.md) spotted it as a single point of failure, but it never got its own line, and the standby wouldn't fix it. I added it as **R-23**:
   - **Likelihood 3 × Impact 3 = 9 (Medium).** Likelihood 3 (possible: a sign-in outage lasting several hours of a working day about once every 2–10 years). Impact 3 (significant: about $8,000–$16,000, or roughly a third to two-thirds of a day's income across the three clinics).
   - Fix: an **emergency way into PawTrack that doesn't use Microsoft 365**, for a few named people at each clinic, with its own multi-factor login. The emergency admin accounts from 02.2 only help if an admin is locked out. They don't help when Microsoft 365 itself is down.
   - Owner: operations manager (fix by PawTrack vendor and IT contractor).

## Practice

**The question:** PawTrack has an RTO of 3 hours. Would I pick cold, warm or hot, and why? What's one thing I'd check before trusting it?

**My answer:**

> Since PawTrack has an RTO of 3 hours, I would pick a warm site. Before trusting it, I would check that it can handle PawTrack's data without failing.

**What feedback added to my answer:**

- **Say why not the others.** Cold takes days, so it misses the target. Hot would meet it, but costs more than the clinic needs. That shows I compared all three.
- **Make the check specific.** "Handle the data" becomes "handle all three clinics on a busy Saturday".
- **Time it.** Warm means "hours", so a practice run has to prove it's under 3.
- **Name the damage.** If the standby fails, vets could be treating pets without seeing their allergies.

## Common mistake

**Making hot the default.** It's the fastest, so it sounds like the safe choice. For a system that can wait two days, like the booking website, that money would do more good somewhere else.

**Thinking a second location is automatically separate.** Distance doesn't help if both copies need the same login. Ask what they **share** before asking how far apart they are.

**Sizing the standby for a quiet day.** It passes a small test, then falls over in the first busy hour.

**Trusting "hours" without timing it.** 2 hours meets the clinic's target and 5 hours doesn't, and both count as warm.
