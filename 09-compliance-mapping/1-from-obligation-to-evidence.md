# 09.1 – From obligation to evidence

[← Back to Module 09](README.md)

## What I learned

An everyday picture is the **cleaning sheet on the back of a restaurant bathroom door**.

| | Plain meaning | Bathroom version |
|---|---|---|
| **Obligation** | What the rule says must be true | Bathrooms must be kept clean |
| **Control** | What we do about it | Staff clean every hour |
| **Evidence** | The proof that we did it | The sheet, with times and initials |
| **Owner** | The one person who answers for it | The shift manager |

Without the sheet, all the manager can say is "we clean every hour". With it, anyone can check.

**Compliance mapping** means writing those four things on one line, for every rule that applies to us.

### Three habits that make a map useful

1. **Use one control for several rules.** Cleaning the bathroom may satisfy the health inspector *and* the landlord. The staff don't clean it twice. They clean once, and the same sheet answers both.
2. **Put one named person on each line.** If a line belongs to "IT and the front desk", each one thinks the other is doing it.
3. **Keep the proof fresh.** A sheet last signed in March says nothing about today.

### A policy is not proof

A policy is the sign that says "this bathroom is cleaned every hour". It tells people what **should** happen. The initials show what **did** happen. An auditor will ask for both, and a sign with an empty sheet under it looks worse than no sign at all.

**In short:**

> For every rule: what must be true, what we do about it, how we'd prove it, and who owns it. If the proof box is empty, the control is only a promise.

## My example

At [Harbor Lane Pet Clinic](../00-company), take one rule: **only current staff can get into PawTrack**.

| Part | At the clinic |
|---|---|
| **Obligation** | Only current staff can access PawTrack |
| **Control** | Logins are turned off the day someone leaves |
| **Evidence** | Dated tickets, matched to the list of people who left |
| **Owner** | Operations manager |

The **matching** is the important part. Five tidy tickets look good, but if the payroll list shows **six** people left, somebody's login may still be on. *(Example numbers.)*

## How I applied it

1. I built a small **compliance map**, and filled in the evidence column honestly:

   | Obligation | Where it comes from | Control | Evidence we'd show | Owner | Have it today? |
   |---|---|---|---|---|---|
   | Only current staff can access PawTrack | Clinic's IT policy | Logins off the same day someone leaves | Dated tickets matched to payroll's leaver list | Operations manager | ❌ No |
   | PawTrack access is reviewed | Clinic's IT policy | Monthly user review | Dated review, plus the logins it removed | Operations manager | ❌ No |
   | Patient records can be recovered | Practice owner's targets ([07.2](../07-business-continuity/2-reading-a-schedule-against-a-target.md)) | Restore test every 6 months | Test record: date, hours taken, who checked it ([08.3](../08-disaster-recovery/3-an-untested-backup-is-a-hypothesis.md)) | Operations manager | ❌ Not run yet |
   | A vet makes the final call on every X-ray | Clinic's own rule for the AI assistant | Vet reads it before the pet goes home | One-line record in PawTrack ([09.3](3-compliant-and-safe-are-different-claims.md)) | Practice owner | ❌ Nothing written down |
   | Card payments are protected | Card-payment rules (PCI DSS) | Yearly check | Dated, passed result | Operations manager | ✅ Yes |

   Four of the five controls sound fine in a meeting. Only **one** could be proved today.

2. I looked for **controls that do two jobs**. Turning off a leaver's login the same day helps protect owners' personal data and controlled-drug records too. The clinic does it once, keeps one set of tickets, and points each rule at the same proof.

3. I set a **"fresh until" rule** for the evidence: monthly reviews go stale after a month, restore tests after 6 months and the card check after a year. Anything older counts as missing.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**. R-20 already covers controls that exist only on paper, and R-01 covers the leaver whose login was never removed. This map is how the clinic would work through R-20, one line at a time.

## Common mistake

**Offering the policy as the evidence.** It shows what was meant to happen. The dated records show what happened.

**Leaving the evidence column until last.** It's the quickest way to find the controls that aren't real, so I'd fill it in early.

**Doing the same work once per rulebook.** Three rules asking for access reviews need one good review, not three.

**Writing a team as the owner.** A team can do the work, but one named person has to answer for it.
