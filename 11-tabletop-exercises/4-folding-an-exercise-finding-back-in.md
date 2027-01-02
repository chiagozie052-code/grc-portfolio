# 11.4 – Folding an exercise finding back in

[← Back to Module 11](README.md)

## What I learned

A finding isn't finished when it's written down. It usually has to change **two** things, and the second one gets forgotten.

An everyday picture is **a babysitter with a sick child**. The babysitter needs a parent's OK to go to urgent care, and can't reach either parent for hours.

| What changes | With the babysitter | At work |
|---|---|---|
| **The control** | The parents leave a signed note: "You can take them to urgent care. Call us afterwards" | Someone on the spot is allowed to act, and tells the boss after |
| **The assessment** | The parents thought help was 20 minutes away. It was really hours, so the risk was bigger than they believed | Every risk scored using the wrong time gets looked at again |

The signed note is called a **standing delegation**: permission given ahead of time, so nobody has to ask for it on the bad day.

### My 4-part template

| Part | What it says |
|---|---|
| **1. What we saw** | The fact from the exercise, with the time or number |
| **2. What it means for real** | What would keep going wrong during that time |
| **3. Fix the control** | Who can act, what they can do, and what happens next |
| **4. Fix the score** | Which risks used the old assumption, and need scoring again |

**In short:**

> Fix the thing that failed, and fix the number that assumed it would work.

## My example

At [Harbor Lane Pet Clinic](../00-company), the group talks through the **X-ray reading assistant being up but wrong** after a vendor update. The plan in [07.3](../07-business-continuity/3-continuity-for-an-ai-model.md) says to switch it off. I wrote that plan, and I never said **who** is allowed to.

*(The clinic hasn't run this exercise. The finding and its times are made up to show how this works.)*

> **What we saw:** only the practice owner could approve switching the assistant off, and it took **3 hours** to reach them. We had assumed it would be off within **20 minutes**.
>
> **What it means for real:** the assistant keeps giving wrong results for 3 hours, and vets keep seeing "no fracture found" on X-rays that have one.
>
> **Fix the control:** the **senior vet on duty** can switch the assistant off right away, without asking. From then on, a vet reads every X-ray before the pet goes home. The practice owner is told the same day.
>
> **Fix the score:** every risk that assumed 20 minutes gets looked at again: R-06, R-11 and R-16.

## How I applied it

1. I worked out **what the extra time means**, because "3 hours" on its own doesn't say much. On a busy Saturday the clinic takes about 40 X-rays. Over an 8-hour day, that's about 5 an hour (my estimates).

   | | Assumed: 20 minutes | In the example: 3 hours |
   |---|---|---|
   | X-rays read with a wrong assistant | about 2 | **about 15** |

2. I wrote the **standing delegation** as a few lines that could go on the clinic's emergency decision sheet (from **R-25**):

   | | |
   |---|---|
   | **Who** | The senior vet on duty. It's a role, so there's always someone, whoever is on shift |
   | **Can do** | Switch the X-ray assistant off at once |
   | **Then** | A vet reads every X-ray, sickest pets first |
   | **Tell** | The practice owner, the same day |
   | **Can't do** | Switch it back on. That needs the return-to-use check in [08.4](../08-disaster-recovery/4-the-service-is-back-is-it-recovered.md) |

3. I practiced the **rescoring**, as an example only:

   | Risk | What the longer time could change |
   |---|---|
   | **R-06** Vet trusts a wrong reading | Impact is already 5, the top of the scale, so the score can't show it. The **cost estimate** could go up, because more pets could be affected |
   | **R-11** Nobody watches the AI tools | The same: impact is already 5, so look at the cost |
   | **R-16** Updates with no approval or version record | The same, plus more X-rays to go back and check |

   I learned something here: when a score is already at the top, a worse finding **doesn't move the number**. So I can't only look at the score. I have to check the cost behind it too.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**, because R-11 already covers nobody being in charge of the AI tools. I added "a named role on every shift who can switch each tool off" to its controls. That gap is real in the clinic's plan, whether or not the exercise is run. **No scores or costs changed**, because a made-up exercise isn't evidence.

## Practice

**The question:** an exercise shows that the only person who can switch off an AI model couldn't be reached for hours. Write up what has to change.

**My draft** *(my exercise was about a fraud model at a different kind of company, so I've moved my draft to the clinic and tidied the wording)*:

> In the exercise, taking the X-ray assistant out of use needed sign-off from the practice owner, who could not be reached for 3 hours. In a real incident, the assistant could keep missing fractures for those 3 hours. We need a standing delegation of authority, so someone can switch the assistant off right away and tell the practice owner afterwards, and we fall back to a vet reading the X-rays. We had assumed it would only take 20 minutes, so the scores for the risks about wrong results are too low and need to be looked at again.

**What makes the draft work:** all four parts are there, and it fixes the score as well as the control.

**What feedback added to my drafts:**

- **Name a role that's always on shift.** "Someone" could mean nobody. One named person could be on vacation.
- **Say what they can do.** An early draft said the manager could "sign off". "Can switch it off" is clearer.
- **Only use numbers I can back up.** If the plan never said 20 minutes, I can't write that it did. In this example it's part of the made-up story.
- **Rescore every risk that used the wrong time,** not just one.

## Common mistake

**Fixing the control and forgetting the score.** The sheet gets written, but the register still says the problem lasts 20 minutes.

**Swapping one bottleneck for another.** If the new permission belongs to one person, the same thing happens on their day off.

**Giving permission with no limits.** Say what the role can do, what it can't, and who gets told.

**Judging an exercise by how smoothly it went.** A better question is: what did it change in the risk register?
