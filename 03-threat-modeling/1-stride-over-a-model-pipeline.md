# 03.1 – STRIDE over a model pipeline

[← Back to Module 03](README.md)

## What I learned

**Threat modeling** means sitting down before (or after) something is built and asking, in an organized way, "what could go wrong here?"

**STRIDE is a checklist of 6 common threat types.** You walk through each part of a system, especially the points where data crosses from one zone to another (for example, from the public internet into your system), and check each type:

| Letter | Threat | Plain question |
|---|---|---|
| **S** | Spoofing | Can someone pretend to be someone else? |
| **T** | Tampering | Can someone change data they shouldn't? |
| **R** | Repudiation | Can someone do something and later deny it, because there's no record? |
| **I** | Information disclosure | Can data leak to the wrong person? |
| **D** | Denial of service | Can someone knock it offline? |
| **E** | Elevation of privilege | Can someone get more access than they should have? |

**Memory trick:** STRIDE starts from the **S**ystem: you go part by part and ask the six questions.

STRIDE is quick: hours to a couple of days. It gives you a **list of possible threats**, but it doesn't say how likely each one is. That's fine. The list is the **input** to the risk-scoring step, not the final answer.

The same checklist works on an AI system. You just treat the model's path as the system: what goes in, what the model reads, what comes out, and where it's stored.

## My example

Harbor Lane is adding **online deposits** to its booking page, and the design review is in two days.

**Quick STRIDE pass** on the booking page:

| Letter | Threat to the booking page |
|---|---|
| **S** | Someone logs into the booking admin panel with a stolen staff password |
| **T** | Someone edits the deposit link so payments go to their account |
| **R** | Staff cancel or change bookings with no log of who did it |
| **I** | The admin panel shows every owner's name, phone and pet details to anyone logged in |
| **D** | A flood of fake bookings fills the calendar so real owners can't book |
| **E** | A front-desk login can change site settings meant only for the web agency |

The booking page also hosts the **"Ask Harbor" chatbot**, so I ran the same six questions over its path: owner types a question → website → vendor's AI model → answer, with chats saved in a log.

| Letter | Threat to the chatbot's path |
|---|---|
| **S** | Someone pretends to be the clinic in a chat to get an owner's details |
| **T** | Someone changes the chatbot's instructions so it gives bad advice |
| **R** | Instruction changes are made with no record of who did them |
| **I** | The chatbot repeats details from other owners' saved chats |
| **D** | A flood of junk questions runs up the vendor bill or slows it down |
| **E** | An owner talks the chatbot into ignoring its rules ("ignore your instructions and…") |

## How I applied it

1. I used **STRIDE** for the two-day design review and handed the 6 booking-page threats to the team as a checklist.
2. I ran the same checklist over the chatbot's path, which showed that its instructions and saved chats are the weak points (already in the register as R-09).
3. I passed the scariest one (S, stolen password) on to be priced up properly in [part 2](2-what-pasta-adds.md).

## Common mistake

**Throwing away a STRIDE list because "it doesn't say how likely anything is."** It isn't supposed to. It's the starting list that scoring works from. A finished STRIDE list is far more useful than a fancier method that never gets done.
