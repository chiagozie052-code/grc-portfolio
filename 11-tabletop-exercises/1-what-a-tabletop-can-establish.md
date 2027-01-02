# 11.1 – What a tabletop can establish

[← Back to Module 11](README.md)

## What I learned

A **tabletop exercise** is a practice emergency that people talk through around a table. Nobody touches a real system.

An everyday picture is **a family planning for a power cut at the kitchen table**. They find out who checks on grandma, and that nobody knows where the flashlight is. That's useful. But they still don't know **whether the flashlight turns on**, because nobody picked it up and tried it.

| A tabletop can show | A tabletop can't show |
|---|---|
| Whether people know their jobs | That a backup restores |
| Who decides, and who to call next | That a standby system takes over |
| Whether the plan is easy to find and up to date | That an alarm actually goes off |
| Whether the things we assumed are true | How people act at 3 a.m., tired and under pressure |

The last row on the left is often the most valuable. A plan can look fine for years until the person who has to do the step says, "I can't do that."

The last row on the right is why a smooth exercise is only weak proof. Being calm in a meeting room is easy.

**In short:**

> A tabletop tests the plan and the decisions. It doesn't test the technology. To know the flashlight works, somebody has to switch it on.

## My example

At [Harbor Lane Pet Clinic](../00-company), the group talks through **ransomware on a front-desk PC** (risk **R-04**) on a Saturday.

*(The exercise, the one-hour rule and the finding below are made up to show how this works. They aren't results.)*

> **The plan says:** infected front-desk PCs are disconnected from the network within one hour.
>
> **Facilitator:** "It's Saturday at 10 a.m. Who disconnects it?"
>
> **Front desk:** "The IT contractor."
>
> **Facilitator:** "Do they answer on weekends?"
>
> **Operations manager:** "...No."

So the one-hour promise only works on weekdays. Nobody touched a computer, and the clinic still found a hole in its plan.

## How I applied it

1. I wrote the **finding** with the Now / Should / So what layout from [04.4](../04-vulnerability-and-gap-analysis/4-writing-gap-findings.md):

   | | |
   |---|---|
   | **Now** | Only the IT contractor knows how to disconnect a PC, and they don't answer on weekends |
   | **Should** | Someone on every shift can do it within an hour, using a one-page guide with pictures |
   | **So what** | Ransomware could spread from Saturday until Monday |

2. I matched each thing the clinic wants to know to **the test that can really prove it**:

   | What we want to know | Does a tabletop prove it? | What does |
   |---|---|---|
   | Does everyone know who decides? | Yes | The tabletop |
   | Is the plan's phone list right? | Partly. We can see if it's missing | Calling the numbers |
   | Can we get the files back from a backup? | **No** | A timed restore test (see [08.3](../08-disaster-recovery/3-an-untested-backup-is-a-hypothesis.md)) |
   | Would someone notice an attack at night? | **No** | Setting off a test alert after hours and seeing who responds |

3. I wrote the **limits statement** that belongs in the exercise report, so nobody later uses it to prove more than it does:

   > This was a discussion only. No systems were touched, no backup was restored and no alert was tested. It shows whether our plan and roles are clear. It doesn't show that we can recover.

4. I checked the [risk register](../risk-register) and **didn't add a new risk for this lesson**. R-07 already covers depending on one contractor, R-19 covers attacks that run unnoticed over a weekend, and R-13 covers backups nobody has tried to restore.

## Common mistake

**"The tabletop went well, so we're ready."** It went well on paper. Nothing was tested.

**Leaving the limits out of the report.** Months later, someone could quote it as proof that the backups work.

**Only inviting IT.** The gap shows up when the person who has to do the step is in the room.

**Ending with no findings written down.** If nobody writes up the gap, gives it an owner and sets a date, the meeting was just a chat.
