# 01 – Risk fundamentals, and where AI fits

| Part | Status |
|---|---|
| The five risk words (this page) | ✅ Done |
| What frameworks give you | ⏳ Coming soon |
| Why passing an audit does not mean low risk | ⏳ Coming soon |
| Why AI became its own risk category | ⏳ Coming soon |

---

## What I learned

Five words show up in every risk conversation. They are easy to mix up, so here they are in plain words:

| Word | Plain meaning | Quick test |
|---|---|---|
| **Asset** | Something the business values and would hate to lose | "Would it hurt if this was gone, broken or leaked?" |
| **Threat** | Who or what could cause harm | "Who or what could do damage?" |
| **Vulnerability** | A weakness that lets the threat get in or do damage | "What gap makes it possible?" |
| **Risk** | The chance that a threat uses a weakness to harm an asset, and how bad that would be | "What could happen, and how much would it cost?" |
| **Control** | Something that lowers the chance or the damage | "What stops it, spots it, or limits it?" |

The big idea: **a risk is a sentence, not a single word.** "Ransomware" is not a risk; it is a threat. "Data breach" is not a risk; it is an outcome. A risk only becomes useful when it says **who** could cause harm, **how** (which weakness), **what** it reaches, and **what it would cost**. Only then can someone own it, score it and fix it.

## My example

At Harbor Lane Pet Clinic:

| Word | Example |
|---|---|
| Asset | PawTrack, which holds 12,000 pet owners' contact details and every pet's medical history |
| Threat | A former front-desk employee who left on bad terms |
| Vulnerability | Leavers' PawTrack accounts are not always removed, because the IT contractor only hears about leavers when someone remembers to email them |
| Risk | (see the sentence below) |
| Control | HR's leaver checklist triggers same-day account removal, plus a monthly review of active PawTrack users against the staff list |

**Weak risk (a noun):** "Insider threat."

**Strong risk (a sentence):**
> A former employee whose PawTrack account was never removed could log in from home and export the 12,000-owner contact list, leading to owner notifications, lost trust and an estimated $40,000–$80,000 in response costs and lost business.

The sentence names the who (former employee), the how (account never removed), what it reaches (the owner contact list) and the cost (notification, trust, dollars).

## How I applied it

I took four "noun risks" that people often write and rewrote each as a full sentence for Harbor Lane. All four now sit in the [risk register](../risk-register).

| Noun version | Sentence version |
|---|---|
| Phishing | An attacker could send a fake Microsoft 365 login email to front-desk staff, who have no multi-factor login, steal a password and read the shared inbox where owners send vaccine records and card-payment questions, leading to a data leak and roughly $25,000 in clean-up costs. |
| Lost laptop | A vet could lose an unencrypted laptop taken home after a shift, exposing saved PawTrack exports of pet and owner records, which could require notifying owners and cost around $15,000. |
| Ransomware | Ransomware arriving through an unpatched front-desk PC could lock the shared files in Microsoft 365 that have no separate backup, stopping invoicing and stock ordering for up to a week and costing about $60,000 in lost revenue and recovery. |
| Insider threat | (the strong sentence above) |

Then I matched each risk to a control and noted what type of control it is:

| Risk | Control | Type |
|---|---|---|
| Former employee keeps access | Same-day leaver removal + monthly user review | Preventive + detective |
| Phishing for M365 passwords | Turn on multi-factor login for all staff | Preventive |
| Lost laptop | Full-disk encryption on every laptop | Preventive (limits damage) |
| Ransomware locks files | Automatic patching + separate backup of M365 files | Preventive + corrective |

## Common mistake

**Writing the threat or the outcome and calling it a risk.** "Ransomware", "hackers" or "data breach" in a register looks busy but helps nobody: you cannot tell which system it hits, which gap allows it, or how much it matters, so no one can own it or decide what to spend. If a risk line does not answer *who, how, what it reaches and what it costs*, it is not finished.

A second, smaller trap: **calling a weakness a threat.** "No multi-factor login" is a vulnerability (a gap), not a threat (an attacker). Keeping them apart is what makes the sentence work.
