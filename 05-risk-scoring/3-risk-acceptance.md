# 05.3 – Accepting a risk on the record

[← Back to Module 05](README.md)

## What I learned

My everyday picture is **putting off a car repair**.

The mechanic says my brakes are wearing thin. I can't afford the $800 job this month, so I decide to wait. There are two ways that decision can happen:

- **Nobody really decides.** I just don't book it. Months go by, I forget, and one day the brakes fail. Nobody ever *chose* that risk. It just piled up.
- **Somebody decides, on the record.** I write down: "I'm putting off the brake job, it's my car and my call. I'll get it done by March at the latest, or sooner if the brakes start squeaking or the mechanic says they're under 3 mm. Until then I'll drive gently and keep more distance." Now it's a real decision, with a name, an end date and a backup plan.

**Accepting a risk** is choosing *not* to fix something for now, and living with what might happen. That's allowed. Not every risk is worth paying to fix (see [05.1](1-annualised-loss-expectancy.md)). But an acceptance only counts if somebody can read it a year later and see **who** decided, **what** they took on, **until when**, and **what keeps things safe** in the meantime.

### My 3-sentence template

| Sentence | What it says | Car version |
|---|---|---|
| **1. WHO + WHAT** | The person who owns the risk accepts *this* exposure (what could happen, and roughly what it would cost), and why it isn't being fixed | "I, the car's owner, accept the risk of my brakes wearing out, because I can't fund the $800 repair this month." |
| **2. HOW LONG + REVIEW** | The end date, how often it's checked, and the **triggers** that force an earlier review | "This lasts until March. I'll check monthly, or sooner if they squeak or drop under 3 mm." |
| **3. SAFETY NET** | What's in place so the bad day is "slower" rather than "nothing works" | "Until then I'll drive gently and leave more space." |

### Who should be the owner?

I asked this one myself: *how do I know what title to use for the owner of the risk?*

The answer: **the owner is the boss of the business team that lives with the damage if it happens**, not the IT person who would do the fix. Ask: *"If this goes wrong, whose work stops, and who has the budget or authority to say yes or no to fixing it?"* That person signs.

- IT, a contractor or an agency can be the one who **fixes** it ("fix by"), but they don't **own** it.
- It's like a patient signing their own consent form: the person who will live with the result is the one with the right to sign.

**My own summary:**

> An acceptance is a decision someone made, not a decision nobody took. It needs a name (the business owner, not IT), what they're accepting and roughly what it costs, an end date, review triggers, and a backup plan. **The date is the whole control**: without it, a "temporary" acceptance quietly becomes forever.

## My example

At [Harbor Lane Pet Clinic](../00-company), owners book appointments through the **online booking website**, which the web agency runs on **one hosting server with no backup host**. If that host goes down, online booking is offline until it's fixed, which could take up to **2 days**. In that time the clinic loses bookings from owners who go elsewhere, and the front desk is swamped with calls: about **$3,000 a day**, so up to **$6,000** for one outage (new risk **R-18**).

The web agency quoted about **$4,800 a year** for a backup host that switches over automatically. Using [05.1](1-annualised-loss-expectancy.md): an outage like this happens about once every 3 years (ARO ≈ 0.33), so the ALE is **$6,000 × 0.33 ≈ $2,000 a year**. Paying $4,800 a year to save about $2,000 isn't worth it right now, so the clinic decides **not to fund it**, and accepts the risk on the record instead.

**My acceptance (3 sentences):**

> **1.** The operations manager, who runs the front desk and booking at all three clinics and owns the booking budget, accepts the risk that a failure at the booking website's single hosting server takes online booking offline for up to 2 days, costing about $3,000 a day (around $6,000 per outage), because the $4,800-a-year backup host is not funded this year.
>
> **2.** This acceptance expires on **December 31, 2027** and must be decided again then rather than rolling over; it is reviewed every 3 months, or sooner if the website goes down more than twice in a year, an outage costs more than the estimate, or recovery takes longer than 2 days.
>
> **3.** In the meantime, the front desk keeps a **phone and paper booking backup** (printed appointment sheets at each site, with a website banner telling owners to call), tested once before the end of the next quarter, so an outage means slower booking, not no booking.

**Weak version vs. on-the-record version**

| Weak ("nobody decided") | On the record |
|---|---|
| "We've decided to accept the website risk for now." | Names **who** (operations manager), **what** (up to 2 days offline, ~$6,000), and **why** (backup host not funded) |
| No end date | **Expires Dec 31, 2027** |
| "We'll keep an eye on it." | **Every 3 months**, plus three clear triggers |
| No plan for the bad day | **Phone and paper booking**, tested once |

## How I applied it

1. I wrote my own practice answer from the lesson first (set at the course's company), then rewrote it for Harbor Lane using the **3-sentence template**.
2. I used **ALE** from 05.1 to show *why* accepting is reasonable here: the fix costs more each year than the risk does.
3. I named the **operations manager** as owner, because the front desk and bookings are what stop, and that's the budget the fix would come from. The web agency is "fix by", not owner.
4. I added the risk to the [risk register](../risk-register) as **R-18**:
   - **Likelihood 3 × Impact 3 = 9 (Medium).** Likelihood is 3 (possible: about once every 3 years). Impact is 3 (significant: around $6,000 for one outage).
   - The register now shows it as **Accepted until Dec 31, 2027**, so anyone reading it can see this was a choice, not a gap nobody noticed.

## Common mistake

**No end date.** "Accepted" with no expiry is how a clinic ends up living with a risk nobody alive in the building actually chose. The date is what makes someone look at it again.

**The wrong person signs.** If the IT contractor or web agency "accepts" a risk, the person who actually lives with the damage never agreed to it. The business owner signs; IT fixes.

**Vague triggers.** "Review if things get worse" doesn't tell anyone when to act. Use triggers you can count: more than 2 outages a year, costs above the estimate, recovery longer than 2 days.

**No safety net.** Accepting a risk doesn't mean doing nothing. A cheap fallback (like paper booking) turns a bad day into a slow day.
