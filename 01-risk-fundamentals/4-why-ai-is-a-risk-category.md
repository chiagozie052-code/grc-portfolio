# 01.4 – Why AI became its own kind of risk

[← Back to Module 01](README.md)

## What I learned

**Normal software follows a rulebook.** Someone wrote every rule. If it makes a mistake, you can read the code, find the bad line, and fix it.

**An AI model learned from examples.** Think of a student who studied thousands of flashcards instead of reading a rulebook. There is no line of code that says *why* it gave an answer, so:

- you **find** its mistakes by testing it against answers you already know are right, and
- you **fix** them by retraining it on better examples, putting controls around it (for example, a human checks its output), or taking it out of the decision altogether.

Three things make AI risk genuinely different. My memory trick: **Partial, Quiet, External.**

| | What it means | Why it matters |
|---|---|---|
| **Partial** | You can only test it on the cases you thought of. It has never seen the rest | It may fail on the first unusual case that walks in |
| **Quiet** | When it's wrong, it doesn't crash or show an error. It gives a confident, neat-looking answer | Nobody notices until harm is done |
| **External** | The harm often lands on people outside the company (customers, applicants, patients) | That makes it a regulatory and reputation problem, not just an IT one |

There's one more twist: **drift**. A model can get worse **without anyone changing it**, because the cases it sees in real life slowly stop looking like the examples it learned from.

**Where AI risk belongs:** in the **same risk register**, with the **same scoring**, as every other risk. It should not get its own separate register owned by the team that built or bought the model, because that team has the most reason to play the risk down. With one register, whoever controls the budget can compare "the AI tool might miss fractures" against "the front-desk PCs aren't patched" and decide where the money goes.

## My example

Harbor Lane's **X-ray reading assistant** flags possible fractures and problems for the vet.

- **Partial:** the vendor trained and tested it on cats and dogs. One day a rabbit with a broken leg comes in. The tool has never seen a rabbit skeleton, and nobody knows how it will behave.
- **Quiet:** it marks the rabbit's X-ray "no fracture found", in the same clean format as always. Nothing looks wrong.
- **External:** the harm lands on the rabbit and its owner, not on the clinic's staff. The owner could complain to the state veterinary board, or post online.
- **Drift:** the clinic later buys a newer X-ray machine for one site, producing sharper images. The AI tool itself hasn't been updated, but its accuracy at that site quietly shifts.

## How I applied it

1. I added the X-ray AI risk to the main [risk register](../risk-register) as **R-06**, scored the same way as everything else, so it sits right next to the unpatched PCs and the leaver accounts.
2. I listed controls that don't depend on retraining (Harbor Lane can't retrain a vendor's model anyway):

| Control | Covers |
|---|---|
| Vets always make the final call. The AI result is a second opinion, never the answer | Quiet, External |
| Use only on the species it was tested on (cats and dogs). Turned off for anything else | Partial |
| Every month, a vet re-checks a sample of AI results against their own reading | Quiet, Drift |
| Re-check accuracy whenever X-ray equipment changes | Drift |
| Ask the vendor what it was trained and tested on, in writing | Partial |

## Common mistake

My first answer was "**if the model is wrong, just retrain it.**" That's only one fix, and often not one the business controls. It skipped the two steps that come first:

- **testing**, which is how you even find out it's wrong (remember, it fails quietly), and
- **controls around the model**, like human review or limiting where it's used, which reduce harm while it's still imperfect.

The other trap is giving AI **its own register**. AI risk should compete for attention and budget on the same list as every other risk.
