# 06.2 – Selecting from a catalog without ordering everything

[← Back to Module 06](README.md)

## What I learned

My everyday picture is a **restaurant menu**.

A big menu has 150 dishes. Nobody orders all of them. The menu is useful because the kitchen has already thought of lots of good options, including ones you'd never have come up with. You pick what suits **you**: a family of six orders more than one person grabbing lunch, and someone with a nut allergy skips certain dishes.

A **control catalog** is that menu. The best-known one is **NIST SP 800-53**: hundreds of security controls, grouped into families like *access control*, *audit and accountability*, *contingency planning* and *incident response*. Its value is that someone has already thought of the control you would have forgotten. It is **not a checklist to finish**.

### How you're supposed to pick

| Step | Plain meaning | Menu version |
|---|---|---|
| **1. Categorize the system** | Decide how bad it would be if this system leaked, was changed, or went down: low, moderate or high | How many people are you feeding? |
| **2. Start from a baseline** | NIST gives a ready-made "starter pack" of controls for low, moderate and high systems. Higher = bigger pack | The set menu for 2 vs the set menu for 6 |
| **3. Tailor it** | Add, remove or adjust controls to fit what the system **actually does**, and write down why | "No nuts, extra rice" |

### Why "just do all of them" fails

| Reason | Plain meaning | Menu version |
|---|---|---|
| **Every control costs people time, forever** | Each one needs an **owner**, **evidence** that it works, and a **review**. 30 controls done properly beat 200 done badly | Every dish you order, you have to pay for and eat |
| **Some controls clash** | More isn't always safer. Logging everything collects personal data that privacy rules say to keep to a minimum. A strict lockout stops password guessing but can lock real staff out | Two dishes that taste awful together |
| **A control on paper only is worse than none** | If nobody checks it works, the plan **counts it as working** when it isn't, so nobody fixes the real gap | A menu photo of a dish the kitchen ran out of months ago |

### The question to ask instead

For every control someone proposes: **which risk does this reduce, and by how much?** If nobody can answer, it's not needed, it's just on the menu.

And **"number of controls in place" is a bad measure** of security. It rewards adding cheap controls and never checking any of them. A slide saying "200 controls in place" can sit on top of a company where nobody has restored a backup in a year.

**My own summary:**

> A catalog is a menu, not a to-do list. Categorize the system, start from the matching baseline, then tailor it to what the system really does. Every control needs an owner, evidence and a review, some controls fight each other, and a control nobody checks is worse than no control. Ask "which risk does this reduce, and how much?", never "how many controls do we have?"

## My example

At [Harbor Lane Pet Clinic](../00-company), I used the tiers from [Module 02](../02-assets-and-criticality/1-what-makes-an-asset-critical.md) as the categorization:

| System | Category | What it gets |
|---|---|---|
| **PawTrack** (Tier 1) | High: pet medical records, owner details, controlled-drug logs, and the clinic stops without it | A big pack: multi-factor login, same-day leaver removal, monthly user review, activity logging, tested backups, an incident plan |
| **Pet-food shop stock list** (Tier 3) | Low: no personal data, can be done on paper for days | Almost nothing: a password and an occasional copy |

Giving the stock list the PawTrack pack would waste the IT contractor's 10 hours a week on something that barely matters.

### Two clashes I found at Harbor Lane

| Clash | What goes wrong | How to balance it |
|---|---|---|
| **Logging vs privacy** | Keeping every "Ask Harbor" chatbot conversation forever "for security" means storing owners' names, phone numbers and pets' symptoms forever, which goes against the 90-day deletion rule in R-09 | Log *who changed the chatbot's settings* (useful, little personal data), and delete chat logs after 90 days |
| **Lockout vs getting work done** | Locking a PawTrack account after 3 wrong passwords stops guessing, but could lock the on-call vet out at 7 a.m. with an emergency on the table | Multi-factor login does the job better; use a longer lockout threshold and a fast, checked unlock process |

### The control that only exists on paper

When the IT contractor set the clinic up, they handed over a **written IT policy** listing about 60 controls, including "leavers removed the same day", "PawTrack users reviewed monthly" and "backups checked weekly". Nobody is named as owner of most of them, there's no schedule, and there's **no record that any of them has ever been done**. The [company page](../00-company) already says the contractor is only *supposed* to remove leavers.

That's the alarm sign with no alarm behind it: anyone reading the policy (an auditor, the card-payment check, the owner) thinks the clinic is covered. I added this as **R-20**.

## How I applied it

1. I used the **Module 02 tiers** as the categorization, so PawTrack gets a big starter pack and the stock list gets almost nothing.
2. For each control on the PawTrack list I asked **"which risk does this reduce?"** and linked it to a register line (for example, same-day leaver removal → R-01).
3. I checked for **clashes** and found two (chat logging vs the R-09 deletion rule, and lockout vs the early-morning vet).
4. I checked the written policy for **evidence** and found paper-only controls, which became **R-20**:
   - **Likelihood 4 × Impact 4 = 16 (High).** Likelihood 4 (likely: leaver removal already slips, so a gap like this shows up most years). Impact 4 (major: a missed leaver or an unchecked backup failing on the day it's needed, about $30,000–$50,000).
   - Owner: operations manager (fix by IT contractor).
   - Control: cut the policy down to the controls that reduce a real risk in the register, give each one a named owner and a schedule, and keep simple evidence (a dated checklist or screenshot) every time it's done.

## Common mistake

**Thinking more controls means less risk.** Past a point, extra controls just mean more things nobody maintains. Thirty that work beat two hundred that don't.

**Reporting "number of controls" as the headline.** It's easy to count and tells you almost nothing. Report on whether the important ones are **proven to work** (like "backup restored successfully on 3 March").

**Copying the whole baseline and never tailoring.** The baseline is a starting point. Skipping the "what does this system actually do?" step gives you controls that don't fit and gaps that do matter.

**Counting a control that's never been checked.** If there's no evidence, treat it as missing. A paper control makes people stop looking for the gap.
