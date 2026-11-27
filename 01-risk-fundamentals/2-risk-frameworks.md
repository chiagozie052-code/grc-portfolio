# 01.2 – What the big risk frameworks are for

[← Back to Module 01](README.md)

## What I learned

People often argue about which risk framework a company should "pick", as if **NIST RMF**, **ISO 31000** and **COSO ERM** were rivals. They aren't. Each one answers a different question for a different audience:

| Framework | Main focus | What it gives you | Who it's for |
|---|---|---|---|
| **NIST RMF** (Risk Management Framework) | **One system** | A step-by-step path that ends with a named, accountable person formally approving the system to go live (an "authorization to operate"), then ongoing monitoring. It uses the NIST SP 800-53 control catalog | System owners, security teams, the person who signs off |
| **ISO 31000** | **The whole organization** | General principles and a process for managing *any* type of risk: security, money, suppliers, safety, reputation | Managers running risk across the business |
| **COSO ERM** | **The board** | A way to link risk to the company's strategy and goals, so leaders can decide how much risk they're willing to take | Executives, owners, the board |

**Memory trick:** NIST = **S**ystem, ISO = **O**rganization, COSO = **B**oard.

Underneath, all three use the same basic loop: **identify → analyze → respond → monitor → improve**. They just use different words and look at risk from a different height.

So one company can use all three at once without any conflict. The question to ask isn't "which framework?" It's "**what decision are we making, and who has to sign off on it?**" Once you know that, the right framework is usually obvious.

## My example

At [Harbor Lane Pet Clinic](../00-company), each framework has a natural home:

| Decision at Harbor Lane | Who signs off | Framework that fits |
|---|---|---|
| Should the **X-ray reading assistant** (the AI tool) be allowed in daily use? | The practice owner, as the person accountable for patient care | **NIST RMF**: assess this one system, pick its controls, get a formal sign-off, then keep monitoring how accurate it is |
| What are the clinic's biggest risks overall: data leaks, a key vet leaving, a drug supplier failing, a flood at one site? | The operations manager | **ISO 31000**: one process that covers every type of risk, not just IT |
| Should Harbor Lane open a fourth clinic, and how much risk is acceptable to do it? | The owner and their investors | **COSO ERM**: ties risk to the growth plan and sets limits leaders agree to |

## How I applied it

I set out how Harbor Lane would use all three frameworks together, feeding **one** risk register:

1. **ISO 31000** sets the clinic-wide process: how risks are found, scored and reviewed every quarter. It owns the [risk register](../risk-register).
2. **NIST RMF** is used only for high-stakes systems, starting with the X-ray AI assistant. Any risks it finds (for example, "the tool misses a fracture and the vet trusts it") go into **the same register**, not a separate one.
3. **COSO ERM** shapes the yearly summary for the owner and investors: the top risks, how they affect the growth plan, and which ones leadership has agreed to accept.

| Framework | Harbor Lane output | Goes into |
|---|---|---|
| ISO 31000 | Quarterly risk review | Main risk register |
| NIST RMF | Sign-off record for the X-ray AI tool, plus monitoring checks | Main risk register |
| COSO ERM | One-page yearly risk summary for the owner | Built *from* the main risk register |

## Common mistake

**Treating the frameworks as either/or.** Teams can waste months debating which one to "adopt", when each was built for a different job and they fit together fine.

The real duplication to avoid is **running two separate risk registers**, for example one for the IT system sign-offs and another for business risk. Then the same risk gets written twice, scored two different ways, and owned by nobody. Use as many frameworks as you need, but keep **one** register.
