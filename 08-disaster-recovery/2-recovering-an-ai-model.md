# 08.2 – Recovering an AI model

[← Back to Module 08](README.md)

## What I learned

My everyday picture is **getting my favorite haircut again after the barbershop burns down**.

The shop reopens somewhere else with the same barber. Good start, but that alone doesn't get me the same haircut. I need four things back:

| Barbershop | AI model piece | What it does | If it's missing |
|---|---|---|---|
| **The barber** | **Weights** | The trained model itself | There's nothing to run |
| **The same prep** (wash, comb, same clipper guard) | **Feature pipeline** and its settings | Gets the data ready before the model sees it | The model runs, but on data prepared the wrong way |
| **The note of which cut I had** | **Version record** | Says which model was live before the failure | We guess which one to restore, and might pick an old or bad one |
| **The photo of the good haircut** | **Evaluation set** | Old cases with known answers | We can't prove the restored model is as good as before |

### Why this one is sneaky

When the **first** piece is missing, everybody notices, because nothing works. When one of the **other three** is missing, **nothing crashes**. The model comes back on, answers quickly and may be quietly wrong, and nobody knows to look.

So "we backed up the model" isn't enough. All four pieces have to be in the recovery plan, and they have to **match each other**.

### Training data is a separate decision

The data the model learned from isn't needed to switch the same model back on. It's needed to **train it again from scratch**. So there are two sides to weigh:

- **Keep it,** and a lost model can be rebuilt.
- **Keep it forever,** and the business is holding personal data it may have no good reason to have.

Somebody has to decide on purpose: **who** makes the call, **how long** it's kept, and **when** it's deleted. That gets written in the plan, not left to whoever set up the storage.

**In short:**

> Getting the model file back isn't the same as getting the model back. I need the weights, the pipeline, the version record and the evaluation set, all matching. If one is missing, the model can come back on and be quietly wrong.

## My example

At [Harbor Lane Pet Clinic](../00-company), the vendor of the **X-ray reading assistant** has a failure and restores the model file. It's the right model and it's answering again.

But the pipeline came back with **old settings**, so X-rays now go in at a **different size** than the model was trained on. No error appears. The assistant keeps saying "no fracture found" in its usual neat format, and it starts **missing fractures**.

What would catch it? Running **50 old X-rays with answers a vet has confirmed**. If the score drops, something didn't come back right. [08.4](4-the-service-is-back-is-it-recovered.md) walks through that test.

**Who holds each piece?** The clinic bought this tool, so it can't back up most of it. It can only ask the vendor, and look after its own part:

| Piece | Who holds it | What the clinic needs |
|---|---|---|
| Weights | Vendor | Written confirmation that they're backed up |
| Feature pipeline and settings | Vendor | Confirmation that they're backed up **together with** the model version they belong to |
| Version record | Vendor, plus the clinic's own log | A log of which version is running and since when |
| Evaluation set | Vendor **and** the clinic | The clinic's own 50 X-rays and the normal score, stored away from the vendor |
| Training data | Vendor | Who decides how long it's kept, and whether any of the clinic's X-rays are in it |

## How I applied it

1. I wrote **four questions for the X-ray vendor**:
   - Does your recovery plan cover the model, the pipeline settings, the version record and the test set, or only the model file?
   - How do you know the pipeline you restore matches the model version you restore?
   - When did you last practice restoring all of it, and what score did it get afterwards?
   - Do you keep our X-rays for training? Who decides, and when are they deleted?
2. I listed what the **clinic can do itself** without waiting for the vendor: keep a version log, and keep its own set of 50 X-rays with confirmed answers. The practice owner names who looks after them.
3. I checked the [risk register](../risk-register) and **didn't add a new risk**. A wrong reading (R-06), nobody checking performance (R-11), no version record (R-16) and the assistant going down (R-22) are already there, and questions about the vendor's training data are in R-15. I added one control to **R-22**: the vendor confirms in writing that its recovery plan covers all four pieces.

## Common mistake

**Backing up only the model file.** It's the obvious piece, so it's the one everybody remembers. The other three are what make it trustworthy.

**Waiting for an error message.** A mismatched pipeline doesn't give one. The answers look normal and they're wrong.

**Keeping the evaluation set in the same place as the model.** If one failure takes both, the clinic loses the model and the only way to check its replacement.

**Keeping training data "just in case".** With no owner and no end date, it turns into a privacy problem nobody chose.
