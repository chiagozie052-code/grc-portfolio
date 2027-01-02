# 11.3 – Reading the room for findings

[← Back to Module 11](README.md)

## What I learned

During a tabletop, lots of things happen in the room. Only some of them belong in the report.

An everyday picture is **a school play rehearsal**.

- *"Tom looked nervous"* is **noise**. It's about one person on one day.
- *"Nobody knows who opens the curtain"* is a **finding**. It will go wrong on the night too, whoever is on stage.

I ask two questions to tell them apart:

1. **Could someone who wasn't in the room fix it?** They can give the curtain job to somebody. They can't fix Tom's nerves from a report.
2. **Would it change how a real emergency goes?** If not, it's not worth writing up.

### Four kinds of finding

| What I hear | Kind | At the rehearsal |
|---|---|---|
| **"No yes"**: nobody can approve it | **Authority gap** | Nobody is allowed to say "start late" |
| **"No facts"**: nobody has the information | **Information gap** | Nobody has the list of who's in which scene |
| **"False promise"**: the plan says something that isn't true | **Assumption failure** | The plan says a costume change takes 1 minute. It takes 5 |
| **"I thought you did it"**: each side counted on the other | **Coordination failure** | The music team and the stage crew each thought the other had the microphones |

**In short:**

> A finding is something wrong with the plan that somebody can fix later. If it's only about how one person acted, leave it out of the report.

## My example

At [Harbor Lane Pet Clinic](../00-company), the group talks through **PawTrack going down on a busy Saturday** (the scenario from [11.2](2-designing-injects-that-force-decisions.md)).

*(The clinic hasn't run this exercise. These are made-up examples of what someone might notice.)*

| What I noticed | Finding? | Kind |
|---|---|---|
| Nobody knew who could approve $1,000 for outside help | ✅ Yes | Authority gap |
| Nobody could say which pets had surgery, because the list is only in PawTrack | ✅ Yes | Information gap |
| The plan says 3 hours to restore, but it really takes about 7 | ✅ Yes | Assumption failure |
| The IT contractor and the operations manager each thought the other was calling the PawTrack vendor | ✅ Yes | Coordination failure |
| The new receptionist spoke very quietly | ❌ Leave out | About one person, not the plan |

If the receptionist needs help, a kind word afterwards is the right place for it, not a report.

## How I applied it

1. I turned each finding into **a fix with an owner**. If I couldn't name a fix, it probably wasn't a finding:

   | Finding | Fix | Owner |
   |---|---|---|
   | No one can approve the $1,000 | One-page decision sheet with a spending limit and a named backup | Practice owner |
   | No surgery list without PawTrack | Print the surgery and medication list every morning, and again when it changes | Operations manager |
   | 3 hours is really 7 | Correct the plan, and time a real restore | Practice owner (fix by PawTrack vendor) |
   | Nobody called the vendor | Name one person, and one backup, who makes that call | Operations manager |

2. I checked whether any finding **changes a risk score**. The false promise is the one to chase, because scores are built on promises like "back in 3 hours". Here, **R-21** already uses 7 hours, so its score stays the same. If it had been scored using 3 hours, I'd have to score it again.

3. I checked the other findings against the [risk register](../risk-register):

   - **R-25** already covers nobody being able to approve spending. I widened it to include **closing the clinic for the day**, because it's the same missing page.
   - The **surgery list** wasn't covered. The printed sheets in R-21 are for writing down new visits, and they don't say which pets are already in the building and what medicine they need. I added **R-26** (2 × 5 = 10, Medium).
   - **Nobody calling the vendor** makes any PawTrack outage longer, so I added a named caller to the R-25 decision sheet instead of adding a new risk.

## Practice

**The question:** for each of these, is it a finding, and which kind?

| What was noticed | My answer | Why |
|---|---|---|
| The plan says backups restore in 3 hours, but the IT contractor says 7 | **Assumption failure** | The plan made a false promise |
| Nobody knows who's allowed to close the clinic for the day | **Authority gap** | There's no one who can say yes |
| The new vet tech had to ask what PawTrack was | **Leave out** | It's about one new person, not the plan |

I got all three right, on my second round. What I mixed up in the first round is below.

## Common mistake

**Turning a person into a finding.** In my first round I called a quiet receptionist an "assumption failure". Nothing in the plan was wrong, so it should be left out.

**Mixing up "no yes" and "no facts".** I also called the missing surgery list an authority gap. But nobody needed permission. They needed **information**. My check now: would a "yes" from the boss solve it? If not, it isn't an authority gap.

**Naming people in the report.** Next time, everyone will stay quiet to be safe.

**Stopping at the report.** If a finding shows that a number in the risk register is wrong, the register has to change too.
