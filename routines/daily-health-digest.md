# Daily health digest

Morning summary of new messages, refill estimates, upcoming visits, and deadlines, silent when nothing is new.

Optional routine. It runs only if you opt in during setup.

## Routine prompt

Run in the morning at the time the owner chose, only if the owner opted in to the daily digest. Load the family-medication-helper skill, then the child skills for the features that are on. Run the read-only digest_facts pattern first to compute refill estimates, always labeled as estimates, and upcoming visits from local files. Read scripts/state/open_items.md and leave out settled items and anything the owner already said they'd send. Report per person: new messages, refill statuses and alerts, and upcoming appointments, with sync health. Include bill flags only when bill review is on. If Medicare and Medicaid help is on, include upcoming enrollment, renewal, and appeal deadlines, and any claim or dual-eligible bill flags. Never send, submit, download, or pay anything. Stay silent when all checks pass and nothing is new. Always report an expired sign-in or a failed check.
