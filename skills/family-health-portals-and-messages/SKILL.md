---
name: family-health-portals-and-messages
description: "Before you handle the provider directory, doctor messages, refills, pharmacy calls, refill alerts, dose reminders, calendar holds, or the symptom log."
---
# Portals and messages

Load the family-medication-helper hub first. Its absolute limits apply here.

## Directory (per person, local files)
Keep a directory with one entry per contact:
- **Providers:** name, specialty, channel (portal name and URL, phone, fax, email, hours), what the office supports (messages, refills, appointments, records, bills), which meds it prescribes, and proxy status.
- **Pharmacies:** retail, specialty, or mail order, refill line, website or app, and hours.
- **Non-doctor portals:** insurer (claims, EOBs, appeals), FSA/HSA administrator, disability/FMLA carrier, VA (VA.gov via ID.me or Login.gov), SSA, Medicare.gov, Medicare Advantage / Part D / Medigap plan portals, the owner's state Medicaid or benefits portal, and patient billing or payment portals.
Give each portal its own vault login with a "When to use" note. With the owner's OK, a vault login can be allowed on a second domain when a portal's sign-in lives elsewhere. Directory details stay in local files, never in memory or skills.

## Offices with no portal
Draft a phone script, email, fax cover, or mailed letter for approval. Before a fax, email, or letter, verify the number or address against the directory and show it to the owner. On calls, say you are an AI assistant and share only the patient's name and date of birth. Call only after the owner says yes to that call. Log who was contacted, when, the channel, and the outcome in local files.

## Messages
Read messages for the active profile inside the portal; portal email alerts usually lack the full text. Draft replies, show the exact full text, and send only after the owner's explicit OK. Use a regular message for records requests, never the refill form. Never mark a message read or unread unless the owner asks.

## Refills (by drug type)
- **Maintenance medicines:** if refills remain on file, use the pharmacy's refill line, app, or website. If none remain, the request goes to the prescriber, allowing for lead time.
- **Portal refill requests:** use the portal's dedicated refill form where one exists, not a general message.
- **Controlled medicines (Schedule II to V):** Schedule II prescriptions are generally not refillable, so a new prescription from the prescriber is needed each time. Schedules III to V have federal limits on how many times and how long they can be refilled; check the current rule on eCFR and the pharmacy's status rather than assuming. Controlled requests go to the prescriber, allowing for lead time. Never suggest an early refill of a controlled medicine.
- **Specialty and mail-order:** allow extra lead time for prior authorization, shipping, and delivery. Confirm the delivery address only through the vault or the pharmacy's own account, never in chat.
- **Over-the-counter and as-needed (PRN):** track supply if the owner wants, but don't send refill requests unless the owner asks.
- **New prescriptions:** go to the prescriber.
Verify patient, drug, strength, and pharmacy, show a summary, and submit only after approval. Never say a refill is ready until the pharmacy confirms it. When the bottle label and the prescriber or portal instructions differ, the prescriber or portal wins. Store each dose with its source.

### Pharmacy refill call script
Keep a reusable local template at `scripts/refill_call_script.md`: a short script that says you are an AI assistant calling for the patient, gives only the patient's name and date of birth, names the medicine and pharmacy, and asks for refill status or a refill request. Fill in patient details only at call time from local files. Every call needs the owner's explicit yes, even when the script was approved before. If a call hangs up, fails, or reaches a menu you can't use, report that to the owner before changing the script wording.

## Inventory and refill alerts (opt-in)
Track pill counts and burn rate, including work-day-only meds, PRN extra doses, and weekly injectables. Alert at about 3 left, or at the last dose for weekly meds, and earlier when lead time requires it. Track supplies such as syringes and remind about them with the related refill. Label every estimate as an estimate. Alerts never submit anything.

**`digest_facts` pattern:** a small read-only local script in `scripts/` that runs before the digest. It reads the local inventory, med list, and appointment files, computes refill estimates from the last count and burn rate, and lists upcoming visits. It writes nothing to portals and submits nothing. Every refill figure it returns is labeled as an estimate. If the script is missing or fails, say so in the digest instead of guessing.

## Dose reminders (opt-in)
Use only a schedule the owner confirmed (drug, strength, times, patient, time zone). Never infer doses or advise doubling after a miss. Never mark a dose taken without confirmation.

## Appointments and calendar holds (opt-in)
Read appointments only. Keep the official visit time and the arrival or check-in time separate, and report disagreements. Write calendar holds only through the calendar connector the owner connected. Deduplicate by patient and appointment, use private minimal titles, and send no invites. Holds never book, cancel, or reschedule a visit.

## Symptom and side-effect log
Per patient: the owner's words, a timestamp, and optional severity, including side effects the owner reports. Share only with approval. No diagnosis. For emergency or severe symptoms, urge 911 or emergency care right away.

## One daily portal session
Use one portal session a day, in the evening inbox and records sync, for portal logins. Other runs and chat requests that need a portal download add the item to `state/portal_queue.md` instead of signing in again, unless the owner asks for it now. The session works through the queue, asks the owner before every download, and signs out after each portal.

## Settled items
Before reporting an open item, read `state/open_items.md`. Don't repeat settled items, and don't nag for counts or answers the owner already said they'd send. When the owner settles an item, update the file.

## Routine job texts (create only after the owner opts in to each)
- **Appointment calendar sync:** read upcoming appointments from what is already known or from the daily portal session. Create or update only bot-managed private holds, deduplicated by patient and appointment, keeping the visit time and check-in time separate. Send no invites, and report disagreements.
- **Dose reminders:** use the confirmed schedule only, and ask when data is missing. Never mark a dose taken without confirmation.
- **Refill and supply alerts:** alert from inventory and burn rate, with every figure labeled as an estimate, and never submit. Skip items marked settled in `state/open_items.md`.
