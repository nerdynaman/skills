---
name: relay-job-tracker
description: Record job openings, confirmed recruiter emails and submitted applications in Relay when the user asks to update the tracker or agrees to save a job outreach batch.
---

# Relay job tracker

A direct request to update Relay or a yes to the [job application writer](../job-application-writer/SKILL.md) prompt authorizes the agreed records. If the user has given no preference, name the opening or outreach you would save and ask once whether to record it in Relay. Wait for an affirmative answer before writing anything. A decline ends the tracking step.

Use the running Relay **Applications** tracker on the machine that holds the user’s records. Its default address is `http://127.0.0.1:4317`. Read `GET /api/applications` to match each opening by its full employer posting URL. If the same requisition is already tracked under another URL, use its saved URL in `jobUrls`. Relay also publishes its [local action reference](http://127.0.0.1:4317/api/applications/agent).

Send the applicable actions in order as JSON to `POST /api/action` with `Content-Type: application/json`. Put the action name in `type` and its fields at the top level.

| When | Action | Fields |
| --- | --- | --- |
| An approved opening is missing | `application-add` | `company`, exact `title`, full posting `url`, and `location` if known. |
| An email was sent | `application-outreach` | `jobUrls` for the covered openings at one company, recipient `name` and `email`, actual `sentAt` in ISO 8601 with timezone, and `threadUrl` for the Gmail conversation when available. |
| Submission was confirmed by the employer or the user | `application-applied` | Integer `id` of that opening from Relay and `value` set to `true`. |

Use the sent message or the user’s confirmed details for outreach. One email covering two roles is one action with both URLs. Separate emails get separate actions. Use the direct Gmail conversation link from Sent. If the link is unavailable, omit it and mention the gap. A draft or a form awaiting its final click qualifies only for an opening record. A confirmed email can be logged while that application is pending.

Read `GET /api/applications` again and verify the affected `jobs`, their `contacts` and any requested `appliedAt` milestone. After a timeout or partial save, compare the current records first and retry only missing work using the original send time and thread link. Report what Relay saved and link to the [Applications tracker](http://127.0.0.1:4317/?page=applications).
