# 12.4 – The call you make at speed

[← Back to Module 12](README.md)

## What I learned

Sometimes a decision can't wait for all the facts. The skill is picking a step that's safe to take **now** and easy to change **later**.

An everyday picture is **driving into sudden heavy rain**.

| In the car | At work | The problem |
|---|---|---|
| Keep the same speed | Do nothing and hope | If something is wrong, it keeps going wrong |
| Slam on the brakes | Turn everything off | It feels safe, but it can cause a different crash |
| **Slow down, and look again at the next exit** | **A partial step, with a time to check again** | It costs a little, and I can undo it |

Doing nothing is a choice too. It just doesn't feel like one.

### My 4-part template

| Part | What it says | In the rain |
|---|---|---|
| **1. The partial step** | What changes now, and for which cases | "I'm slowing to 40" |
| **2. The trade-off** | What it costs, and what it avoids | "I'll be late, but I can stop in time" |
| **3. The next check** | A time, and what would change my mind | "At the next exit: clear, speed up. Worse, pull over" |
| **4. Why it's defensible** | What I knew, what I didn't, and that it can be undone | "I couldn't see far, and slowing down was easy to reverse" |

Part 4 matters because people will look back later, already knowing how it ended. The fair question is whether the call made sense **with what was known at the time**. That only works if somebody wrote it down.

**In short:**

> Take a step I can undo, say what it costs, set a time to look again, and write down what I knew.

## My example

At [Harbor Lane Pet Clinic](../00-company), it's 9:40 on a Saturday morning. The **X-ray reading assistant** is suddenly marking **four times as many X-rays as urgent** as it normally does. Nobody knows why.

*(This event and its numbers are made up to show the method. It didn't happen at the clinic.)*

There are two very different explanations:

- **The assistant is broken**, maybe after a vendor update.
- **The assistant is right**, and a lot of badly hurt pets really have come in.

> **The partial step:** the assistant stays on, but we stop trusting its order. A vet confirms every urgent flag, and staff put the sickest pets first by looking at the pet. X-rays **without** a flag still get read by a vet before the pet goes home, because if the assistant is broken, those could be wrong too.
>
> **The trade-off:** the line moves slower, and we may need the second vet. In return, no pet waits behind a false alarm, and we don't throw away the flags if they turn out to be real.
>
> **The next check:** 10:00. If the flags are mostly wrong, the senior vet on duty switches the assistant off and we ask the vendor to go back to the last version that worked. If they're mostly right, we keep it on and call in the second vet.
>
> **Why it's defensible:** at 9:40 we didn't know which explanation was true. This step is safe under both, and we can undo it in a minute.
>
> **Who's told:** the practice owner and the vendor, now.

## How I applied it

1. I compared the **three choices** against both explanations:

   | Choice | If the assistant is broken | If the flags are real |
   |---|---|---|
   | **Do nothing** | Hurt pets wait behind false alarms | Works, until one vet can't keep up |
   | **Turn it off** | Stops the bad flags | Staff lose the flags on the busiest morning |
   | **Partial step** | A vet catches the bad flags | The real ones still get seen quickly |

   The partial step isn't perfect in either column, but it's the only one that isn't bad in one of them.

2. I checked whether **20 minutes is long enough**. At about 10 minutes an X-ray (from [07.3](../07-business-continuity/3-continuity-for-an-ai-model.md)), one vet gets through about **2** by 10:00. That's a small sample. So if it still isn't clear at 10:00, the answer is to call the second vet and check again at 10:20, not to guess.

3. I checked the plan against **what the clinic can really do today**:

   | The plan needs | Is it ready? |
   |---|---|
   | Someone on shift who can switch it off | Only as a draft, in [11.4](../11-tabletop-exercises/4-folding-an-exercise-finding-back-in.md) |
   | Going back to the last good version | **No.** Only the vendor can do it, and the clinic has no version record (**R-16**) |
   | A check before vets rely on it again | Written in [08.4](../08-disaster-recovery/4-the-service-is-back-is-it-recovered.md), not tried |

   That's why switching it off is the clinic's own next step, and going back a version is a request to the vendor.

4. I wrote the **decision note** someone would fill in on the spot:

   | | |
   |---|---|
   | **Time** | 9:40 |
   | **What we know** | Four times the usual number of urgent flags |
   | **What we don't know** | Whether the assistant is wrong or the cases are real |
   | **What we did, and why** | Kept it on, and a vet confirms every flag. Safe either way, and easy to undo |
   | **Decided by** | Senior vet on duty |
   | **Told** | Practice owner and vendor |
   | **Next check** | 10:00 |

5. I checked the [risk register](../risk-register) and **didn't add a new risk**. R-06 (a vet trusts a wrong reading), R-11 (nobody checks the AI tools), R-16 (no version record) and R-25 (nobody knows who decides in an emergency) already cover it. **No scores changed**, because a made-up event isn't evidence.

## Practice

**The question:** an AI model starts behaving strangely in the middle of a working day, and nobody knows why yet. What do I do in the next few minutes, and how would I justify it?

**My first draft** *(this was my first attempt, not the version that passed. My exercise was about a fraud model, so I've moved the draft to the clinic and tidied the wording)*:

> It's 9:40. I would not completely shut off the X-ray assistant. I would have it handle only part of the X-rays and have the vets read the rest, so the vets don't have to handle all the volume and the assistant isn't judging every X-ray on its own. I would justify this because we don't know yet if the assistant is inaccurate or if something real is happening. Once we know more about the root cause, we'll make adjustments.

**What the draft got right:**

- It avoids both extremes, all on and all off.
- **It sees that a spike can mean two things.** In the fraud version, I said the model could be inaccurate, or an attacker could be pushing through lots of fraud at once and hoping some gets approved. Turning the model off would be the worst move if the attack was real.

**What it was missing:**

- **Which cases?** "Part of the X-rays" doesn't tell staff what to do with the next one.
- **What happens to the rest?** If the assistant is broken, the part it still handles alone stays wrong.
- **What does it cost?** Both sides: the slower line, and the harm it avoids.
- **When do we look again?** "Once we know more" needs a time, like 10:00.
- **Who's told, and where is it written down?**

## Common mistake

**Saying "partially" and stopping there.** Say which cases, and who handles them.

**Fixing only some of the cases.** If the step leaves the rest to a model that might be broken, the problem is still running.

**Assuming a strange number means the model is broken.** It might be right, and something real is happening.

**Setting no time for the next check.** A quick temporary step quietly becomes permanent.

**Telling nobody and writing nothing down.** Later, a sensible call looks like a guess.
