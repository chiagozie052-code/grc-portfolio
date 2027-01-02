# 05.1 – Putting a yearly price on a risk (SLE × ARO = ALE)

[← Back to Module 05](README.md)

## What I learned

My everyday picture is a **cracked phone screen**.

- A new screen costs **$300** to fix.
- I crack my screen about **once every 2 years**.
- So, on average, cracked screens cost me **$300 × 0.5 = $150 a year**.

That doesn't mean I'll spend exactly $150 every year. Most years I spend nothing, and one year I spend $300. But over many years, **$150 a year is the fair average price of that risk.** Now I can decide things with it: a **$40-a-year** tough case that stops most cracks is worth it, because it saves me much more than it costs.

Risk work uses the same three ideas, with formal names:

| Term | Plain meaning | Phone version |
|---|---|---|
| **SLE** – Single Loss Expectancy | What **one** bad event costs | One new screen: $300 |
| **ARO** – Annual Rate of Occurrence | How many times a **year** you expect it | Once every 2 years = **0.5** |
| **ALE** – Annualised Loss Expectancy | **SLE × ARO**: what it costs in an **average year** | $300 × 0.5 = **$150 a year** |

Tip for ARO: "once every X years" is written as **1 ÷ X**. Once every 5 years = 0.2. Six times a year = 6.

Three things to remember:

1. **ALE lets you compare things that look nothing alike.** A rare disaster and a small problem that happens all the time can both be turned into "dollars in an average year", and then you can line them up fairly.
2. **It tells you if a fix is worth paying for.** Work out the ALE before the fix, then the ALE that's left after it. If the drop is bigger than what the fix costs each year, the fix pays for itself.
3. **The answer is only as good as the guesses that go in.** How often something happens, and what one event costs, are usually estimates. That's not a reason to skip the numbers (a word like "high" is a guess too, it just doesn't show it). It's a reason to **show your inputs next to your answer**, so people can check and argue about the guesses, not about you.

**The control rule in one line:**

> **(ALE before − ALE after) > yearly cost of the control → the control pays for itself.**

**My own summary:**

> To decide if a fix is worth paying for, I work out what the risk costs in an average year before the fix, what it still costs after the fix, and check whether that saving is bigger than what the fix costs each year. If the saving is bigger, buy it. If the price is bigger, don't.

## My example

At [Harbor Lane Pet Clinic](../00-company), the operations manager has two risks that look nothing alike.

### 1. Making two unlike risks comparable

**Risk A – the rare disaster:** ransomware locks the Microsoft 365 shared files, which have no separate backup ([R-04](../risk-register)).

**Risk B – the frequent nuisance:** front-desk staff email a pet's records or an invoice to the **wrong owner** because Outlook auto-fills a similar name (new risk **R-17**).

| | A: Ransomware on M365 files | B: Email sent to the wrong owner |
|---|---|---|
| **SLE** (one event) | **$60,000** | **$1,500** |
| How the SLE is built | About 5 days of delayed billing and ordering ($35,000) + IT contractor's recovery work ($15,000) + owner notifications and legal advice ($10,000) | Staff time to apologise and chase the email (~$300) + bill credit to keep the owner (~$200) + privacy check and possible report (~$1,000) |
| **ARO** (times a year) | Once every 5 years = **0.2** | About **6** a year (it happened 5 times last year that staff remember) |
| **ALE** (average year) | $60,000 × 0.2 = **$12,000** | $1,500 × 6 = **$9,000** |

On a High/Medium/Low chart, ransomware looks frightening and the wrong-owner email looks small. But in an average year they cost the clinic **about the same**. Without ALE, the email problem would never get looked at.

### 2. Is the control worth it?

**For ransomware:** the IT contractor proposes **automatic patching plus a separate Microsoft 365 backup** for about **$3,000 a year**.

- With the backup, files come back in about a day, so one event drops to about **$15,000**.
- With patching, the most common way in is closed, so it drops to about once every 10 years = **0.1**.

| | ALE |
|---|---|
| Before the control | $60,000 × 0.2 = **$12,000** |
| After the control (residual) | $15,000 × 0.1 = **$1,500** |
| **Saved each year** | **$10,500** |
| **Control cost each year** | **$3,000** |
| **Result** | Saves $10,500 for $3,000 → **worth it** (about $7,500 better off a year) |

**A control that is NOT worth it (on this risk alone):** a security company offers 24/7 monitoring for **$18,000 a year**. Say it halves how often ransomware gets through (0.2 → 0.1): ALE goes from $12,000 to $6,000, saving **$6,000**. Paying $18,000 to save $6,000 doesn't add up, so the backup and patching come first.

**For the wrong-owner email:** the IT contractor can turn on an Outlook warning when an email with an attachment goes outside the clinic, and turn off auto-fill for owner addresses, for about **$1,200 a year** (setup and upkeep). This cuts it from about 6 to about 2 a year.

| | ALE |
|---|---|
| Before | $1,500 × 6 = **$9,000** |
| After | $1,500 × 2 = **$3,000** |
| **Saved each year** | **$6,000** |
| **Control cost each year** | **$1,200** |
| **Result** | **Worth it** |

### 3. The inputs, published next to the answer

These are guesses, so I'm showing them with their ranges. If someone disagrees with my answer, this is where the argument should happen.

| Input | My best guess | Range | Where it comes from |
|---|---|---|---|
| Ransomware SLE | $60,000 | $40,000–$90,000 | Days of downtime × lost billing, plus contractor and legal quotes |
| Ransomware ARO | 0.2 (1 in 5 years) | 0.1–0.33 (1 in 10 to 1 in 3 years) | Rough industry rates for small businesses with no separate backup; the clinic has had no attack yet |
| Wrong-owner email SLE | $1,500 | $500–$5,000 | Most are cheap; one sent with a full medical history could need a formal report |
| Wrong-owner email ARO | 6 a year | 4–10 a year | Staff memory of last year; nobody logs these yet |

Even at the **low** end of the ransomware range (SLE $40,000, ARO 0.1 → ALE $4,000), the backup and patching still save more than their $3,000 cost. So the decision holds up even if my guesses are too high.

**Update, January 2, 2027:** the $3,000 was only the quoted price. With staff time and testing added, I estimate about $6,850 a year. It's still worth it on my best guess, but **not** at the low end. See [10.2](../10-treatment-and-budget/2-what-a-control-really-costs.md).

## How I applied it

1. I priced an existing risk (R-04, ransomware) and a new one (R-17) in dollars per year instead of only High/Medium/Low, showing the SLE, ARO and ALE for each.
2. I ran the control rule on three possible controls: **backup + patching (yes)**, **24/7 monitoring (no, not on this risk alone)** and **the Outlook warning (yes)**.
3. I added a new risk to the [risk register](../risk-register) as **R-17**: front-desk staff email pet records or invoices to the wrong owner because Outlook auto-fills a similar name.
   - **Likelihood 5 × Impact 2 = 10 (Medium).** Likelihood is 5 because it already happens several times a year. Impact is 2 because each one is cheap on its own. But its **ALE is about $9,000 a year**, close to the ransomware risk, which is why it belongs on the list.
4. My suggested next step: start a simple log of wrong-owner emails, so next year's ARO is a count instead of a memory.

## Practice

Two practice questions I worked through, both set at Harbor Lane.

**1. Backup internet for the router.** The main clinic's router dies about **2 times a year**, and each outage costs about **$4,000** in lost bookings and card payments. A backup 4G connection costs **$1,500 a year** and cuts each outage to about **$500**.

| Step | Working | Answer |
|---|---|---|
| ALE now | $4,000 × 2 | **$8,000** a year |
| ALE with the backup | $500 × 2 | **$1,000** a year |
| Saving | $8,000 − $1,000 | **$7,000** a year |
| Decision | Costs $1,500, saves $7,000 | **Buy it.** In my words: "yes, because we're saving $5,500 a year" (the $7,000 saved minus the $1,500 it costs) |

**2. Tracking and remote wipe for laptops.** A vet loses a laptop with records on it about **once every 4 years** (ARO = 1 ÷ 4 = 0.25), costing about **$12,000** each time. A tracking and remote-wipe service costs **$4,000 a year** and cuts each loss to about **$2,000**.

| Step | Working | Answer |
|---|---|---|
| ALE now | $12,000 × 0.25 | **$3,000** a year |
| ALE with the service | $2,000 × 0.25 | **$500** a year |
| Saving | $3,000 − $500 | **$2,500** a year |
| Decision | Costs $4,000, saves $2,500 | **Don't buy it.** The clinic would be $1,500 a year worse off |

What I learned from question 2: the ALE is **already a yearly number**. $3,000 isn't "every 4 years", it's the $12,000 loss spread across those 4 years. Checking over 4 years gives the same answer: without the service, one loss = $12,000; with it, 4 × $4,000 + $2,000 = $18,000, so $6,000 more over 4 years ($1,500 a year).

## Common mistake

**Reading ALE as "what we'll lose this year."** It's an average over many years. Ransomware won't cost $12,000 every year: most years it's $0, and one year it could be $60,000 or more. Don't promise anyone a yearly bill.

**Hiding the inputs.** If you only show "$12,000", people argue about whether to trust you. Show the SLE, the ARO and their ranges, and the argument moves to the numbers, where it belongs.

**Comparing a one-off price with a yearly saving.** A $9,000 backup system that lasts three years costs $3,000 a year. Always turn the control's cost into a yearly figure before comparing it to the ALE saved.

**Refusing to put a number on it because the inputs are guesses.** "High" is a guess too. A number with its range shown is more honest than a word that hides how unsure it is.
