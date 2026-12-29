# 07.2 – Reading a schedule against a target

[← Back to Module 07](README.md)

## What I learned

My everyday picture is a **video game with save points**.

When the console crashes, two separate things hurt:

- **How much do I have to replay?** That depends on when I last saved. If I only save once a day, I can lose a whole day of progress.
- **How long until I'm playing again?** That's restarting the console, loading the save, checking it's the right one and signing back in.

A faster console gets me playing sooner. It does **not** bring back progress I never saved.

A business has the same two numbers:

| Term | Plain meaning | Game version | What decides it |
|---|---|---|---|
| **RPO** (Recovery Point Objective) | The most **data** we can afford to lose, measured in time | How much I can stand to replay | **How often** a copy is made |
| **RTO** (Recovery Time Objective) | The longest we can afford to be **down** | How long I can stand to wait | **Every step** on the way back to working |

**Memory trick:** R**P**O looks **back** (the last good **P**oint). R**T**O looks **forward** (the **T**ime until we're running).

### The two sums

RPO and RTO are **targets**: what the business *wants*. The backup setup decides what it will actually *get*. Two quick sums show the difference:

1. **Worst data loss = the gap between copies.** One copy a night means up to about 24 hours lost, if the crash comes just before the next copy.
2. **Real time down = find the copy + restore it + check it + reconnect everything that uses it.** Not just the restore step.

If either answer is bigger than its target, the plan misses that target, even if every backup works perfectly.

### The fix has to match the number that's missed

| Missed target | What fixes it | What doesn't |
|---|---|---|
| **RPO** (losing too much data) | Copy more often: snapshots through the day, or continuous copying to a second system | Faster restore equipment |
| **RTO** (down too long) | A faster way back: a standby system ready to go, written steps, practice, automation | More frequent copies on their own |

**In short:**

> A target is a wish until someone does the sums. The gap between copies tells me how much data we could lose. The whole path back tells me how long we'd be down. They are two different problems, so they usually need two different fixes.

## My example

At [Harbor Lane Pet Clinic](../00-company), the PawTrack vendor copies the database **once a night at 1 a.m.** The practice owner says the clinic can lose **no more than 1 hour** of records and be down for **no more than 3 hours**.

**Sum 1: how much data could we lose?**

| PawTrack fails at | Last copy | Records lost |
|---|---|---|
| 9 a.m. | 1 a.m. | 8 hours (few records, since the clinics have just opened) |
| 5 p.m. | 1 a.m. | 16 hours, which is **the whole working day** at all three clinics |
| Just before 1 a.m. | 1 a.m. the day before | Almost **24 hours** (the worst case) |

**Sum 2: how long would we be down?** These are the vendor's estimates. Nobody has ever timed a real restore.

| Step | Time |
|---|---|
| Find and fetch the right copy | 1 hour |
| Restore the database | 4 hours |
| Check the records are complete and correct | 1 hour |
| Reconnect the booking website, payments and staff sign-in | 1 hour |
| **Total** | **7 hours** |

**The result:**

| | Target | What the setup can deliver | Met? |
|---|---|---|---|
| **RPO** (data lost) | 1 hour | Up to about 24 hours | ❌ No |
| **RTO** (time down) | 3 hours | About 7 hours | ❌ No |

**The tempting wrong fix:** the vendor offers a faster restore service that cuts the 4-hour restore to 2 hours. Total time down falls from 7 hours to 5. That's better, but still over 3 hours, and the clinic could **still lose a full day of records**.

## How I applied it

1. I wrote the gap up using **Now / Should / So what** from [04.4](../04-vulnerability-and-gap-analysis/4-writing-gap-findings.md):

   | | |
   |---|---|
   | **Now** | PawTrack is copied once a night, and a full recovery takes about 7 hours. |
   | **Should** | The practice owner needs to lose no more than 1 hour of records and be running again within 3 hours. |
   | **So what** | A failure late in the day would wipe out that day's visit notes, invoices and controlled-drug entries at three clinics, and close the system for most of a working day. |

2. I matched **one fix to each number**:
   - **For the RPO:** ask the vendor for copies every 30 minutes. That stays inside the 1-hour target with some room to spare.
   - **For the RTO:** ask the vendor for a standby copy of PawTrack that's ready to switch to, with written steps, and time a practice run twice a year.
   - **Until then:** each clinic keeps printed visit and drug-log sheets, so the day can be typed back in.
3. I checked the register for overlap. [R-05 and R-13](../risk-register) are about backups **nobody has tested**. This one is different: even if the backup works **perfectly**, it still misses both targets. So I added it as **R-21**:
   - **Likelihood 3 × Impact 4 = 12 (Medium).** Likelihood 3 (possible: a failure that needs a full restore about once every 2–10 years). Impact 4 (major: most of a day's income plus staff time to rebuild records, about $20,000–$40,000).
   - Owner: practice owner, who set the targets and can either fund the fixes or accept a longer target (fix by PawTrack vendor).

If the fixes cost more than they're worth, the honest choice is to **change the target and accept the risk on the record** ([05.3](../05-risk-scoring/3-risk-acceptance.md)), not to leave a 1-hour promise in the plan that nobody can keep.

## Practice

*The numbers here are made up for this exercise only. They aren't part of the clinic's real setup: [R-18](../risk-register) covers a different problem, the website's hosting server failing for up to 2 days.*

**The question:** the clinic's booking website is copied every 6 hours, and a restore takes 2 hours. The targets are an RPO of 1 hour and an RTO of 3 hours. Does it meet them?

| | Target | What the setup can deliver | Met? |
|---|---|---|---|
| **RPO** (data lost) | 1 hour | Up to 6 hours | ❌ No |
| **RTO** (time down) | 3 hours | 2 hours | ✅ Yes |

**My answer:**

> Since the clinic's booking website is copied every 6 hours, it doesn't meet the target RPO of 1 hour. To meet it, it needs more frequent backups: at least one every hour.

The 2-hour restore already meets the RTO, so no money is needed there.

**The trap:** a salesperson says, "Our new storage cuts your restore from 2 hours to 30 minutes, so your backup problem is solved." What do I tell the clinic manager?

> A faster restore doesn't solve the backup problem. Even though the system is back up in 30 minutes, every booking added since the last copy is still lost, and that could be up to 6 hours of bookings.

**What I tightened up:** I first said *all the saved data* would be lost. The saved data is the part that **comes back**. What's gone is whatever was added **after** the last copy.

## Common mistake

**Buying speed to fix data loss.** Faster restores help the RTO only. Data that was never copied can't be restored at any speed.

**Counting only the restore step.** The restore is 4 hours, but the clinic is down for 7. Finding, checking and reconnecting all count.

**Reading the target as if it were a fact.** "RPO: 1 hour" in a plan says what someone wants. The backup schedule says what they'll get. Always compare the two.
