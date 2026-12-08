# 06.1 – Five kinds of control

[← Back to Module 06](README.md)

## What I learned

My everyday picture is **protecting a car**.

Think about everything people do so their car doesn't get stolen or wrecked. Each thing does a *different job*:

| Kind of control | What it does to the risk | Car version |
|---|---|---|
| **Preventive** | Stops the bad thing happening, or limits how far it gets, **before** it happens | Locking the doors, a steering-wheel lock |
| **Detective** | **Tells you** something is happening or has happened | The car alarm going off, a phone alert from a tracker |
| **Corrective** | Makes the damage **smaller after** it happens, and gets you back on the road | Insurance, a spare key, a spare tyre |
| **Compensating** | A **stand-in** used because the proper control isn't there (yet) | The door lock is broken and the part is weeks away, so you park in a locked garage until then |
| **Deterrent** | Makes a bad person **think twice** before trying | A flashing "alarm fitted" sticker on the window |

(The lesson's examples covered the first four. Deterrent is the fifth kind most lists include. Some lists also use "directive", meaning rules and policies that tell people what to do. The point is the same either way: different controls do different jobs.)

### Why the kinds matter

The big lesson is that **a design made only of preventive controls is weak**, even if every lock is excellent.

Locks fail. Someone always gets through eventually. When that happens:

- With **no detective control**, nobody notices. The thief has hours, not minutes.
- With **no corrective control**, there's nothing to fall back on. A small problem becomes a huge, slow recovery.

So "nothing gets through" is not a real plan. A good design assumes something *will* get through, and asks: **will we notice, and can we recover?**

**My own summary:**

> Sort every control by what it does: stop it, spot it, fix it, stand in for something missing, or scare people off. When I review someone's controls, I **count the kinds first**. A missing kind (like no alarm at all) tells me more than one weak lock does.

## My example

At [Harbor Lane Pet Clinic](../00-company), the big ransomware risk is **R-04**: ransomware gets in through an unpatched front-desk PC and locks the Microsoft 365 shared files, stopping invoicing and ordering for up to a week (about $60,000).

Here's what a balanced set of controls for that risk looks like, sorted by kind:

| Control at Harbor Lane | Kind | Why |
|---|---|---|
| Automatic patching on front-desk PCs, and keeping card terminals on their own network so an infection can't jump to them | **Preventive** | Stops it getting in, or limits how far it spreads, before anything happens |
| An alert to the IT contractor's phone when hundreds of files change in a few minutes | **Detective** | Ransomware scrambles lots of files fast. This tells someone it's happening |
| A separate backup of Microsoft 365 files, kept where ransomware can't reach it, and **actually restored as a test** | **Corrective** | Makes the damage smaller after the event: restore instead of pay or rebuild |
| Until the separate backup is bought next quarter, the IT contractor copies the shared folders to an unplugged drive every Friday and checks it opens | **Compensating** | A stand-in for the proper backup that doesn't exist yet (the garage for the broken lock) |
| A banner on outside emails ("This came from outside Harbor Lane, be careful with attachments") | **Deterrent / directive** | Makes staff stop and think before opening the attachment |

### Counting the kinds at Harbor Lane today

When I counted what the clinic **actually has right now**, it looked like this:

| Kind | What the clinic has today |
|---|---|
| Preventive | Antivirus, a firewall on each router, passwords, (some) patching |
| Detective | **Nothing anyone watches.** Antivirus warnings go to an inbox the IT contractor checks during their 10 hours a week |
| Corrective | **Nothing tested.** M365 files have no separate backup; nobody has tried restoring PawTrack |
| Compensating | None |
| Deterrent | None |

That's almost all preventive. If ransomware or a stolen login gets past the antivirus on a Friday evening, nobody would know until Monday at the earliest. I added this gap as **R-19**.

## How I applied it

1. I took the controls already in the [risk register](../risk-register) for ransomware (R-04) and the clinic's real setup from the [company page](../00-company), and labelled each one by **kind**.
2. I **counted the kinds** before judging any single control. The missing columns (detective and corrective) were the real finding.
3. I added the gap to the register as **R-19**:
   - **Likelihood 3 × Impact 4 = 12 (Medium).** Likelihood 3 (possible: something gets past prevention every few years). Impact 4 (major: the *extra* cost of finding an attack days late instead of in minutes, about $30,000–$50,000).
   - Owner: operations manager (fix by IT contractor).
   - Control: the mass-file-change alert going to someone who will act on it out of hours, plus a tested restore.

## Common mistake

**Thinking "all preventive" is the strongest design.** It feels safe ("nothing gets through!"), but prevention always fails sometime. An all-preventive design has no alarm to notice and no insurance to fall back on, so a small incident becomes a recovery project.

**Calling a backup preventive.** A backup doesn't stop ransomware getting in. It reduces the damage afterwards, so it's **corrective**. Getting the kind wrong hides the gap.

**Treating a compensating control as permanent.** The Friday copy to an unplugged drive is fine as a stand-in. It needs an end date (like an acceptance in [05.3](../05-risk-scoring/3-risk-acceptance.md)), or the "temporary" fix becomes the forever fix.

**Having an alarm nobody hears.** A detective control only counts if a person sees the alert and acts on it in time. Alerts sitting in an inbox until Tuesday are not detection.
