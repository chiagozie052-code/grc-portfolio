# 12.2 – Putting a mixed list in order

[← Back to Module 12](README.md)

## What I learned

A real risk list mixes everything together: old computers, backups, AI tools. The job is to put them in one order, by **how bad it is and how likely it is**, not by how new or strange it sounds.

An everyday picture is **four problems at home on the same day**.

| Problem at home | What it stands for | Where it goes |
|---|---|---|
| The front lock is broken, and burglars are hitting my street this week | A weakness attackers are **already using** | **First.** I'm not guessing if it could happen. It's happening |
| The smoke alarm has no battery, and it's nobody's job to check it | A system with **no monitoring and no owner** | **Higher than it looks.** Any fire goes unnoticed, and the fix is cheap |
| I have a spare key I've never tried | An **untested backup** | **Next.** I only find out it doesn't work on the day I need it |
| Someone drew something silly on my garage | **Embarrassing** output from a chatbot | **Last.** It's real and I'll clean it up, but nobody gets hurt |

Being new doesn't move a problem up the list, and being unfamiliar doesn't move it down. An AI risk gets the same two questions as a broken lock.

**In short:**

> Already being used by attackers goes first. Nobody watching it goes higher than it looks. Embarrassing goes lower than it sounds.

## My example

At [Harbor Lane Pet Clinic](../00-company), four problems land on the operations manager's desk on the same morning.

*(The attack news and the chatbot joke are made up for this example.)*

| Order | Problem | Why it goes here |
|---|---|---|
| **1** | A front-desk PC is missing an update, and attackers are using that gap right now (**R-04**) | Ransomware could stop invoicing and ordering for up to a week, about $60,000 |
| **2** | Nobody checks whether the X-ray assistant is still accurate, and nobody owns it (**R-11**) | It could miss fractures for months, and a pet could go home with a broken leg. Naming an owner takes one meeting |
| **3** | Nobody has ever tried to restore a backup (**R-13**) | It does nothing on a normal day, but it makes problem 1 much worse |
| **4** | The chatbot made a rude joke about cats (**R-27**, new) | A screenshot and some annoyed cat owners. A bad week, not a hurt pet |

Two of the four are about AI. One is near the top and one is at the bottom, so "it's AI" didn't decide anything.

## How I applied it

1. I compared my order with the **scores in the [risk register](../risk-register)**:

   | Problem | Score in the register | If attackers are using it now |
   |---|---|---|
   | Front-desk PC (R-04) | 3 × 5 = 15 | Likelihood goes to 5, so 5 × 5 = **25** |
   | X-ray assistant (R-11) | 4 × 5 = 20 | 20 |
   | Untested backups (R-13) | 3 × 4 = 12 | 12 |
   | Chatbot joke (R-27) | 3 × 2 = 6 | 6 |

   On a normal day R-11 scores higher than R-04. The attack news is what swaps them. So a score is only as good as the day it was written, and news like that is a reason to look at it again. **I didn't change R-04's real score**, because the attack is part of the example.

2. I checked the register for each problem. The first three were already there. The chatbot risks (R-09 and R-12) are about **harmful advice and leaked details**, not embarrassment, so I added **R-27**:
   - **Likelihood 3 × Impact 2 = 6 (Low).** Possible: about once every 2–10 years. Cost about $1,000–$5,000, mostly staff time and apologies (my estimate).
   - Owner: operations manager.
   - It's the **first Low** in the register. Writing it down as Low is useful, because the next time someone panics over a screenshot, the clinic has already agreed how big it is.

## Practice

**The question:** put three clinic problems in order: the chatbot made a rude joke about cats, a front-desk PC is missing an update attackers are using now, and nobody checks whether the X-ray assistant is still accurate.

**My answer** *(wording tidied)*:

> 1. **The front-desk PC** goes first, since attackers are already using that gap.
> 2. **The X-ray assistant** is higher than it looks, because any wrong output that goes unnoticed puts people outside the clinic at risk.
> 3. **The chatbot joke** is real but smaller.

All three were in the right order. ✅

**What feedback added to my answer:** say what the harm is. "Puts people at risk" is vague. "A pet could go home with a broken leg" tells the owner why it's second.

## Common mistake

**Putting the AI risk first because it's new.** Or last, because nobody understands it. Both skip the real questions.

**Ignoring "nobody owns it" because nothing has gone wrong yet.** If nobody is looking, nobody would know.

**Letting the loudest problem win.** A funny screenshot gets everyone's attention. A missing update doesn't.

**Leaving the score alone when the facts change.** Once attackers are using a weakness, "possible" is out of date.
