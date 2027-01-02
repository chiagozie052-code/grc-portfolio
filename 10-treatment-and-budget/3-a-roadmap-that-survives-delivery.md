# 10.3 – A roadmap that survives delivery

[← Back to Module 10](README.md)

## What I learned

An everyday picture is **cooking Thanksgiving dinner**. The turkey is the most important dish, but I can't just start with it and hope:

| In the kitchen | The idea | In risk work |
|---|---|---|
| The turkey has to thaw before it can roast | **Dependency** | Some fixes can't start until another one is finished |
| There's only one oven | **Capacity** | The team only has so many hours, however long the list is |
| Snacks go out early, so nobody gets grumpy | **Momentum** | A few quick fixes early show people the plan is working |
| "Dinner's at 6, because the turkey is still thawing" | **Honest delays** | When something waits, say why, until when, and who agreed |

So the risk score tells me what **matters** most. It doesn't tell me what to **do** first. If I only follow the scores, I can get stuck on a big fix that isn't ready to start, while small ones that were ready sit there untouched.

**In short:**

> Start with what unblocks other work. Only plan what the team has hours for. Finish something early. When something has to wait, write down why, until when, and who agreed.

## My example

At [Harbor Lane Pet Clinic](../00-company), the **IT contractor** does about 10 hours a week, and is fully booked until March. About half of those hours go to everyday support, so I'm planning on about **20 hours a month** for fixes from March. *(The split and the hours below are my estimates.)*

Most fixes on the [risk register](../risk-register) need that one person. That's the clinic's "one oven".

Here's what depends on what:

- **Login records need separate logins first.** Front-desk staff share a login on some PCs. A record that says "front desk logged in" doesn't tell us who it was.
- **Alerts need login records first.** Nothing can warn us about a strange login if logins aren't being recorded.
- **A restore test needs a backup first.** The Microsoft 365 files don't have a separate one yet.

### The roadmap

| When | What gets done | Who does it | Contractor hours | Why then |
|---|---|---|---|---|
| **January** | List every PawTrack account and what it can see. Turn off the ones nobody needs (R-01) | Operations manager | 0 | Unblocks the login work, and it's a quick win |
| **January** | Name an owner for each AI tool (R-11) | Practice owner | 0 | First step on the highest score in the register, and it takes one meeting |
| **February** | Multi-factor login on the booking admin panel (R-10) | Web agency | 0 | Different team, so it doesn't need to wait for the contractor |
| **March** | Separate front-desk logins, then multi-factor login for everyone (R-02), then PawTrack login records for **every** account (R-19) | IT contractor | 18 | First month with hours free, in the order the steps depend on each other |
| **April** | Separate Microsoft 365 backup and automatic patching (R-04) | IT contractor | 15 | Needs the money approved first (see [10.4](4-asking-an-executive-for-a-decision.md)) |
| **May** | First timed restore test (R-04, R-13), then login and mass-file-change alerts (R-19) | IT contractor | 12 | Needs the backup and the login records |

By the end of February, three things are done without using a single contractor hour.

## How I applied it

1. I compared my order with **going strictly by score**:

   | | Strictly by score | My roadmap |
   |---|---|---|
   | **January** | Start everything on R-11 (score 20), including monthly AI performance reviews that have no records to review yet | Do the part of R-11 that's ready: name the owners |
   | **February** | R-02 (score 16) waits for the contractor, and everything below it waits too | The web agency fixes R-10 |
   | **What the owner sees by March** | Nothing finished | Three things finished |

2. I wrote down **what's waiting and why**, so a delay is a decision and not something that got forgotten:

   | Waiting | Why | Until | Who agrees | What helps until then |
   |---|---|---|---|---|
   | Multi-factor login for all staff (R-02, High) | The contractor is booked, and shared logins have to be split first | March 31, 2027 | Operations manager | Remind staff how to spot a fake login email, and who to call |
   | PawTrack login records (R-19) | Same contractor, same month | March 31, 2027 | Operations manager | Turn off accounts nobody needs |
   | Backup and patching (R-04, High) | The money isn't approved yet | April 30, 2027 | Operations manager | Ask for the decision now |

   R-02 is the one I'd push on. If the contractor can free up a few hours in February, that's where they should go.

3. I'd **show the plan to the contractor before the practice owner sees it**. They know if 18 hours in March is realistic. It's better to hear "no" from them in January than to miss the date in March.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**. R-19 already covers a stolen login nobody notices, including in PawTrack, so I added the login records and the weekly review to its control. The scores don't change until the work is done.

## Practice

**The question:** the clinic wants to check PawTrack logins for anything strange, but login records aren't turned on yet. What goes first?

**My answer:**

> 1. List all the accounts, and who has access to what.
> 2. Turn on login records for the users who can see sensitive data in PawTrack.
> 3. Work on turning on login records for every other account that logs in to PawTrack.
> 4. Turning on login records starts in March, because the IT contractor is booked until then. The operations manager has accepted the risk until that date.

**What makes the answer work:** the steps are in an order that can really happen, the sensitive accounts come first, and the delay has a reason, a date and a name.

**What feedback added to my answer:**

- **Turn records on for everyone at once, and review the sensitive accounts first.** Turning them on is often one setting. Reading them is what takes the time.
- **Say who reads them.** The operations manager reviews them every week. A record nobody reads doesn't catch anything.
- **Add a safety net until March.** Turn off the accounts nobody needs, so there are fewer to worry about while we wait.

## Common mistake

**Working straight down the list by score.** The top one may be waiting on something else, and then nothing gets finished.

**Planning more hours than people have.** A plan that needs 60 hours from someone with 20 is already late.

**Leaving all the good news for the end.** If nothing is finished for months, people stop believing the plan.

**Letting things slip quietly.** "We'll get to it" isn't a date. Write down the reason, the date and the name.
