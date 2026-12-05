<p align="center"><img src="assets/hero.svg" alt="Skills — reusable instructions for focused agent work" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Format-SKILL.md-7C3AED" alt="Markdown skill format">
  <img src="https://img.shields.io/badge/Skills-4-334155" alt="Four skills">
</p>

Four skills cover technical articles, job applications and outreach, opt-in Relay tracking, and visual READMEs. Each has a `SKILL.md` in its own folder.

## Pick a skill

| Skill | What it does |
| --- | --- |
| [Understand technical articles](Understand-technical-articles/SKILL.md) | Explains a technical article through eight questions, then helps you explore a chosen topic more deeply. |
| [Job application writer](job-application-writer/SKILL.md) | Researches the role and product, asks which message format to use, and writes application answers or individual outreach emails. Can prepare Gmail drafts and send on request. |
| [Relay job tracker](relay-job-tracker/SKILL.md) | Records agreed openings, confirmed outreach and submitted applications in Relay. |
| [Polish README](polish-readme/SKILL.md) | Builds a concise, factual repository front page with useful visuals; handles descriptions and publishing when requested. |

```mermaid
flowchart LR
    A[Article or job description] --> B[Choose a skill]
    B --> C[Read its SKILL.md]
    C --> D[Your agent follows the playbook]
```

## Use

```sh
git clone https://github.com/nerdynaman/skills.git
cd skills
```

Point your agent at the skill’s `SKILL.md`, or copy its folder into the skill directory your agent supports. Example prompts:

> Read `Understand-technical-articles/SKILL.md` and use it to explain this article: [link].

> Use `job-application-writer/SKILL.md` to draft an email to the hiring manager for this opening. Help me choose the angle first.

> Read `polish-readme/SKILL.md` and improve this repo’s README with useful visuals. Keep the repository visibility unchanged.

The job application writer uses the author’s résumé and examples. Replace them with your own verified experience before reusing it.

## What to expect

- Article explanations cover the problem, main idea, mechanism, prerequisites, choices, trade-offs, evidence and applications.
- Application messages use role-specific details and avoid invented experience or generic company praise.
- README updates preserve setup and recovery details, verify links and visuals, and keep publication within the requested scope.
- These are instructions for your agent, not a standalone application. Link access depends on the tools your agent has available.
