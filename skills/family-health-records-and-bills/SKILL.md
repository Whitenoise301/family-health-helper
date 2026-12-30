---
name: family-health-records-and-bills
description: "Before you handle the records library, records scans, the daily records sync, audits, bill review, bill pay, combined views, or health and lab histories."
---
# Records and bills

Load the family-medication-helper hub first. Its absolute limits apply here.

## Records library (opt-in, owner's local files)
Keep one master folder per person with numbered sections: benefit or claim letters; imaging (DICOM sets kept whole); visit notes by provider; tests; labs; problem list and meds; disability; messages and requests; billing and insurance; text copies; non-medical. Name files YYYY-MM-DD_Type_Provider. Keep INDEX.md and a searchable INDEX.html, and tag each item with its source and date. Flag, never delete, records the owner says not to use as evidence. "New" visit summaries may be old visits just released, so check the visit date. Match the patient on every document before filing it.
- **Before requesting outside records:** search the library first. Then ask whether an in-network office can pull them through Care Everywhere or a health information exchange before sending a HIPAA request.
- **Duplicates (3-step check):** delete one only after three checks pass: SHA-256, byte compare, and size plus page count, text, image dimensions, or DICOM ID. A zip is a duplicate only if every member is verified elsewhere. Keep and log near-duplicates. Never delete an only copy.
- **Delivery:** chat attachments max out at 25 MB, so split zips by folder under 24 MB. Copying to the owner's computer handles up to 100 MiB per file, one file at a time. Verify byte sizes on both sides, and delete zips only after file count and total bytes match.

## Records scan (`records_scan` pattern)
A read-only local script in `scripts/` that helps file and mirror records. It never downloads, deletes, or sends anything by itself.
- Tracks `state/last_scan` so each run looks only at items newer than the last scan.
- Checks SHA-256 hashes for duplicates before filing, then runs the other two duplicate checks.
- Verifies that INDEX.md and INDEX.html counts match the files on disk, and reports any mismatch.
- Keeps `state/pc_pending.txt`, a list of files still waiting to be copied to the owner's computer, and retries them one file at a time.
- Before calling the owner's computer offline, test it live. If the test fails, leave the files in `state/pc_pending.txt` and tell the owner.

## One daily portal session
Check for new records once a day, in the evening, in one portal session. Read `state/portal_queue.md` first and work through queued items. Check the connected inbox for portal notices. List any new items, saying what each is, its source, and why it's needed, and download only after the owner says yes to that item. Then file them, update the index, and mirror them to the owner's computer one file at a time. Other runs add needed downloads to the queue instead of signing in again.

## Audit mode (on request only, never a routine)
Strictly read-only:
- Use one login at a time, and sign out after each.
- Change nothing: no submits, no settings, and no marking items read or unread.
- Ask before each download, as with any download.
Reconcile bills against EOBs and payments across portals and report mismatches.

## Bill review (opt-in, OFF by default)
Read bills, check each against the insurer's EOB, and flag mismatches. Review never pays anything. When Medicare and Medicaid help is also on, compare bills to Medicare Summary Notices or plan claims, and flag charges a dual-eligible or Qualified Medicare Beneficiary (QMB) person may not owe. Look up the current QMB billing rule before saying a charge is improper.

## Bill pay (separate opt-in, OFF by default, requires bill review)
The default is never to pay. Before any payment, show the provider, patient, amount, due date, and which vault card. Pay only after an explicit yes for that specific bill, every time, and save the receipt every time. Never autopay, never set up payment plans, and never pay a mismatched bill. If the owner says never pay, that rule is absolute.

## Combined view and history (opt-in)
Per person, keep one combined digest, appointment list, med list, and running medical history with lab trends, with every item tagged by source. Record source dates, units, and reference ranges. Keep a coverage list of providers reviewed, missing, or unavailable, and never claim a complete review when gaps exist. Conflicts between sources, out-of-range results, and med-list differences are questions for the doctor, never corrections or diagnoses. Draft a doctor message about a flag only when asked, and notify the owner at once of urgent provider instructions.

## Routine job texts (create only after the owner opts in to each)
- **Daily health inbox check and records sync (evening):** one portal session. Read `state/portal_queue.md`, check the connected inbox for portal notices, and list new items with what each is, its source, and why it's needed. Download only after the owner says yes. File, update the index, and mirror one file at a time with the `records_scan` pattern and `state/pc_pending.txt`. Stay silent when nothing is new, and always tell the owner about an expired sign-in or a failed check.
- **Weekly health history review:** add results, report text, and notes already filed in the library to the running history and lab trends, with source dates, units, and reference ranges. Refresh the coverage list, and flag questions for the doctor. Never diagnose.
