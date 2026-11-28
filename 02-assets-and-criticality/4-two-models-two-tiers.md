# 02.4 – Two AI systems, two different tiers

[← Back to Module 02](README.md)

## What I learned

**Rank an AI system by what its mistakes do, not by how impressive the technology is.** A simple model can belong in the top tier, and a very advanced one can belong at the bottom.

Compare a clerk in the clinic's pet-food shop who suggests a brand of treats, with an automatic machine that measures out a pet's medicine dose with nobody checking. Both are "recommending" something. But if the clerk is wrong, the owner shrugs and buys what they wanted. If the machine is wrong, a pet gets the wrong dose before anyone notices. The difference isn't how clever each one is. It's **what happens next**.

Three factors decide the tier:

| Factor | Question to ask | Lowers the tier when… |
|---|---|---|
| **Autonomy** | Does a person check the output before anything happens, or does the system act on its own? | A person really reviews it, **with the time and information to disagree**. A person who just clicks "approve" all day doesn't count |
| **Blast radius** | Who is affected by a mistake, how many, and can they challenge it? | Few people are affected, and they can easily push back |
| **Severity and reversibility** | How bad is one wrong answer, and can it be undone? | The harm is small and quick to undo |

Regulations mostly follow these same three factors: the rules get stricter for automated decisions about people (or their animals) that act on their own, reach many people, and are hard to undo.

**The question to ask about any AI system:** *What does it decide on its own, for whom, and how hard is that to undo?*

## My example

| | "Ask Harbor" chatbot: pet food and appointment times | "Ask Harbor" chatbot: "should I bring my dog in?" | X-ray reading assistant |
|---|---|---|---|
| **Autonomy** | Acts alone, but it's only a suggestion | Acts alone. The owner may follow it without asking a person | A vet reviews it, **if** they actually check the image and don't just trust the flag |
| **Blast radius** | One owner at a time, who can ignore it | One owner and their pet, who may not know to question it | One patient at a time, but every X-ray goes through it |
| **Severity / reversibility** | A wrong food suggestion is ignored in seconds | "No need to come in" for a sick pet could mean a late visit, and harm that can't be undone | A missed fracture means pain, a worse injury, and an upset owner |
| **Tier** | **Low** | **Medium** | **High** |

Two things stood out:

- **The same chatbot lands in two tiers**, depending on what it's being asked. That's a reason to stop it from answering medical questions at all and send those to a person.
- **The X-ray tool's tier depends on the vet.** If vets confirm every reading, it's high but controlled. If busy vets start trusting the flag without looking, the human check is gone and the real risk jumps. This is the same risk as **R-06** in the [risk register](../risk-register).

## How I applied it

I added the AI systems to the asset tiers from [part 1](1-what-makes-an-asset-critical.md):

| Tier | AI system | Main control that keeps it there |
|---|---|---|
| **Tier 1 – Critical** | X-ray reading assistant | Vet makes the final call on every image. Monthly spot-check that vets actually disagree with the tool sometimes (if they never do, they may be rubber-stamping) |
| **Tier 2 – Important** | Chatbot, for anything about a pet's health | Chatbot told not to give health advice and to hand over to the front desk. Covered by **R-09** |
| **Tier 3 – Can wait** | Chatbot, for opening hours, prices and food | None extra needed |

## Common mistake

**Ranking an AI system by how advanced or exciting it is.** "It's the newest model, so it's top tier" or "it's just a simple tool, so it's low risk" both miss the point. A basic model that makes decisions on its own about people's pets can be far riskier than a cutting-edge one that only makes suggestions someone can ignore. Rank it by its mistakes, not its technology.
