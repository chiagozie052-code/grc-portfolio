# 10.1 – Four things you can do with a risk

[← Back to Module 10](README.md)

## What I learned

An everyday picture is **owning a bike in a neighborhood where bikes get stolen**. Once I know about the risk, I have four choices:

| Choice | With the bike | What it does to the risk |
|---|---|---|
| **Mitigate** (reduce it) | Buy a strong lock | Theft is less likely, but it can still happen |
| **Accept** (live with it, on purpose) | Write down: "I'll keep using the cheap lock until spring, then decide again" | Nothing changes, but somebody chose it, and there's a date to look again |
| **Avoid** (stop doing the risky thing) | Don't own a bike | No bike, so no bike theft. I also give up having a bike |
| **Transfer** (share the cost) | Buy theft insurance | I get some money back, but the bike is still gone and I'm still late for work |

"Ignore it" isn't on the list. Living with a risk only counts as accepting it when there's a name and a date on it (see [05.3](../05-risk-scoring/3-risk-acceptance.md)).

### Two that are easy to get wrong

- **Avoid gets skipped.** People jump straight to "how do we protect this?" and forget to ask "do we need this at all?" It's the only choice that takes the risk away completely, and sometimes it's the cheapest one.
- **Transfer sounds bigger than it is.** Insurance or a contract can move some of the **cost** to someone else. It can't undo the harm, get the work running again, or answer to a regulator for me. Buying a tool from a vendor is the same: they built it, but I chose to use it, so I still answer for what it does.

**In short:**

> Reduce it, live with it on purpose, stop doing it, or share the cost. Insurance pays for some of the damage. It doesn't stop the damage.

## My example

At [Harbor Lane Pet Clinic](../00-company), the **X-ray reading assistant** could miss a fracture, and an injured pet could be sent home (risk **R-06**). Here are all four choices for that one risk:

| Choice | What the clinic would do | What's still left |
|---|---|---|
| **Mitigate** | A vet checks every result before the pet goes home | A tired vet could miss the same fracture |
| **Accept** | The practice owner signs off on the risk that's left, with an expiry date | The same risk, now with a name and a date on it |
| **Avoid** | Stop using the assistant | No risk from the AI. Vets can still miss things on their own, and reading X-rays takes longer |
| **Transfer** | The vendor contract covers some of the cost of a mistake | The pet is still hurt, and the owner still calls **the clinic**, not the vendor |

The last row matters most. Even with a great contract, the pet owner never picked that vendor. They picked Harbor Lane.

## How I applied it

1. I **compared the four choices** for R-06 and picked a mix, because they work together:

   | Order | Choice | Decision |
   |---|---|---|
   | 1 | **Avoid** | Keep the tool for cats and dogs, but don't use it on other animals, because it was never tested on them. That removes one part of the risk completely |
   | 2 | **Mitigate** | A vet checks every result, plus a monthly accuracy spot-check |
   | 3 | **Transfer** | Ask the vendor to share the cost of mistakes at the next contract renewal. It's a bonus, not the plan |
   | 4 | **Accept** | The practice owner signs for whatever is left |

2. I drafted the **sign-off** for the part that's left, using my 3-sentence template from [05.3](../05-risk-scoring/3-risk-acceptance.md):

   > **1.** The practice owner accepts the risk that the assistant and the vet both miss a fracture on a cat or dog, which could hurt the animal and cost about $10,000–$30,000, because a second vet reading every X-ray isn't funded this year.
   >
   > **2.** This acceptance expires on **June 30, 2027**. It's reviewed every month with the accuracy spot-check, or right away if a fracture is missed or the vendor changes the model.
   >
   > **3.** Until then, a vet checks every result before the pet goes home, and any limping pet with a clear X-ray gets a follow-up call the next day.

   This is a draft. It doesn't count until the vet checks are being recorded (R-24), the limit to cats and dogs is switched on, and the practice owner signs it.

3. I **sorted other risks from the register** by the main choice behind each one:

   | Risk | Choice | Why |
   |---|---|---|
   | **R-02** Stolen Microsoft 365 password | Mitigate | Multi-factor login makes it much harder |
   | **R-18** Booking website goes down | Accept | The backup host costs more than the risk does, and there's an expiry date |
   | **R-03** Lost laptop with saved pet records | Mitigate today, but **could avoid** | If nobody saves PawTrack exports on laptops, there are no saved exports to lose |

   R-03 is why it's worth asking about "avoid" every time. The plan was to encrypt the laptops, and that's still worth doing. But nobody had asked why the exports were on there in the first place.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**. R-06 already covers the missed fracture, and R-15 and R-16 already cover depending on the vendor for proof of how the tool was built and what it decided. The scores stay the same too, because choosing a treatment doesn't lower a score. Doing it does.

## Practice

**The question:** the clinic owner says, "We have cyber insurance, so we don't need to spend money on backups." What would I say back?

**My answer:**

> Cyber insurance only offsets the financial cost. In other words, it writes you a check. It doesn't handle the fixes and controls.

**What makes the answer work:** it separates the two jobs. Insurance is **transfer** (it helps with the bill), and backups are **mitigate** (they make the bad day shorter). One can't do the other's job.

**What would make it stronger:**

- **Say what happens to the clinic.** "If ransomware locks our shared files (R-04), a check doesn't bring them back. Without a backup, invoicing and ordering could stop for up to a week."
- **Finish with a next step.** "Let's keep the insurance, and also pay for a separate backup that we test."

## Common mistake

**"We're insured, so we're covered."** The money comes later, and maybe not all of it. The pet is still hurt and the clinic still has to explain what happened.

**"The vendor built it, so it's their problem."** The clinic chose the tool and used it on the pet.

**Calling it "accepted" when nobody decided.** No name and no date means it was ignored.

**Never asking "do we need this at all?"** The safest data is the data the clinic never kept.
