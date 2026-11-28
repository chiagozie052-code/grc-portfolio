# 02.2 – Finding the single point of failure

[← Back to Module 02](README.md)

## What I learned

A **single point of failure (SPOF)** is one part that, if it fails, takes the whole service down, no matter how many backups sit around it.

Picture three stairwells that all lead to one gate. Three stairwells feels safe, but if the gate is locked, none of them matter. The gate is the single point of failure.

**How to find one:** go through each part, imagine it's gone, and ask, "Can we still serve customers?" If the answer is no, that part is a SPOF.

Two things I need to remember:

- **Diagrams show what the designer intended, not what things really depend on.** The hidden layers underneath usually aren't drawn.
- **A backup only counts if it's been tested.** Someone has to have actually switched over to it, and it has to carry the full load on its own.

There are three kinds of SPOF people miss. My memory trick is **SHP**:

| Type | What it looks like |
|---|---|
| **S**hared infrastructure | Several "separate" systems all sit on one thing: one cloud zone, one power feed, one internet line. If it fails, they all fail together |
| **H**idden services | Things nobody draws on the diagram but everything needs: login/identity, DNS (the internet's address book), security certificates |
| **P**eople | One person is the only one who knows how to fix, deploy or restore something. If they're on vacation or leave, nobody can |

## My example

At a Harbor Lane clinic, the front desk has **three PCs and two card terminals**, so it looks like there's plenty of backup. But all five go through the **one $200 internet router**. That router is the gate.

| Type | Harbor Lane SPOF | What happens if it fails |
|---|---|---|
| **S**hared | One internet router and line at each clinic | All PCs, card terminals and PawTrack access at that site stop at once |
| **H**idden | Staff sign in to PawTrack with their Microsoft 365 account | If Microsoft 365 sign-in is down, or an admin account is locked out, nobody can open pet records, even though PawTrack itself is fine |
| **H**idden | The booking website's security certificate, renewed by hand by the web agency | If it expires, browsers show a "not secure" warning and owners can't book or pay deposits |
| **P**eople | The IT contractor is the only person who knows the admin passwords and how to restore files | If they're sick, on vacation or stop working with the clinic, nobody can recover from an outage |

## How I applied it

I did the "imagine it's gone" test on the Tier 1 assets from [part 1](1-what-makes-an-asset-critical.md) and wrote down a fix for each SPOF:

| SPOF | Fix | Type of fix |
|---|---|---|
| One internet router per clinic | Backup mobile (4G/5G) connection that kicks in automatically, tested every quarter | Add a second path, and test it |
| Microsoft 365 sign-in | Two "break-glass" emergency admin accounts kept in a safe, checked every 6 months | Backup way in |
| Booking site certificate | Ask the agency to switch on automatic renewal, plus a calendar reminder 30 days before expiry | Remove the manual step |
| IT contractor | Written runbook for restores and admin tasks, passwords kept in a shared password manager the owner can access | Spread the knowledge |

I added the two biggest ones to the [risk register](../risk-register) as **R-07** (the IT contractor) and **R-08** (the router).

## Common mistake

**Counting copies instead of following the dependencies.** "We have three PCs, so we're covered" is wrong if all three use the same router. Adding a fourth PC changes nothing. The fix is to follow each path all the way down and find the one thing they all share.
