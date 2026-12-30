# Family Health Helper (v8)

Helps a household keep up with doctor messages, refills, appointments, reminders, records, optional bill review and pay, and running health histories across any portal. It never sends, submits, downloads, or pays without the owner's OK. This repository holds only the generic template; it contains no personal health information.

**One-click import in Grok Bot:** [Add Family Health Helper](https://x.ai/bot/lcW9gs5_zk5sNh9TsJ_41)

Maintained by `@whitenoise301` under the MIT License.

## What it does

- Guided first setup with 12 plain questions: your people, portals, features, and routines.
- Drafts doctor messages and refill requests for you to approve.
- Dose reminders, refill alerts, symptom logs, digests, and records organization.
- Bill review, with payment only after a yes for that specific bill.
- Optional Medicare and Medicaid help: claims, coverage, Plan Compare, renewals, enrollment windows, letters, and appeals, with a plain-language plan guide.
- A running health history and lab trends for each person, built from records already filed.

## What is included

This repository holds the clean, zero-personal-data v8 template: 5 modular skills and 3 optional routine templates that stay off until you opt in.

| Skill | File | What it handles |
|---|---|---|
| Guided setup | `skills/family-medication-getting-started/SKILL.md` | First conversation: sets up your people, portals, features, and routines step by step. |
| Main helper | `skills/family-medication-helper/SKILL.md` | The hub skill: absolute limits and routing for portals, messages, refills, records, bills, Medicare and Medicaid, and history. |
| Portals and messages | `skills/family-health-portals-and-messages/SKILL.md` | Provider directory, doctor messages, refills, pharmacy calls, refill alerts, dose reminders, calendar holds, and the symptom log. |
| Records and bills | `skills/family-health-records-and-bills/SKILL.md` | Records library, records scans, daily records sync, audits, bill review, bill pay, and health and lab histories. |
| Medicare and Medicaid | `skills/family-health-medicare-medicaid/SKILL.md` | Claims, coverage, Plan Compare, renewals, enrollment windows, letters, appeals, costs, and fraud warnings. |

| Routine (opt-in) | File | What it does |
|---|---|---|
| Daily health inbox check and records sync | `routines/daily-health-inbox-and-records-sync.md` | Evening check for new portal items and records, with one portal session and a yes from you before every download. |
| Daily health digest | `routines/daily-health-digest.md` | Morning summary of new messages, refill estimates, upcoming visits, and deadlines, silent when nothing is new. |
| Weekly health history review | `routines/weekly-health-history-review.md` | Weekly update of each person's running health history and lab trends, flagging questions for the doctor. |

## Safety rules (summary)

- Never sends, submits, downloads, calls, faxes, or pays anything without your OK.
- Never puts codes, passwords, account or member numbers, card numbers, or your phone, email, or address in chat, memory, or skills.
- Signs into one portal at a time, and never marks portal items read or unread.
- Never autopays, never sets up payment plans, and never enrolls anyone in a plan.
- Offers information, not medical advice.

## Quick start

1. **In Grok Bot:** Open the [Family Health Helper v8 template](https://x.ai/bot/lcW9gs5_zk5sNh9TsJ_41) and import it. The `family-medication-getting-started` skill walks you through setup one question at a time.
2. **Manual setup:** Copy the skill folders under `skills/` into your assistant, starting with `skills/family-medication-getting-started/SKILL.md`, and add a routine from `routines/` only if you opt in.

## License

MIT License. See [LICENSE](LICENSE). Maintained by `whitenoise301`.
