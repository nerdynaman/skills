---
name: job-application-writer
description: Automatically use when the user asks to write or revise a job application answer, role description or recruiter message, or to draft, send or follow up on a job outreach email.
---

# Job application writer

## Find the product details and evidence

At the start of the task, use a research subagent to fetch the roles and job descriptions, read the online resume, and research the product. Give it the role links or supplied descriptions and only the context it needs. Keep browsing, extraction and intermediate workings in the subagent. Ask it to return only final findings with source URLs, relevant resume evidence, job-description keywords matched to that evidence, suggested message angles and material gaps. Use that concise result in the main session to discuss the format and write the draft.

Give the subagent these instructions.

1. Read all pages of the [online resume](https://nerdynaman.github.io/uploads/resume.pdf). Read the full employer posting or supplied job description. Identify its key technologies, responsibilities and role terms, and match relevant keywords to specific resume evidence. Flag requirements without supporting evidence. The user's latest corrections take precedence. If a source fails, try another way to access it and report any remaining gap.
2. Identify the product and team. Check official product docs, release notes, engineering posts or public repositories. Find a feature or user workflow relevant to the role. For a suggested improvement, check what already ships and frame the idea as something the applicant would like to explore. Claim firsthand use or a missing capability only with evidence. When the company or product match is weak, draft around the applicant's experience building scalable systems, working on low-latency projects and owning projects end to end. Ground those strengths in specific resume evidence and a concrete result, keeping domain-experience claims supported.
3. Pick the closest work the applicant actually did. Explain their part, an engineering decision or behavior, and one result a reader can picture. Preserve units, baselines and metric scope. A million records per second was aggregate across regions. The ingestion and search infrastructure savings belonged to the team.

## Choose the format with the user

After research, ask which format and angle the user wants if they haven't already chosen, and wait for their choice before drafting or sending. If “message” could mean an email, a short recruiter note or a hiring-team application answer, include that choice in the same question. Even when they specify email, ask which angle to take if they have left it open. Offer the options that fit the actual role.

- **A feature I've worked on.** Name something the product does, why it interests the applicant and where they solved a similar problem.
- **An improvement I'd like to work on.** Identify an existing feature, the person using it and one change worth exploring. Connect the idea to relevant work the applicant has shipped.
- **A project and its impact.** Lead with what the applicant built or owned and the scale or outcome. Recommend this format when the company or product match is weak or public product details are sparse. Emphasize verified experience with scalable systems, low-latency projects and end-to-end ownership, backed by concrete results.

Ask once for a batch and honor per-recipient choices. Use a format the user has already selected when revising or sending an approved draft. If they leave the choice to you, choose the strongest supported angle. For a form with a specific question, answer the question directly.

## Write for the reader

Use the closest example below for tone. Write in first person, name the opening and use plain language an engineer would say aloud. For an email introduction use “I work on the platform engineering team as a SWE at Oracle Cloud Infrastructure” or “As part of the platform engineering team at Oracle Cloud Infrastructure, I work on ...” Weave relevant job-description keywords into the email by connecting each to work the applicant actually did. Keep the wording natural and the experience claims supported. Keep application status factual. Make clear which work the applicant owned and which work they contributed to.

Return one ready-to-paste draft in the requested format. A short recruiter note usually runs 60–100 words, a hiring-team application message 80–120, and a first-person description of the applicant's current role 120–180. The actual form limit and the user's requested level of detail take precedence. When the user asks for a full role description, include all requested responsibilities and results. Keep any source limitation outside the copy.

For email, use `Application for [exact role] ([readable requisition ID]) | Naman Aggarwal, Oracle Cloud`. When the posting has only a UUID, omit the parenthetical. Include the full official job URL in the body. Address one named person per email, with exactly one To address and empty Cc and Bcc. Combine roles assigned to the same person at one company in one message, giving each exact title and full URL on its own line.

Keep location, relocation, work authorization and visa sponsorship out of outreach emails and follow-ups. Handle them separately when a form asks or the user wants to discuss eligibility.

Mention the attached resume. End with a direct request for an interview or a referral to the hiring team. Tailor the request to the recipient’s role. When their involvement in hiring is unclear, include an option to connect the applicant with the person hiring for the role. Close with a short offer to help with another problem the team is working on. Sign with the user's name.

## Gmail and Relay

For wording in chat, return the draft. For Gmail drafts or delivery, use the requested account and browser, defaulting to the user's personal Gmail in Safari.

1. Match each confirmed contact to their roles. Recover missing posting links from the shortlist or employer board. Prepare the complete batch before sending, opening one compose tab per person. Set aside unresolved contacts or postings and report them.
2. Attach the approved PDF as `resume.pdf`. In Safari's file picker use Go to Folder (Command-Shift-G), enter the local path and choose Upload. Check every greeting, recipient, role, URL and finished attachment before the first send.
3. Show the draft to the user. Once they confirm sending, send via Gmail and verify delivery. Check Sent before retrying an uncertain send. For drafts only, leave them saved.
4. At the end, ask whether Relay should be updated with this outreach. On approval, use the [Relay job tracker](../relay-job-tracker/SKILL.md).

## Examples

Use these examples for tone and structure. Replace bracketed fields, verify every project claim against the online resume, and use product findings from the current research.

### Engineering lead email about a related feature

**Subject** Application for [Role] | Naman Aggarwal, Oracle Cloud

```text
Hi [First name],

I’m reaching out about the [Role] opening at [Company]. I saw that [Product] connects a repeat alert to the last investigation. I’d enjoy working on that because I’ve built an incident agent that uses earlier investigations too.

I work on the platform engineering team as a SWE at Oracle Cloud Infrastructure. I worked on an incident agent that checks logs and metrics, pulls up similar incidents, and writes its findings back to the ticket. I also own the pipeline that feeds our OpenSearch security platform. It handles about a million records a second across regions.

I’ve attached my resume. Could you help get my profile considered for an interview, or connect me with the person hiring for this role? If there’s another problem you think I could help your team solve, I’d love to work on that too.

[Full official job URL]

Best,
[Your name]
```

### Recruiter email with a product improvement

**Subject** Application for [Backend role] | Naman Aggarwal, Oracle Cloud

```text
Hi [First name],

I’m reaching out about the [Backend role] opening at [Company]. Your rollout guide shows admins how to find workspaces still on an older template version. I’d like to explore linking straight to that list from the template change in the audit log.

I work on the platform engineering team as a SWE at Oracle Cloud Infrastructure. I own the pipeline that writes security events to OpenSearch. When it falls behind, it can clear an hour of backed-up events in about five minutes.

I’ve attached my resume. Could you put my profile forward to the hiring team for an interview for this role? If there’s another problem at your company where my security platform experience would be useful, I’d be happy to help with that too.

[Full official job URL]

Best,
[Your name]
```

### Short recruiter note led by project impact

> I’m reaching out about the [Infrastructure role] opening at [Company]. At Oracle, I own the query engine that runs our security detections. Those jobs send results to Kafka in bursts, so I added rate limiters to smooth out the writes. That cut the Kafka write capacity we needed by 80%. I’d enjoy working on [verified related problem]. Would you be open to introducing me to the team?
>
> [Full official job URL]

### Application answer about a project the reader can inspect

> I implemented Raft in Python and ran the nodes in Docker so I could cut the network between them. I wanted to see what happened to leader election and log replication when some nodes could still talk to each other and others couldn’t. The repo includes the implementation and the logs from each node. [Project URL]
