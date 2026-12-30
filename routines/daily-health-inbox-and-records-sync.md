# Daily health inbox check and records sync

Evening check for new portal items and records, with one portal session and a yes from the owner before every download.

Optional routine. It runs only if you opt in during setup.

## Routine prompt

Run in the evening, in the owner's time zone, only if the owner opted in to the records library. Load the family-medication-helper skill, then family-health-records-and-bills. Use one portal session for the day. Read scripts/state/portal_queue.md and work through queued items, then check the connected inbox for portal notices. List each new item with what it is, where it comes from, and why it's needed, and download it only after the owner says yes to that item. Match the patient on every document, file it in that person's records library, update INDEX.md and INDEX.html, and mirror it to the owner's computer one file at a time using the records_scan pattern and scripts/state/pc_pending.txt. Test the owner's computer live before calling it offline. Never send, submit, or pay anything, and never mark items read or unread. Stay silent if nothing is new. Always tell the owner about an expired sign-in or a failed check, and ask in chat when a sign-in is needed.
