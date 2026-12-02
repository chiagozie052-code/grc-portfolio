# 05.1 – Putting a yearly price on a risk (SLE × ARO = ALE)

[← Back to Module 05](README.md)

## What I learned

My everyday picture is **car insurance**. Before an insurer sets your premium, it does a simple sum:

- Writing off a car costs **$20,000**.
- The average driver writes off a car about **once every twenty years**.
- So the fair yearly charge for that risk is **$20,000 ÷ 20 = $1,000 a year**.

Charge less and the insurer slowly loses money. Charge more and a competitor undercuts them. Nobody thinks this means you'll have exactly $1,000 of claims every year. Most years you have nothing, and one year you might lose the whole car. But **averaged over lots of drivers and lots of years, $1,000 is the honest price of that risk.**

Risk work uses the same three ideas, with formal names:

| Term | Plain meaning | Car version |
|---|---|---|
| **SLE** – Single Loss Expectancy | What **one** bad event costs | The price of the car: $20,000 |
| **ARO** – Annual Rate of Occurrence | How many times a **year** you expect it | Once every 20 years = **0.05** |
| **ALE** – Annualised Loss Expectancy | **SLE × ARO**: what it costs in an **average year** | $20,000 × 0.05 = **$1,000 a year** |

Tip for ARO: "once every X years" is written as **1 ÷ X**. Once every 5 years = 0.2. Six times a year = 6.

**In my own words:**

> ALE is the number that makes two very different risks comparable on the same line. A rare disaster and a frequent nuisance can both be turned into "what this costs us in an average year", and that's the only way to compare them honestly.
>
> The decision rule is the same one an insurer uses when deciding whether to give a discount to drivers who fit a tracker. Work out the ALE before the control, work out the ALE that's left with the control, and compare the difference to what the control costs each year.
>
> What the maths won't do is make the inputs true. How often something happens is usually a guess with a huge range, and the cost of one event is built from guesses about downtime and legal costs. That isn't a reason to refuse to put a number on it, because "high" and "medium" are guesses too, they just hide how unsure they are. It's a reason to **publish the inputs next to the answer**, so people argue about the frequency estimate instead of about whether you're believable.

**The control rule in one line:**

> **(ALE before − ALE after) > yearly cost of the control → the control pays for itself.**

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

## How I applied it

1. I priced an existing risk (R-04, ransomware) and a new one (R-17) in dollars per year instead of only High/Medium/Low, showing the SLE, ARO and ALE for each.
2. I ran the control rule on three possible controls: **backup + patching (yes)**, **24/7 monitoring (no, not on this risk alone)** and **the Outlook warning (yes)**.
3. I added a new risk to the [risk register](../risk-register) as **R-17**: front-desk staff email pet records or invoices to the wrong owner because Outlook auto-fills a similar name.
   - **Likelihood 5 × Impact 2 = 10 (Medium).** Likelihood is 5 because it already happens several times a year. Impact is 2 because each one is cheap on its own. But its **ALE is about $9,000 a year**, close to the ransomware risk, which is why it belongs on the list.
4. My suggested next step: start a simple log of wrong-owner emails, so next year's ARO is a count instead of a memory.

## Common mistake

**Reading ALE as "what we'll lose this year."** It's an average over many years. Ransomware won't cost $12,000 every year: most years it's $0, and one year it could be $60,000 or more. Don't promise anyone a yearly bill.

**Hiding the inputs.** If you only show "$12,000", people argue about whether to trust you. Show the SLE, the ARO and their ranges, and the argument moves to the numbers, where it belongs.

**Comparing a one-off price with a yearly saving.** A $9,000 backup system that lasts three years costs $3,000 a year. Always turn the control's cost into a yearly figure before comparing it to the ALE saved.

**Refusing to put a number on it because the inputs are guesses.** "High" is a guess too. A number with its range shown is more honest than a word that hides how unsure it is.
