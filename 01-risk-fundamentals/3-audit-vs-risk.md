# 01.3 – Passing an audit does not mean low risk

[← Back to Module 01](README.md)

## What I learned

A passed audit or a certificate shows that the company **met a standard**, for the systems that were **in scope**, at **one point in time**, based on a **sample of evidence**. That's useful, but it is not the same as being low risk.

It falls short in three ways:

| Gap | Plain meaning | Question to ask |
|---|---|---|
| **Scope** | The audit only looked at some systems. Anything outside the scope was never checked | "Does it cover everything that matters?" |
| **Time** | The audit is a snapshot. Systems, staff and threats change the day after it ends | "What has changed since?" |
| **Depth** | The audit shows a control *exists* (a policy, a setting, a log). It doesn't show the control *works under pressure* | "Has anyone actually tested it for real?" |

The formula I use when someone says "we passed, so we're fine":

> It shows **___**. It does not show **___** because of scope, time and depth. To prove it, I'd want **___**.

## My example

Harbor Lane Pet Clinic passed its yearly **PCI DSS** check (the card industry's security rules) in March. The owner now tells investors, "We passed our security audit, so we're low risk."

Using the formula:

> It shows **that the card terminals and online payment page met the card industry's rules last March**. It does not show **that the clinic is low risk** because:
> - **Scope:** the PCI check only covered card payments. PawTrack (12,000 owners' records), Microsoft 365, staff laptops and the X-ray AI tool were never looked at.
> - **Time:** since March, two front-desk staff have left (were their accounts removed?), and the website agency pushed a new booking page.
> - **Depth:** the auditor saw a backup *policy*, but nobody has ever tried to *restore* the PawTrack data from a backup.
>
> To prove it, I'd want **a full list of systems and data, current scan and monitoring results, a real backup restore test, a basic penetration test of the booking site, a tabletop exercise, and the owner's written sign-off on any risks they choose to accept.**

## How I applied it

I turned "what would actually show low risk" into a checklist for Harbor Lane, and marked what they have today:

| Evidence | Fixes which gap | Harbor Lane today |
|---|---|---|
| Full inventory of systems and data | Scope | ⚠️ Partial (only the company profile list) |
| Current vulnerability scans and monitoring | Time | ❌ None |
| Backup restore test | Depth | ❌ Never done |
| Penetration test of the booking website | Depth | ❌ Never done |
| Tabletop exercise (e.g. "ransomware hits on a Monday") | Depth | ❌ Never done |
| Risks the owner has formally accepted, in writing | All three | ❌ None. Risks are just "known about" |

I also added a new risk to the [risk register](../risk-register) (R-05), because "we passed the audit" can stop people from looking further.

## Common mistake

My own first answer was that passing an audit proves the systems **can hold up against an attacker**. That is exactly the trap. An audit checks that controls are *in place*, on a sample, for what was in scope. It never tested whether a real attacker could get past them.

**Lesson:** treat an audit report as one piece of evidence, not as the conclusion. "Compliant" and "secure" are different claims.
