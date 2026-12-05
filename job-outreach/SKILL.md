---
name: job-outreach
description: Automatically use this skill when the user asks to draft, revise or send job outreach emails to named hiring contacts, including cold emails and follow-ups about an existing shortlist. Prepare individual Gmail messages with tailored résumé evidence and full posting URLs.
---

# Job outreach

Use the supplied shortlist and confirmed contacts. Build one draft per person using their designated email address. Put multiple roles for that person at the same company in one draft. Give different contacts separate emails, even when they cover the same roles. Each draft has exactly one To address and empty Cc and Bcc fields.

## Prepare the batch

1. Match each contact to the company and intended roles. Use the exact public role titles and full official posting URLs. Recover missing URLs from the shortlist or employer's job board. Flag any unresolved recipient or posting and continue with the complete entries.
2. Before writing or revising a draft, read the [cold email examples](references/cold-emails.md). Choose the closest one for tone and structure. In plain first-person language, name the opening and a specific piece of the team’s work that interests Naman. Use “I’m an MTS on the Platform Engineering team at Oracle Cloud Infrastructure.” Pick a relevant detail he has confirmed about data platforms, infrastructure, low-latency systems, identity and access management, or production AI agents. Use the current recipient and posting, Naman’s résumé and his latest corrections. Keep any mention of application status factual.
3. For the subject, use “Application for [Role] ([Job ID]) | Naman Aggarwal, Oracle Cloud” when there is a readable requisition ID. If the only identifier is a UUID, use “Application for [Role] | Naman Aggarwal, Oracle Cloud.” For multiple roles, name them concisely in the subject and give each exact title and full, clickable URL on its own line in the body. Include the full URL for single-role emails too. A UUID belongs only inside its URL.
4. Ask for something the recipient can answer, such as a short call, a referral or the right person to contact. Ask about sponsorship when Naman needs it and the posting leaves it unclear. Mention the attached résumé and sign as Naman Aggarwal. When the user asks for wording review first, show the actual draft and wait for approval.

## Draft and send

1. Use the requested account and browser, defaulting to Naman's signed-in personal Gmail in Safari. Prepare the whole batch before sending. In Safari, open the compose tabs in a batch, then populate one draft per tab using the active browser controls.
2. Attach the approved PDF as `resume.pdf`. In Safari's native file picker, use Go to Folder (Command-Shift-G) for the local path. Wait for the path field, set its value, and choose Upload after the picker shows the intended file.
3. Before sending any email, verify every prepared draft has one correct address, the correct greeting, the assigned roles and full URLs, and a finished PDF attachment. For a drafts-only request, leave the drafts saved in Gmail. An explicit send request for the batch authorizes sending the verified drafts.
4. Check for Gmail's “Message sent” or find the exact message in Sent before counting it. Look in Sent before retrying an ambiguous click to avoid duplicates. Report confirmed sends, unsent drafts, and unresolved entries.
5. Unless the user already gave a Relay preference for this batch, ask once after delivery, “Should I log the email to [name] about [role] at [company] in Relay?” Group multiple confirmed sends in one question. For drafts only, offer to save just the openings. If a draft is awaiting approval to send, defer the Relay question until delivery. After a yes or a direct request to update Relay, follow the [Relay job tracker](../relay-job-tracker/SKILL.md) for the agreed records.
