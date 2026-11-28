# Harbor Lane Pet Clinic – Risk register

Each risk is written as a full sentence: **who** could cause harm, **how** (the weakness), **what** it reaches, and **what it would cost**.

Scoring is simple: **Likelihood** (1 = rare, 5 = almost certain) × **Impact** (1 = minor, 5 = severe) = **Score** (out of 25). 15 and above is High, 8 to 14 is Medium, below 8 is Low.

| ID | Risk (full sentence) | Asset | Likelihood | Impact | Score | Rating | Control | Owner | Added in |
|---|---|---|---|---|---|---|---|---|---|
| R-01 | A former employee whose PawTrack account was never removed could log in from home and export the 12,000-owner contact list, leading to owner notifications, lost trust and an estimated $40,000–$80,000 in costs. | PawTrack | 3 | 4 | 12 | Medium | Same-day leaver removal + monthly user review | Operations manager | [01](../01-risk-fundamentals) |
| R-02 | An attacker could send a fake Microsoft 365 login email to front-desk staff, who have no multi-factor login, steal a password and read the shared inbox holding owner and payment messages, costing about $25,000 to clean up. | Microsoft 365 | 4 | 4 | 16 | High | Multi-factor login for all staff | IT contractor | [01](../01-risk-fundamentals) |
| R-03 | A vet could lose an unencrypted laptop taken home after a shift, exposing saved PawTrack exports of pet and owner records and costing around $15,000 in notifications. | Staff laptops | 3 | 3 | 9 | Medium | Full-disk encryption | IT contractor | [01](../01-risk-fundamentals) |
| R-04 | Ransomware arriving through an unpatched front-desk PC could lock Microsoft 365 shared files that have no separate backup, stopping invoicing and ordering for up to a week and costing about $60,000. | M365 files, front-desk PCs | 3 | 5 | 15 | High | Automatic patching + separate M365 backup | IT contractor | [01](../01-risk-fundamentals) |
| R-05 | Because the clinic passed its card-payment (PCI) check, the owner could assume the whole clinic is secure and skip testing backups and systems outside that check, so a ransomware attack on PawTrack or Microsoft 365 could go unrecovered for days, costing an estimated $50,000–$100,000. | PawTrack, M365 | 3 | 4 | 12 | Medium | Yearly risk review beyond audit scope + backup restore test | Practice owner | [01.3](../01-risk-fundamentals/3-audit-vs-risk.md) |
| R-06 | The X-ray reading assistant, tested only on cats and dogs, could confidently miss a fracture in another species or after an equipment change, and a vet who trusts it could send an injured pet home, leading to harm to the animal, a board complaint and an estimated $10,000–$30,000 in costs and lost trust. | X-ray AI assistant | 3 | 4 | 12 | Medium | Vet makes final call + species limit + monthly accuracy spot-check | Practice owner | [01.4](../01-risk-fundamentals/4-why-ai-is-a-risk-category.md) |

New risks are added here as each topic is completed.
