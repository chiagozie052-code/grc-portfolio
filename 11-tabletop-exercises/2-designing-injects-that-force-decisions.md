# 11.2 – Designing injects that force decisions

[← Back to Module 11](README.md)

## What I learned

An **inject** is a surprise update that the person running a tabletop (see [11.1](1-what-a-tabletop-can-establish.md)) hands out partway through.

An everyday picture is **planning an outdoor birthday party**.

- *"What would we do if it rained?"* gets me "we'd figure it out." Nobody decided anything.
- *"It just started raining. The hall next door is free, but it costs $200 and they need an answer in 5 minutes."* Now somebody has to choose: spend the money, or risk a wet party. And we find out who is even allowed to spend $200.

### What a good inject does

| It... | With the party |
|---|---|
| **Gets worse** | First clouds, then rain, then the cake table is getting wet |
| **Forces a hard choice** | Pay $200, or risk the rain. Both cost something |
| **Is a bit unclear** | One weather app says 10 minutes of rain, another says all afternoon |
| **Involves other people** | Whoever holds the money, whoever calls the guests, whoever moves the food |

### What a bad inject does

| Mistake | With the party | Why it hurts |
|---|---|---|
| **The gotcha** | "The hall was double-booked all along, and you never asked!" | Nobody could have known, so people feel tricked and stop being honest |
| **The impossible event** | "A tornado, a flood and a power cut, all at once" | Nobody believes it, so nobody takes it seriously |
| **Grading the people** | "Sam froze and picked wrong" | People protect themselves instead of saying what they'd really do |

We're testing **the plan**, not the people. I'd say that out loud before starting.

**In short:**

> A good inject makes somebody choose, with a cost either way and not quite enough information. If the answer is obvious, it isn't testing anything.

## My example

At [Harbor Lane Pet Clinic](../00-company), **PawTrack goes down on a busy Saturday morning**. Twenty minutes in, what update do I hand the group?

**My version:**

> Nobody on the IT team is around to restore PawTrack until Monday. Either we risk being unable to help customers, or we pay $1,000 for a third-party IT staffing team to come and fix the issue within minutes.

It already does the main job: there's a real choice, and both sides cost something.

**The sharpened version, after feedback:**

> It's 9:20 a.m. and the waiting room is full. The IT contractor isn't answering and may not be back until Monday. PawTrack is hosted by its vendor, and nobody knows yet whether the fault is **theirs** or **our own internet**. An outside IT company can come for **$1,000**, but they can't promise a fix, and they'd need access to our network. They want an answer in **10 minutes**. What do you do, and who decides?

## How I applied it

1. I compared the two versions to see **what made the second one harder**:

   | My version | Sharpened | Why |
   |---|---|---|
   | The fix works "within minutes" | They can't promise a fix | If $1,000 surely fixes it, paying is the obvious answer |
   | PawTrack just needs restoring | It could be the vendor or our internet | If the fault is at the vendor, an outside team can't fix it and the $1,000 is wasted |
   | The outside team comes and fixes it | They need access to our network | Now it's also a security decision: letting strangers in, in a hurry |
   | No deadline | 10 minutes to answer | The group can't put the decision off |

2. I wrote down **what each choice costs**, to check that none of them is free:

   | Choice | What it costs |
   |---|---|
   | Pay the outside team | $1,000 that may fix nothing, plus strangers on the network |
   | Wait for the vendor or the contractor | Delayed visits and unhappy owners, maybe all weekend |
   | Carry on with paper for the sickest pets only | Vets work without the pet's history, other owners are sent home, and it all gets typed in later |

3. I listed the **questions I'd listen for**, because they show whether the plan works:

   - Who can say yes to $1,000 on a Saturday?
   - Has anyone called the PawTrack vendor, and who has the number?
   - Has anyone checked whether the fault is ours? Opening PawTrack on a phone using mobile data, not the clinic Wi-Fi, is a quick clue.
   - Who decides what an outside company may touch, and who takes the access away afterwards?
   - Who tells the owners in the waiting room, and what do they say?

4. I wrote the **finding I'd expect**, aimed at the plan and not at a person:

   > ❌ "The front desk didn't know what to do."
   >
   > ✅ "The plan doesn't say who can approve emergency spending, or let in outside IT help, when the practice owner can't be reached."

   This exercise hasn't been run yet, so that's what I expect to find, not a result.

5. I checked the [risk register](../risk-register). R-07 covers the contractor being unavailable, and R-08 covers the internet router failing. Neither one covers **nobody knowing who can decide**, so I added **R-25** (3 × 3 = 9, Medium). The fix is mostly one written page: who decides, up to how much, who the backup is, and what outside help may touch.

## Common mistake

**An inject with an obvious answer.** "Pay $1,000 and it's fixed in minutes" isn't a hard choice. Take away the sure thing.

**The gotcha.** If nobody could have known, the only lesson is "don't trust the exercise."

**Stacking up disasters.** One believable problem that gets worse beats five at once.

**Writing findings about people.** "Sam froze" fixes nothing. "The plan doesn't say who decides" can be fixed on Monday.
