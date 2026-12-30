# 08.4 – The service is back. Is it recovered?

[← Back to Module 08](README.md)

## What I learned

My everyday picture is a **bathroom scale after a battery change**.

I put in a new battery, the screen lights up and it shows a number. So it's **on**. But is the number **right**? The only way to know is to weigh something I already know the weight of, like a 10-pound dumbbell. If it says 14, the scale is on, but it isn't fixed.

An AI model is the same after an outage. There are two different questions:

| Question | Scale version | What answers it |
|---|---|---|
| **Is it on?** | The screen lights up | A **health check** (the green light) |
| **Is it right?** | It says 10 for a 10-pound weight | A **test against answers we already know** |

With ordinary software, a green light is a fairly good sign. With an AI model it says very little, because a broken model often doesn't crash. It answers quickly, in the usual format, and it's **wrong**.

### Three checks before saying "recovered"

1. **Version:** which model is actually running? Is it the one we had before the failure, or another one we chose on purpose?
2. **Pipeline:** is the data being prepared the same way as when the model was tested?
3. **Performance:** run it on old cases with known answers, and compare the score with the one from before.

**What's a pipeline?** In my own words:

> A pipeline is software that gets the data ready before the AI sees it.

It's like washing, peeling and cutting fruit before it goes in the blender. The blender can be perfect, but if the fruit goes in with the peel on, the smoothie comes out wrong.

### And one thing people forget

**What happened while it was down?** Work was done without the model, or not done at all. Somebody has to go back and check it. Until then the *system* is back, but the *business* isn't.

**In short:**

> "On" is not the same as "recovered". Check the version, check the pipeline, and test it on cases with known answers. Then go back over the work done during the outage.

## My example

At [Harbor Lane Pet Clinic](../00-company), the **X-ray reading assistant** goes down on a Saturday morning. By the afternoon the vendor says it's back, and the status light is green. Should the vets start relying on it again?

**Not yet.** *(The scores below are made up to show how the test works. The clinic hasn't measured a real one yet.)*

| Check | What the clinic does | What it finds |
|---|---|---|
| **Health check** | Looks at the status light | ✅ Green |
| **Version** | Asks the vendor, in writing, which version is running | ✅ Same as before the outage |
| **Pipeline** | Asks the vendor whether X-rays are resized and adjusted the same way as before | ❌ They're going in at the wrong size |
| **Performance** | Runs 50 old X-rays with answers a vet has confirmed | ❌ **38 of 50** right. It was **46 of 50** before |

The light is green and the version is right, but the assistant now gets **12 of 50 wrong instead of 4**. It's **on, but not recovered**. A vet who trusted that green light could send home a pet with a broken leg.

## How I applied it

1. I wrote a **return-to-use check** for the X-ray assistant, to go in the recovery plan:

   | Step | Who | Pass |
   |---|---|---|
   | Confirm the version | Vendor, in writing | Matches the clinic's version log |
   | Confirm the pipeline | Vendor, in writing | Same version and image size as when it was last tested |
   | Run the 50 known X-rays | A vet | No worse than the score saved before the outage. A vet looks at any X-ray it used to get right and now gets wrong |
   | Go back over the outage | A vet | X-rays read in a rush that day get a second look, and any that were never read get read first |
   | Say "recovered" | Practice owner | All four steps are done and dated |

2. I kept the **fallback running until the check passes**. Under the fail-closed plan from [07.3](../07-business-continuity/3-continuity-for-an-ai-model.md), a vet reads every X-ray before the pet goes home. A green light doesn't end that.
3. I listed what has to exist **before** the next outage, because none of it can be made up on the day:
   - 50 old X-rays with confirmed answers, kept by the clinic
   - the assistant's normal score on them, written down
   - a log of which version is running
4. I checked the [risk register](../risk-register) and **didn't add a new risk**. R-06 (a vet trusts a wrong reading), R-11 (nobody checks how the AI tools perform) and R-16 (no version record) already cover the gaps. I added the return-to-use check to the controls for **R-22**, the risk about the assistant going down. Its score stays the same.

## Practice

**The question:** an AI model that scores payments for fraud has been restored after a failure. It's answering, and its health check is green. What would I check before calling it recovered, and why isn't the green light enough?

**My answer:**

> The green health check only shows that the fraud model is on, not that it has been recovered. Before declaring recovery, I would confirm which version is actually being used, and that the pipeline is preparing the data the same way.
>
> I would then run a test set of 50 past fraud cases and compare the result to the previous score of 48 out of 50. If it only catches around 40 out of 50, it is on but not recovered. Finally, I would have a fraud reviewer look at the payments that were processed while the AI model was down.

*(The 48 and 40 are example numbers I made up.)*

**What I tightened up:** I first wrote that the pipeline is "being prepared" the same way. The pipeline is the part that **does** the preparing. It's the **data** that gets prepared.

**What makes the answer work:**

- It gives **numbers**, so anyone can see what "not recovered" looks like.
- It covers the payments handled **during** the outage, not only the model.

## Common mistake

**Calling it recovered because the light is green.** That proves it's on. It doesn't prove it's right.

**Checking the model and forgetting the pipeline.** The right model fed badly prepared data still gives wrong answers, and nothing shows an error.

**Having no "before" score.** 38 out of 50 means nothing if nobody wrote down that it used to be 46.

**Forgetting the work done during the outage.** The model can be perfect again while a missed fracture from Saturday morning is still sitting in the pile.
