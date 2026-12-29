# Harbor Lane Pet Clinic (fictional)

Harbor Lane Pet Clinic is the made-up company I use in every topic. Using one company means each new idea lands on the same people, data and systems, so the work reads like one real program instead of separate exercises.

## Snapshot

| Item | Detail |
|---|---|
| What they do | Veterinary care for cats and dogs: check-ups, vaccines, surgery, a small pet-food shop |
| Size | 3 clinics in one city, about 45 staff |
| Customers | About 12,000 pet owners on file |
| Revenue | About $6 million a year |
| Owner / leadership | Practice owner (a vet), an operations manager, a part-time finance lead |
| IT | No in-house IT team. One outside IT contractor, about 10 hours a week |

## The data they hold

| Data | Why it matters |
|---|---|
| Pet owner names, addresses, phone numbers, emails | Personal data. If leaked, owners can be scammed or phished, and the clinic may have to notify them |
| Pet medical records and controlled-drug logs | Needed for care. Controlled-drug logs are checked by regulators |
| Card payments at the front desk and online | Card data falls under PCI DSS (the card industry's security rules) |
| Staff records (pay, bank details, ID numbers) | Personal data of employees |

## The systems they use

| System | What it does | Who looks after it |
|---|---|---|
| **PawTrack** (cloud practice-management app) | Appointments, pet records, invoices, owner contact details | Vendor hosts it; staff sign in with their Microsoft 365 account |
| **Online booking website** | Owners book visits and pay deposits | Small web agency |
| **Card terminals + online payment provider** | Takes card payments | Payment provider |
| **Microsoft 365** | Email, Teams, file storage | IT contractor |
| **Front-desk PCs and staff laptops** (about 25) | Daily work at each clinic | IT contractor |
| **Clinic Wi-Fi** | Staff network plus a guest network in waiting rooms | IT contractor |
| **Payroll service** (cloud) | Pays staff | Finance lead |

## The AI they use

Because the course covers AI governance in every module, Harbor Lane uses two AI tools with very different stakes:

| AI system | What it does | Why it matters |
|---|---|---|
| **"Ask Harbor" chatbot** on the booking website | Answers owner questions (opening hours, prices, "should I bring my dog in?") using a vendor's AI model | Low-to-medium stakes, but it talks to the public and could give bad advice or leak details typed into it |
| **X-ray reading assistant** (bought from a vendor) | Flags possible fractures and problems on pet X-rays for the vet to check | High stakes: it sits in a medical decision, so a wrong answer can hurt an animal |

## How the clinic works day to day

- Front-desk staff share a login on some PCs because shifts change fast.
- Vets look up records on laptops they sometimes take home.
- The IT contractor sets up new staff and is *supposed* to remove leavers.
- Backups of PawTrack are handled by the vendor, once a night at 1 a.m. Files in Microsoft 365 have no separate backup.
- Nobody formally approved the two AI tools; the owner signed up after a sales demo.
- Nobody owns "security" as a job. The operations manager is the closest thing.

These details are on purpose: they give each topic something real to find.
