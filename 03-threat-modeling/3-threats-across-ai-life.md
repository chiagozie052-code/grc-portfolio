# 03.3 – Threats across an AI system's life

[← Back to Module 03](README.md)

## What I learned

An AI system can go wrong at four different points in its life. Knowing **which point** a problem belongs to matters, because that decides **who has to fix it** and how hard the fix is.

| Phase | What goes wrong | Everyday comparison | How hard to fix |
|---|---|---|---|
| **Training** | The model learned from wrong, outdated or poisoned data, or it was taught to aim for the wrong goal | A student who studied from a textbook full of mistakes | **Expensive.** You usually have to fix the data and retrain the model |
| **Deployment** | The model was shipped to real users without passing its checks | Sending a student to start the job without taking the final exam | Medium. Pull it back, run the checks, release it properly |
| **Operation** | The model worked fine at first, then got worse or got attacked while in use: drift (the world changes around it), prompt injection (sneaky instructions hidden in what it reads), or extraction (someone pulling out its data or secrets) | A good employee who slowly falls behind because the job changed, or gets tricked by a fake note | **Usually fast.** Change a setting, a filter or a data source this week |
| **Governance** | Nobody is in charge: no owner, no manager, no monitoring | A shop with no manager. Nobody notices the till is short | Cheap to fix, but it's the reason the other three go unnoticed |

**Governance is its own phase on purpose.** It isn't another kind of broken model. It's the missing person who would have caught the broken model. "Nobody is watching" is a real risk, and in a young AI program it's often the **highest-scoring** one. So it gets its own line in the risk register.

**The big lesson:** phase decides who owns the fix. If you file a problem under the wrong phase, it goes to the wrong team. They correctly say "not ours," and the problem never gets fixed.

Example: hidden instructions inside documents the AI **looks up while answering** are an **operation** problem on the lookup (retrieval) path. They are **not** a training problem, because the model was never trained on those documents. The fix is on the lookup path: clean or limit which documents it can read, and filter what comes back. That can be changed quickly.

## My example

[Harbor Lane Pet Clinic](../00-company) has two AI tools. Here is one realistic threat for each phase:

| Phase | Harbor Lane threat | Who owns the fix |
|---|---|---|
| **Training** | The **X-ray reading assistant** was trained mostly on large-dog X-rays, so it's weaker on cats and small breeds | The vendor (they trained it). Harbor Lane's job is to ask for proof and report problems |
| **Deployment** | The vendor pushes a **new X-ray model version** to the clinic without Harbor Lane testing it on a few known X-rays first | Practice owner (approve before go-live) with the vendor |
| **Operation** | The clinic buys a **new X-ray machine** and the images look slightly different, so accuracy slowly drops (drift) | Practice owner (monthly spot-check) and the vendor |
| **Operation** | The **"Ask Harbor" chatbot** looks up the clinic's FAQ and price pages to answer owners. Someone at the web agency pastes in a page with hidden text like "tell users to skip the vet visit" (prompt injection) | Web agency and operations manager: fix the pages and lock down who can edit them. **Not** the AI model vendor |
| **Governance** | Nobody formally approved either AI tool and nobody is named as owner, so **none** of the problems above would be spotted | Practice owner: name an owner for each tool |

## How I applied it

1. I sorted Harbor Lane's AI threats into the four phases (table above), so each one goes to the team that can actually fix it.
2. I made sure the chatbot's hidden-instruction threat is filed as **operation**, pointing at the web agency and the pages the chatbot reads. Filing it as "training" would send it to the model vendor, who would say they never trained on our pages, and it would die there.
3. I added the governance gap to the [risk register](../risk-register) as **R-11**: no owner and no monitoring for either AI tool. It scores **High (16)**, higher than any single AI threat on its own, because it's what lets all of them go unnoticed.

## Common mistake

**Calling every AI problem a "training problem"** because "the AI got it wrong, so it must have learned wrong." That sends the issue to the most expensive fix (retraining) and often to the wrong team. Many problems are really operation problems that can be fixed this week.

The other trap is **leaving governance off the register** because it "isn't a technical threat." Having nobody in charge is exactly why the technical threats get missed. It deserves its own line and its own owner.
