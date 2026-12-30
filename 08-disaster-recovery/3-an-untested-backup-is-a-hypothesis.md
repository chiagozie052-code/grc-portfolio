# 08.3 – An untested backup is a hypothesis

[← Back to Module 08](README.md)

## What I learned

My everyday picture is a **fire drill**.

A building can have an escape plan on every wall and still get people hurt. Nobody knows if the plan works until they've **walked it**: is the back door locked, how long does it take, and does the night staff know where to go?

A backup is the same. A green check mark means **a copy was written**. It doesn't tell me whether I can get the business running again from it. Until someone restores it, "we can recover" is a guess.

### What the green check mark doesn't tell me

- Is the copy **complete**, and does it open?
- If it's encrypted, do we still have the **key**?
- Does it work with **today's version** of the app?
- Does anyone on shift **know the steps**?

### What makes a restore test count

| The test must be | Fire drill version | Why |
|---|---|---|
| **All the way to working** | Everyone is outside and counted, not just out of their chairs | Files on a disk don't help a vet. Staff have to sign in and see correct records |
| **Timed** | Someone holds a stopwatch | The RTO is a promise about time. With no clock, there's nothing to compare it to |
| **Done by whoever would be there on the day** | The night staff walk it too, not only the person who drew the plan | The expert may be asleep or on vacation |

### Keep one copy out of an attacker's reach

Ransomware attackers often go after the backups first, so the victim has no choice but to pay. If an everyday admin login can delete the backups, so can anyone who steals it. **At least one copy** needs to be one of these:

- **Offline:** not connected to the network, like a drive unplugged and locked away.
- **Immutable:** can't be changed or deleted for a set time, even by an admin.

**In short:**

> A backup that ran is not the same as a backup that works. Restore it all the way to a working system, time it, and have the people on shift do it. Then keep at least one copy that a stolen admin login can't touch, and test that copy too.

## My example

At [Harbor Lane Pet Clinic](../00-company), the vendor copies **PawTrack** every night at 1 a.m. Every morning the report is green. But **nobody has ever restored it**, so here's what the clinic really knows:

| Question | What the clinic can say today |
|---|---|
| Did the copy run? | ✅ Yes, the report is green |
| Can a vet open a pet's record from it and see the right allergies and medicines? | ❓ Nobody has tried |
| Would it be back within the **3-hour RTO**? | ❌ Not on paper: the steps add up to about 7 hours ([07.2](../07-business-continuity/2-reading-a-schedule-against-a-target.md)), and nobody has timed it |
| Could staff follow the steps without the IT contractor? | ❌ No, only the contractor knows how ([R-07](../risk-register)) |
| Is one copy safe from a stolen admin login? | ❓ Nobody has asked the vendor |

One green check mark, and not one of the other four questions has a good answer.

## How I applied it

1. I wrote a **restore test** for PawTrack, to run every 6 months:

   | | |
   |---|---|
   | **What** | Restore last night's copy to a separate test system, so the live one isn't touched |
   | **Who** | The vendor restores it. A front-desk lead and a vet check it, using the written steps. The IT contractor watches but doesn't help |
   | **Start the clock** | When someone says "PawTrack is down" |
   | **Stop the clock** | When the vet has opened 10 pet records and the allergies, medicines and last visit are right |
   | **Pass** | Under 3 hours, and no more than 1 hour of records missing |
   | **Keep** | The date, the time taken, who did it and what went wrong |

   I expect the **first test to fail** on both numbers, because of the gaps already in R-21. That's still useful: it turns an estimate into a real number.

2. I wrote down **two questions for the PawTrack vendor**: "Is at least one copy offline or immutable?" and "Which logins can delete our backups?"
3. I chose a type of protected copy for each system:
   - **PawTrack:** an **immutable** copy, because it can be made as often as the normal copies. The RPO is 1 hour, and a drive someone plugs in once a week would be days out of date.
   - **Microsoft 365 files:** when the separate backup is bought, it needs its own login and one immutable copy. Until then, the unplugged Friday drive from [06.1](../06-controls/1-five-kinds-of-control.md) is the offline copy, and up to a week of changes could be lost.
4. I checked the [risk register](../risk-register) for overlap and **didn't add a new risk**, because the gaps are already there. I made two fixes more specific instead:
   - **R-13** (backups nobody has restored): the restore test must now be timed, reach a working system and be checked by clinic staff.
   - **R-04** (ransomware, no separate Microsoft 365 backup): the new backup must include one copy a stolen admin login can't delete.
   - The scores stay the same until the fixes are in place and proven.

## Practice

**Question 1:** the IT contractor says, "The backup ran last night with a green check mark, so we're covered." What two things would I ask?

**My answer:**

> I would first ask if the people who need the information can access it after it's been restored. Then I would ask if the backup has been timed and meets the RTO.

**What feedback added to my answer:**

- **Time the restore, not the backup.** How long the copy takes to make doesn't matter to the RTO. How long it takes to get working again does.
- **Use the real number and the real people.** "Has anyone restored PawTrack in under 3 hours, and could a vet then check a pet's allergies and medicines?"

**Question 2:** an attacker steals the IT contractor's admin login, which can also open the backups. What could they do, and what would I change? *(Made up for practice. The clinic hasn't confirmed which logins can reach its backups.)*

**My answer:**

> If the admin can regularly log in to the backup, so can an attacker. What I would change is to set up a backup that's not connected to the network and is locked away. I would also have a backup that can't be changed or deleted.

**What feedback added to my answer:**

- **Finish the attacker's story.** They could delete the backups, then lock the live files, leaving the clinic with nothing to restore.
- **One protected copy is enough to start.** Offline or immutable both work. Having both is stronger, but it isn't the minimum.
- **Keep it fresh.** A locked-away copy from last month is safe but misses the RPO.
- **Test that copy too.** It's the one the clinic would depend on in an attack.

## Common mistake

**Reporting "100% of backups succeeded" as proof of recovery.** It only proves that copies were made. The better line is "last restored on this date, in this many hours, by these people".

**Stopping the clock when the files are back.** Checking the records and reconnecting everything takes time too, and the clinic is still down while it happens.

**Letting the expert run every test.** That proves the expert can do it. It doesn't prove the clinic can.

**Protecting a copy, then forgetting it.** An offline copy that's old or won't open is just another untested backup.
