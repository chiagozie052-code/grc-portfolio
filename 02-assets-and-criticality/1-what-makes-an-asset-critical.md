# 02.1 – What makes an asset critical

[← Back to Module 02](README.md)

## What I learned

**Expensive does not mean important.** An asset is critical because of **what stops when it's gone, and how long the business can survive without it**, not because of what it cost.

Think of a building: a cheap master key matters far more than an expensive painting in the lobby. Lose the painting and nothing stops. Lose the master key and nobody gets in, or the wrong person does.

I use four factors to decide how critical an asset is. My memory trick is **BDDR**:

| Factor | Question to ask |
|---|---|
| **B**usiness impact | How fast does losing it become unbearable: minutes, hours, or days? |
| **D**ependency | What else stops working when it stops? |
| **D**ata sensitivity | Does it hold personal, medical or payment data that would hurt people if exposed? |
| **R**egulatory obligation | Does a law or industry rule apply if it's lost or leaked (notifying people, fines, inspections)? |

Two reasons that sound convincing but are **not** good reasons to rank something as critical:

- **"It cost a lot."** Price measures the budget, not the business need.
- **"It's new and leadership loves it."** Excitement is a mood, not a measurement.

## My example

Harbor Lane Pet Clinic's most expensive piece of equipment is the **digital X-ray machine** (about $60,000). One of its cheapest is the **internet router** at each clinic (about $200).

| | X-ray machine | Internet router |
|---|---|---|
| Cost | ~$60,000 | ~$200 |
| **B**usiness impact | Vets can refer X-rays to a partner clinic for a day or two | Within minutes: no PawTrack, no card payments, no online check-in |
| **D**ependency | Only the X-ray AI tool depends on it | PawTrack access, card terminals, M365, phones and the booking system at that site all run through it |
| **D**ata sensitivity | Images, but stored in PawTrack, not on the machine | Everything sensitive passes through it |
| **R**egulatory | Radiation safety rules (already handled by inspection) | Card data passes through it, so PCI DSS applies |

The cheap router ranks **higher**.

## How I applied it

I sorted Harbor Lane's main assets into three tiers using BDDR:

| Tier | Meaning | Harbor Lane assets | Why |
|---|---|---|---|
| **Tier 1 – Critical** | Can't survive without it for more than minutes or hours | PawTrack, internet router/connection at each clinic, card terminals and payment provider, Microsoft 365 login accounts | The clinic stops seeing patients or taking money; owner, medical and card data; PCI and privacy rules apply |
| **Tier 2 – Important** | Painful after about a day | Online booking website, front-desk PCs, staff laptops, payroll service | Workarounds exist (phone bookings, spare PCs) but they hold personal data |
| **Tier 3 – Can wait** | Can be without it for days | X-ray machine, "Ask Harbor" chatbot, guest Wi-Fi, pet-food shop stock list | Work can be referred or done by hand. No sensitive data stored on them |

The X-ray AI tool is not ranked here yet. Ranking AI systems is part 4 of this module.

## Common mistake

My first summary named only **business impact** and **dependency**. I left out **data sensitivity** and **regulatory obligations**.

That would have pushed PawTrack's owner records or the payroll service down the list, since the clinic could limp along without them for a while. But losing or leaking them means notifying owners or staff, possible fines, and lost trust. An asset can be critical because of what it **holds**, not just because of what **stops**. All four factors count.
