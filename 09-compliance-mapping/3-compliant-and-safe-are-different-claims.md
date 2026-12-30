# 09.3 – Compliant and safe are different claims

[← Back to Module 09](README.md)

## What I learned

**Compliant** means we can show we met the rules. **Safe** means harm is unlikely. They sound alike, but either one can be true without the other.

An everyday picture is **food**:

| | What it looks like | Compliant? | Safe? |
|---|---|---|---|
| **A restaurant with an "A" in the window** | It passed its inspection, and a customer still gets sick from tonight's chicken | ✅ Yes | ❌ No |
| **A spotless home kitchen selling meals with no permit** | The food is clean and nobody gets sick, but there's nothing to show an inspector | ❌ No | ✅ Yes |

### Why the gap runs both ways

- **Compliant but not safe:** rules are written for everybody, so they set a **minimum**. They can't list every way that *my* system, with *my* customers, could go wrong.
- **Safe but not compliant:** many rules ask for **proof**, not only good work. If it was never written down, I can't show it happened.

### Why I need both

Each one asks a different question:

| | The question | What answers it |
|---|---|---|
| **Compliance** | Can we prove we met the rule? | Records, dates, sign-offs |
| **Safety** | What could still go wrong here? | Risk assessment, testing, watching results |

They also help each other. A rule with a deadline can often get money approved when "this would be safer" gets put off until next year. So treating compliance as boring paperwork can cost me the budget for the safety work I care about.

**In short:**

> Meeting the rules is the start of the risk work, not the end. Ask "what could still go wrong?" even when we're compliant, and "could we prove it?" even when we're safe.

## My example

At [Harbor Lane Pet Clinic](../00-company), the **X-ray reading assistant** shows both sides of the gap. *(Made up, like everything about the clinic.)*

| | Compliant but not safe | Safe but not compliant |
|---|---|---|
| **What happens** | Say every form for the assistant is filled in and signed. Then a rabbit comes in with a broken leg, and the assistant was **never tested on rabbits** | The vets **double-check** the assistant's answer on every X-ray, but **nobody writes it down** |
| **Why it's a problem** | The paperwork is complete, and the assistant can still miss the fracture | The care is good, but if an owner complains, the clinic can't show that a vet checked |
| **What fixes it** | Use it only on cats and dogs, and have a vet read everything else | A short note in the pet's record, every time |

More forms wouldn't help the rabbit. More careful vets wouldn't help with the complaint. **Each gap needs its own fix.**

## How I applied it

1. I asked **both questions** about controls the clinic already has or plans:

   | Control | Does it make things safer? | Could we prove it today? |
   |---|---|---|
   | Vet double-checks every X-ray result | ✅ Yes | ❌ No, nothing is written down |
   | Assistant used only on cats and dogs | ✅ Yes, once it's switched on | ❌ Not yet. Keep a dated copy of the setting |
   | Yearly card-payment (PCI) check | ⚠️ Partly. It only covers card payments ([01.3](../01-risk-fundamentals/3-audit-vs-risk.md)) | ✅ Yes, there's a passed result |

2. I wrote the **record** that turns the double-check into proof. It's one line in the pet's PawTrack record, made before the pet goes home:

   > Date and time · what the assistant said · what the vet saw · agree or disagree · vet's initials

   The "disagree" lines help with safety too, because they show where the assistant gets things wrong.

3. I practiced **asking the practice owner for the same thing in two ways**:
   - *Safety only:* "It would be safer if vets wrote down their X-ray checks."
   - *Both:* "If an owner complains to the state veterinary board, we may be asked to show that a vet checked the X-ray. Today we can't. One line per X-ray fixes that, and it shows us where the assistant makes mistakes."

   The second is more likely to get a yes. Before using it for real, I'd check what our state's board actually requires, because the rules differ from state to state.

4. I checked the [risk register](../risk-register) for overlap:
   - **"Compliant but not safe" is already covered.** R-06 is the assistant meeting an animal it wasn't tested on, and R-05 is a passed check being mistaken for a secure clinic.
   - **"Safe but can't prove it" wasn't covered.** R-20 is close, but it's the opposite: controls that are on paper with no sign anyone does them. Here the work is done and the paper is missing. I added it as **R-24**.
   - **Likelihood 3 × Impact 3 = 9 (Medium).** Likelihood 3 (possible: a complaint like this about once every 2–10 years). Impact 3 because I estimate $5,000–$20,000 for legal help, staff time and lost trust. It isn't a 5, because the missing note doesn't hurt an animal. A missed fracture does, and R-06 already counts that.

## Practice

**The question:** the clinic owner says, "We passed our audit, so we're safe." What would I say back?

**My answer:**

> Passing the audit doesn't mean it's safe, because an audit is only assessed on its scope. It's tested on a specific set of data, so something might not have been covered. Also, things can change over time. And just because the control is there doesn't mean it has been proven to handle a real problem.

**What makes the answer work:** it names all three gaps from [01.3](../01-risk-fundamentals/3-audit-vs-risk.md): **scope** (what was looked at), **time** (what has changed since) and **depth** (whether the control really works).

**What feedback added to my answer:**

- **Give the owner one example they'll recognize.** "Our card-payment check never looked at the X-ray assistant, so it can't tell us what happens when a rabbit comes in."
- **Finish with a next step.** "Let's keep the pass, and also list what it didn't cover."
- **Remember the other direction.** This answer covers compliant but not safe. The clinic also has the opposite gap: vets double-check X-rays, but there's no record to prove it.

## Common mistake

**"We meet the regulations, so the risk work is finished."** The rules cover what their authors thought of. The rabbit wasn't on the list.

**"We do it properly, so the paperwork doesn't matter."** To someone checking from outside, a check with no record looks the same as a check that never happened.

**Fixing one gap with the other one's tool.** Another form doesn't make the assistant better at rabbits, and being more careful doesn't create a record.

**Treating compliance as the enemy of real security.** It's often the best argument for getting the safety work paid for.
