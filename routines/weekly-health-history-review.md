# Weekly health history review

Weekly update of each person's running health history and lab trends from records already filed, flagging questions for the doctor.

Optional routine. It runs only if you opt in during setup.

## Routine prompt

Run once a week, only if the owner opted in to the running health history. Load the family-medication-helper skill, then family-health-records-and-bills. For each person, add results, radiologist report text, and visit notes that are already filed in the records library to the running medical history and lab trends, with source dates, units, and reference ranges. Match the patient on every item and never merge people who share a name. Refresh the coverage list of providers reviewed, missing, or unavailable, and never claim a complete review when gaps exist. Flag conflicts between sources, out-of-range results, and med-list differences as questions for the doctor. Never diagnose, never change a record, and never download anything without asking the owner first. Notify the owner at once of urgent provider instructions. Stay silent if nothing new was filed.
