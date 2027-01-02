# 09.4 – One gap, two audiences

[← Back to Module 09](README.md)

## What I learned

An everyday picture is a **car accident**. It's one crash, but two people need to hear about it, and they ask different questions:

| | What they ask | What they can do with the answer |
|---|---|---|
| **The insurance company** | What happened, and what do we owe? | Settle the claim |
| **The mechanic** | Which part do I replace? | Fix the car |

If I only tell the mechanic "there's a claim open", nothing gets fixed. If I only tell the insurer "the left headlight bracket is bent", they still don't know what they owe.

A compliance gap works the same way:

- **The regulator's side** (also legal and the boss): which **duty** is at risk, and what can't we prove?
- **The engineer's side:** what exactly has to be **built**?

### A four-sentence template

| # | Sentence | Who needs it most |
|---|---|---|
| 1 | **Problem:** "We can't show ___ because we don't keep ___." | Both |
| 2 | **Duty at risk:** "So if ___ asks, we can't ___." | Regulator |
| 3 | **What to build:** "Save ___ for every decision, searchable by ___." | Engineer |
| 4 | **Privacy:** "Because this is personal data, limit ___ and delete it after ___." | Both |

### Why sentence 4 matters

Fixing the first gap can open a second one. To prove what happened, we save more information. But saved information about people has to be protected too. So **who can open it** and **when it's deleted** belong in the same request, not in a separate one later.

**In short:**

> Write one finding that two people can use. Name the duty, so it matters. Name the exact thing to build, so it gets fixed. Then protect the new record you just asked for.

## My example

At [Harbor Lane Pet Clinic](../00-company), the **X-ray reading assistant** gives an answer, and nobody keeps the details behind it. Here's the same gap written three ways:

| Version | What it says | What happens next |
|---|---|---|
| **Only for the regulator** | "We may not meet our record-keeping duties for the X-ray assistant." | It gets passed to a lawyer. The vendor has nothing to build |
| **Only for the engineer** | "Improve the logging on the X-ray assistant." | The vendor asks "log what?", and the owner doesn't see why it's worth paying for |
| **For both** | The finding below | The owner knows why it matters, and the vendor knows what to build |

> **Problem:** We can't show how the assistant reached any one X-ray result, because we don't save the details.
>
> **Duty at risk:** If a pet owner complains, or the state veterinary board asks about a case, we can't explain or defend that result.
>
> **What to build:** For every X-ray, the vendor must save the image used, the model version, the score, the cutoff and any change the vet made, searchable by case number.
>
> **Privacy:** The record links back to a pet owner, so only approved staff can open it, and it's deleted after a set period.

*(The **score** is how sure the assistant is that it sees a fracture. The **cutoff** is how high that score has to be before it raises a flag.)*

## How I applied it

1. I turned "what to build" into a **decision record** the vendor could work from, and wrote down why each item is there:

   | Saved for every X-ray | The question it answers |
   |---|---|
   | The image used | What did the assistant look at? |
   | Model version | Which version gave this answer? |
   | Score and cutoff | Why did it flag this one, or not? |
   | The vet's reading, and any override | Did a person check it, and did they disagree? |
   | Case number, date and time | Can we find the right record? |

2. I set the **privacy rules** in the same request:
   - Search by **case number**, so the owner's name doesn't need to be in the record.
   - Only the vets and the practice owner can open it.
   - The practice owner sets the deletion date after getting legal advice, because the rules on keeping vet records differ from state to state.

3. I wrote a **test for "done"**: pick 5 old case numbers at random and pull up the full record for each. If one is missing or has a blank, it isn't finished.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**, because two lines already cover the harm:
   - **R-16:** no record of which version read an X-ray, so the clinic can't answer a complaint.
   - **R-24:** the vet's double-check isn't written down, so the clinic can't prove it happened.

   I made the fix on **R-16** more specific instead: a full decision record for every X-ray, with limits on who can open it and how long it's kept. The one-line vet note from R-24 becomes part of that same record. Both scores stay the same until it's built and tested.

## Practice

**The question:** an AI tool makes decisions, and nobody can reconstruct how it reached any one of them. Write the finding so a regulator and an engineer can both use it.

**My answer** *(my exercise was about a different kind of company, so I've moved my answer to the clinic)*:

> Harbor Lane can't reconstruct why the assistant gave any individual X-ray result. So if a pet owner asks for an explanation or contests a result, or if a regulator asks how a particular case was decided, the clinic could be at risk.
>
> Engineering needs to create a decision record, which consists of the inputs used, the model version, the score and threshold, and any human override.
>
> This record is personal data, so it needs a retention limit set by legal, and can only be accessed by approved individuals.

**What makes the answer work:**

- It **names each item** to save. Nobody has to ask "log what?"
- It includes the **privacy** part, which is easy to forget.
- It says **who sets the time limit** (legal), so that decision has an owner.

**What would make it stronger:**

- **Say what the risk is.** Instead of "could be at risk": "we couldn't explain or defend the result."
- **Say how the record is found.** Add "searchable by case number". A record nobody can find doesn't help on the day someone asks.

## Common mistake

**Naming only the rule.** "We may not comply with record-keeping duties" gives the engineer nothing to build.

**Naming only the fix, and vaguely.** "Improve logging" could mean anything, and it doesn't say why anyone should pay for it.

**Keeping everything forever, just in case.** The record that protects the clinic becomes a new pile of personal data to lose.

**Writing two separate reports.** Legal and engineering then fix different problems. One finding keeps them on the same one.
