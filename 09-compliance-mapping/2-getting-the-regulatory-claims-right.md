# 09.2 – Getting the regulatory claims right

[← Back to Module 09](README.md)

*Facts checked on January 2, 2027. These rules are still changing, so check the sources at the bottom before reusing anything here. This is a study note, not legal advice.*

## What I learned

An everyday picture is the **telephone game**. Someone says "the movie starts at 7:15". A few people later it's "around 7:30", then "8". Nobody lied, but whoever shows up at 8 misses the start.

Claims about the law travel the same way: from the law, to a news article, to a slide, to a meeting. The fix is to **go back to the first person in the line**, which is the law itself, and check that it's the **latest version**.

### Three claims, stated carefully

**1. The EU AI Act sorts AI by how much harm it could do.**

| Level | What it means |
|---|---|
| **Prohibited** | Not allowed at all |
| **High-risk** | Allowed, with strict duties such as testing, records and human oversight |
| **Lighter duties** | Mostly being open about it, like telling people they're talking to a chatbot |

The **fines are in levels too**. These are the maximums, not the usual amounts:

| For | Maximum fine (the higher of the two) |
|---|---|
| Prohibited uses | €35 million or **7%** of worldwide yearly turnover |
| Breaking most other duties | €15 million or 3% |
| Giving authorities wrong or misleading information | €7.5 million or 1% |

For **small and medium-sized companies** it's the **lower** of the two, which many summaries leave out.

**2. The GDPR already covers some automated decisions.** It has applied since May 2018. Under **Article 22**, a person has the right not to be subject to a decision made **only** by a machine, if it has a legal effect on them or affects them in a similarly serious way. There are exceptions: a contract that needs it, a law that allows it, or the person's clear consent. So it isn't a ban on all automated decisions.

**3. The US SEC has no separate rule just for AI disclosure.** The ordinary rules still apply: public companies have to be accurate about things that matter to investors. Exaggerating what their AI can do ("AI washing") has led to enforcement.

### Two figures that went out of date

| What people still repeat | What's true now | What happened |
|---|---|---|
| "The top fine is 6%" | **7%** | 6% (or €30 million) was in the **2021 draft**. The final law changed it |
| "High-risk duties start in August 2026" | **December 2, 2027** for stand-alone high-risk systems, and **August 2, 2028** for AI built into regulated products | A 2026 law (Regulation 2026/1744) moved the dates |

The second one is the sneaky kind. It was **correct** when people wrote it down, and then the law moved.

**In short:**

> Name the law and the article, give the exact figure, and say the date I checked it. If all I have is somebody's summary, I don't have the answer yet.

## My example

The practice owner of [Harbor Lane Pet Clinic](../00-company) comes back from a trade show with a vendor's flyer and wants to put these lines in a note to investors. *(The flyer is made up.)*

| The flyer says | What's wrong | What I'd write instead |
|---|---|---|
| "The EU can fine you 6% for using AI" | Old draft figure. It also leaves out that the top fine is only for **prohibited** uses | "The EU AI Act's top fine is €35 million or 7% of worldwide turnover, for prohibited uses. We operate only in the US, so we don't expect it to apply. Our lawyer should confirm" |
| "GDPR bans AI from making decisions" | It's a right with exceptions, about decisions on **people** made **only** by a machine | "GDPR Article 22 limits some fully automated decisions about people. Our X-ray assistant reads pet X-rays, and a vet makes the final call" |
| "The SEC has a new AI rule" | There's no separate AI disclosure rule | "We know of no separate SEC rule on AI disclosure. Whatever we tell investors about our AI still has to be accurate" |
| "Our X-ray AI never misses a fracture" | Not a law, but the **most dangerous line on the flyer**. Nobody at the clinic has measured it | Leave it out until there's a tested result |

The last row matters most. The EU rules probably don't reach a three-clinic business in one US city, but an untrue claim to investors could cause trouble anywhere.

## How I applied it

1. I made a **four-question check** for any legal claim before it goes in a report:

   | Question | Example |
   |---|---|
   | Which law and which article? | EU AI Act, Article 99 |
   | Is it the final, current version? | Yes, including the 2026 changes |
   | Does it apply to **us**? | Probably not. Ask the lawyer |
   | When did I check, and where? | January 2, 2027, on the official site |

2. I used it on **this page**. Every figure above was checked against the sources below, and the date is at the top so a reader knows how old it is.

3. I noted **one thing to watch**: the EU is also discussing changes to GDPR Article 22. In December 2026 that was still a **proposal**, so I describe the law as it stands and don't write about the change as if it had happened.

4. I checked the [risk register](../risk-register) and **didn't add a new risk**. The rules that clearly touch the clinic are the card-payment rules, controlled-drug logs and the state veterinary board, and lines like R-05, R-20 and R-24 already deal with what it can prove there. A wrong figure in a report is fixed by the four-question check.

## Common mistake

**Quoting a summary of a summary.** One wrong number makes a reader doubt everything else in the report.

**Using a draft as if it were the law.** Drafts are easy to find and often look official.

**Quoting the biggest fine as if it's for everything.** The 7% is only for prohibited uses.

**Forgetting to ask "does this apply to us?"** A claim can be perfectly accurate and still have nothing to do with the clinic.

## Sources

- [EU AI Act, Article 99 (fines)](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99), European Commission
- [Regulation (EU) 2026/1744 (new dates)](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ%3AL_202601744), Official Journal of the EU
- [The 2021 draft's 6% figure](https://www.mofo.com/resources/insights/210421-high-risk-ai-systems), Morrison Foerster
- [GDPR Article 22](https://legislation.gov.uk/eur/2016/679/article/22/adopted), text as adopted
- [Proposed GDPR changes, December 2026](https://www.insideglobaltech.com/2026/12/17/the-eu-digital-omnibus-key-issues-to-watch-in-2027/), Inside Global Tech
- [The SEC and AI disclosures, November 2026](https://www.clearygottlieb.com/news-and-insights/publication-listing/the-sec-and-ai-disclosures-potential-enforcement-on-the-horizon), Cleary Gottlieb
- [SEC AI disclosure guide, 2026](https://www.finrep.ai/blog/sec-ai-disclosure-requirements-for-the-10-k-2026-practitioner-guide), FinRep (states that there's no dedicated rule)
