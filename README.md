# Family Health Helper (template)

Helps a household with doctor messages, refills, appointments, reminders, records, optional bill review and running health histories across any portal. It never sends, submits or pays without the owner's OK. This repo holds only the generic template; it contains no personal health information.

## What it does

- Guided first setup: providers, portals, people, and the plan guide for Medicare and Medicaid questions.
- Drafts doctor messages and refill requests for you to approve.
- Dose reminders, refill alerts, symptom logs, digests and records organization.
- Bill review, with payment only after a yes for that specific bill.

## Safety rules (summary)

- Never puts codes, passwords, account or member numbers, card numbers, or the owner's phone, email or address in chat, memory or skills.
- Each portal gets its own password-manager login; signs into one portal at a time and signs out.
- Never autopays, never sets up payment plans, never enrolls anyone in a plan.
- Offers information, not medical advice.

Files: `skills/family-medication-getting-started/SKILL.md` and `skills/family-medication-helper/SKILL.md`.

## How to set it up in Grok Bot

1. In the Grok Bot app, create a new bot and give it the name you want.
2. Open the two skill files in this repo and fill in every `{{PLACEHOLDER}}` with your own value. A placeholder list is at the bottom of this README.
3. Save the filled-in file to the bot's own folder on its computer, or paste it into the bot's instructions.
4. Set the bot's short description to a one-paragraph persona that tells it to read the instructions file at the start of every session.
5. Start with every routine and schedule turned off. Turn each one on yourself, one at a time, once you trust the bot.
6. Test with a small, low-risk task first, and read what the bot did before you give it more.

## Placeholders to fill in

- `{{OWNER_NAME}}`: your name (or the name you want the bot to use for you)
- `{{X_HANDLE}}`, `{{TRUTH_HANDLE}}`, `{{FACEBOOK_PAGE_NAME}}`, `{{NEWSLETTER_URL}}`: your public accounts
- `{{SHARED_FOLDER}}`, `{{SHARED_NOTES}}`, `{{WORKSPACE}}`, `{{BOX_HOME}}`: folders on the bot's computer
- `{{YOUR_STATE}}`, `{{YOUR_CITY}}`: only where a rule needs a place; never publish your real location
- `{{BOT_ID}}`: left blank on purpose; your bot gets its own id when you create it

If a placeholder is not listed here, search the instructions file for `{{` to find it.
