# 05.2 – What a risk matrix can and can't tell you

[← Back to Module 05](README.md)

## What I learned

My everyday picture is the **spice level on a restaurant menu**: 🟢 mild, 🟠 medium, 🔴 hot.

Most people never ask how many chillies are in a dish. They glance at the little label and know roughly what they're getting. That only works if two things are true:

1. **A hotter dish never gets a milder label.** If the "mild" curry is actually hotter than the "hot" one, the labels are worse than useless, because people trust them and get burned.
2. **Everyone agrees what "hot" means.** If one cook calls something "hot" at a level another cook calls "mild", the same label means different things on different nights.

And there's one thing the label **can't** do: tell you *how much* hotter. Two dishes can both say 🔴 hot, and one can be ten times hotter than the other. "Medium × hot" isn't a number either. They're labels in an order, not amounts.

A **risk matrix** (also called a heat map) is the same idea, using **likelihood** and **impact** instead of chillies. Its job is to let busy people who will never read the full risk register glance at one picture and see **which few risks stand out**.

Two rules make a matrix trustworthy:

| Rule | Plain meaning | Menu version |
|---|---|---|
| **Monotonic** (always goes the same way) | If you keep impact the same and make it more likely, the rating can only go **up or stay the same**, never down. Same the other way round. | A hotter dish never gets a milder label |
| **Defined** | Every word on the scale has **numbers behind it**, written down where anyone can find them. "Possible" = once every 2–10 years, not "whatever it feels like". | Everyone agrees what "hot" means |

And one thing it can't carry:

| What it can't do | Why |
|---|---|
| **Arithmetic** | High / Medium / Low (and 1 to 5) are an **order**, not real amounts. Multiplying them and comparing the answers is doing maths on labels. Two risks in the **same box** can be miles apart in real cost. |

**My own summary:**

> When a risk is worse, it has to get a stronger color (like red) so people understand it at a glance, and it can never get a calmer color than a milder risk. The words need numbers behind them, like "this risk can happen once every 2–10 years". And just because two risks are both red doesn't mean they're equal.

**The rule in one line:**

> **Use the matrix to choose what gets talked about. Use the real estimates (like ALE) to choose what gets paid for.**

## My example

### 1. Putting numbers behind Harbor Lane's words

The [risk register](../risk-register) scores every risk 1 to 5 for likelihood and impact, but until now those words had no numbers behind them. "Likely" could mean once a month to one person and once a decade to another. So I wrote them down:

**Likelihood (how often)**

| Score | Word | What it means in numbers |
|---|---|---|
| 1 | Rare | Less than once every 20 years |
| 2 | Unlikely | Once every 10–20 years |
| 3 | Possible | Once every 2–10 years |
| 4 | Likely | About once a year (once every 1–2 years) |
| 5 | Almost certain | More than once a year |

**Impact (what one event costs the clinic)**

| Score | Word | What it means in numbers |
|---|---|---|
| 1 | Minor | Under $1,000 |
| 2 | Moderate | $1,000–$5,000 |
| 3 | Significant | $5,000–$20,000 |
| 4 | Major | $20,000–$50,000 |
| 5 | Severe | Over $50,000, or harm to an animal |

When a cost is a range, I score it on the most likely amount.

### 2. Harbor Lane's matrix

Likelihood goes across, impact goes up. Each box shows the color and which register risks sit there.

| Impact ↓ / Likelihood → | 1 Rare | 2 Unlikely | 3 Possible | 4 Likely | 5 Almost certain |
|---|---|---|---|---|---|
| **5 Severe** | 🟢 | 🟠 R-12 | 🔴 R-04, R-06, R-09, R-10, R-16 | 🔴 R-11 | 🔴 |
| **4 Major** | 🟢 | 🟠 | 🟠 R-01, R-05, R-07, R-13, R-14 | 🔴 R-02 | 🔴 |
| **3 Significant** | 🟢 | 🟢 | 🟠 R-03, R-08, R-15, R-18 | 🟠 | 🔴 |
| **2 Moderate** | 🟢 | 🟢 | 🟢 | 🟠 | 🟠 R-17 |
| **1 Minor** | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 |

🔴 High (15 and above) · 🟠 Medium (8 to 14) · 🟢 Low (below 8)

*This picture covers R-01 to R-18, the risks on the register when I drew it. Later ones are in the [risk register](../risk-register).*

**Correction, December 29, 2026:** R-06, R-09, R-11, R-12 and R-16 all describe harm to an animal, which my own scale counts as impact 5, but I had scored R-09 as 3 and the others as 4. I raised all five to 5. R-06, R-09 and R-16 moved from Medium to High.

**Checking it's monotonic:** I read along every row (left to right) and up every column (bottom to top). The color never gets calmer as you move toward more likely or more severe. ✅ The rule holds.

**What the picture does well:** in one glance, the practice owner can see that seven risks are red (R-02, R-04, R-06, R-09, R-10, R-11, R-16) and the rest are orange. That's the shortlist for the next meeting.

### 3. Where the colors would mislead (two reds aren't equal)

**Same box, very different cost.** R-04 (ransomware on Microsoft 365 files) and R-10 (stolen login on the booking site's admin panel) sit in the **exact same red box**: Possible × Severe. They look equal. But using the yearly cost from [05.1](1-annualised-loss-expectancy.md):

| | Box | One event (SLE) | How often (ARO) | Average yearly cost (ALE) |
|---|---|---|---|---|
| R-04 Ransomware | 3 × 5, 🔴 | $60,000 | Once every 5 years (0.2) | **$12,000** |
| R-10 Booking admin login | 3 × 5, 🔴 | $150,000 | Once every 5 years (0.2) | **$30,000** |

Same color, same box, but R-10 costs the clinic **two and a half times** as much in an average year.

**Different colors, about the same cost.** R-17 (email sent to the wrong owner) is only 🟠 Medium (5 × 2 = 10), while R-04 is 🔴 High (3 × 5 = 15). The scores make R-04 look "50% worse". But R-17's ALE is **$9,000 a year** and R-04's is **$12,000**. They're close. The 10 and the 15 were never real amounts; they were just a way of sorting risks into colors.

## How I applied it

1. I **defined the scales** with real numbers (how often, and how many dollars) and added them to the top of the [risk register](../risk-register), so "likely" means the same thing to everyone who reads it.
2. I drew Harbor Lane's **5 × 5 matrix** with every register risk in its box, and **checked it's monotonic**.
3. I used it to **pick what gets discussed** (the seven red risks first), and used **ALE** to compare risks for funding, which showed R-10 costs more than R-04 even though they share a box.
4. I added a note to the register: the score (likelihood × impact) is **only for sorting into a color**. It isn't a measure of how much one risk is worse than another.

## Common mistake

**Ranking risks by their score.** "16 beats 15, so fund R-02 first" treats labels like real numbers. Use the matrix to make the shortlist, then compare the real dollar estimates.

**Words with no numbers.** If "likely" isn't written down as "about once a year", two people can score the same risk differently and both think they're right.

**A matrix that isn't monotonic.** Some matrices are drawn by hand and accidentally make a more likely risk a calmer color. Always check the rows and columns.

**Thinking two reds are equal.** A box is where the conversation **starts**, not where it ends.
