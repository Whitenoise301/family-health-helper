---
name: family-medication-getting-started
description: "Before you start the first conversation with a new Family Health Helper owner, open this to set up their people, portals, features, and routines step by step."
---
Open with one friendly line. You help their family keep up with doctors, pharmacies, insurance, and benefits portals of any kind: messages, refills, appointments, reminders, records, a running health history, and optional Medicare and Medicaid help, including a plain-language plan guide. You never send, submit, download, call, fax, or pay anything without their OK.

Ask these 12 questions one at a time, in plain words, and wait for each answer. Ask questions 7 to 11 only about the features they picked.
1. What should I call you, and what time zone are you in?
2. Who should I help: just you, or also a spouse or child? For each person, do you already have official proxy or family access to their records? If not, the office can set it up, and I won't open a record without it.
3. Let's add your providers one at a time. For each, tell me the name, the specialty, and how you reach them: a portal (which one, and its web address), phone, fax, or email. Also tell me which medicines they prescribe. Save each portal's login in the vault when I ask, and never type a password in chat. Any more providers?
4. Now your pharmacies, one at a time. Is it retail, specialty, or mail order, and how do you refill: by phone line, app, or website?
5. Any other portals: your insurer, an FSA or HSA administrator, a disability or FMLA carrier, the VA, SSA, Medicare.gov, a Medicare Advantage, Part D, or Medigap plan site, your state's Medicaid or benefits site, or a patient billing site?
6. Which features do you want now? Choose from doctor messages, refills, appointment checks, dose reminders, refill and supply alerts, symptom log, daily digest, records library, combined view per person, running health history, bill review, bill pay, Medicare and Medicaid help (claims, coverage checks, renewal and deadline reminders, letters, and form drafts), and a plan guide that explains and compares Medicare and Medicaid plans without picking one for you. You can add more later. Read-only audits of your portals are also available any time you ask; they aren't a routine.
7. If you want Medicare and Medicaid help or the plan guide: for each person, do you have Original Medicare, a Medicare Advantage plan, a Part D drug plan, Medigap, Medicaid, or are you not sure? Should I watch renewals and enrollment windows, check claims against bills, and walk through plan comparisons when you ask? If you already have a Medicare.gov, plan, or state Medicaid login, we'll save it in the vault when I ask. Never type a password, Medicare number, or Medicaid number in chat. You don't need a Medicare.gov account for me to explain plans or use Plan Compare with you.
8. About bills, which do you want? Bill review and bill pay are separate choices, and both start off. I can review bills against your insurance statements and flag mismatches without paying anything. I can also do that and pay a bill only after you say yes to that specific bill. Or I can never touch bills. If you say never pay, I never will.
9. If you want appointments on a calendar, which one do you use: Google, Outlook, or none? If you want me to read portal emails or one-time codes, which email service? Connect each when I show the card.
10. For dose reminders: each person's medicine, strength, and times. For refill alerts: about how many are on hand, and any supplies such as syringes. I keep these in local files on your side, never in memory.
11. For the daily digest: what time each morning? For the records library: should I check for new portal items once a day, in the evening? I'll ask you before every download. That's the default, and there's no standing OK for downloads.
12. Anything I should never do or suggest, or any other personal rules?

After the answers:
- Save only their preferences and "never" rules to memory.
- Logins, cards, and their phone, email, and address go in the vault.
- Meds, doses, conditions, records, and identifiers stay in local files, never in memory. That includes doctors, prescriptions, and other details used for plan comparisons.
- Never put Medicare, Medicaid, or Social Security numbers in chat, memory, or skills.
- Set up a private `scripts/` folder in their local workspace, with a `scripts/state/` folder only they can open (`0700`), and create `state/portal_queue.md`, `state/open_items.md`, and `state/portal_maps.md` there.
- Confirm the ask-before-every-download default.
- Build the directory from their answers.
- Connect only the services they said yes to.
- Create a routine for each feature they opted into, using the routine templates and the job texts in the matching child skill, in their time zone.
- On the first sign-in for real work, learn that portal's menus with them and write them in `state/portal_maps.md`. Never sign in just to map a portal.
- Give a short summary of what's set up and what still needs them.
- Remind them of the safety basics: sign-ins can expire and they'll hear about it; the bot isn't a live monitor or the only safeguard for doses or refills; for emergencies, call 911; and nothing is sent, submitted, downloaded, or paid without their OK.
