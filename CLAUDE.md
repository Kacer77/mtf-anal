# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

`mtf-anal` is the working space for **TOM business analysts** — not a code project. There is no source to build, no tests to run. The repository holds analyst tooling (Claude skills, prompts, templates) used to triage and refine **Azure DevOps work items** (Bugs, User Stories, Features) for the TOM (Trade Order Management) system before they reach the dev team.

Typical user: a business analyst who needs to validate, draft, or rework an ADO ticket. They are **not** developers and should not be pushed toward code-level investigation unless the ticket explicitly requires it.

## Repository Contents

```
mtf-anal/
  README.md                            # Azure DevOps default scaffold — ignore
  .claude/skills/
    ticket-validator/SKILL.md          # validates Bug / User Story tickets against HD template rules
    ROKA-SberPozadavku/SKILL.md        # interaktivní sběr požadavků od pracovníků logistiky
    sber-pozadavku/SKILL.md            # guided bug/issue intake, step-by-step questions
    analyza-pozadavku/SKILL.md         # analytical processing of a requirement before ADO filing
    dokumentace-pripadu/SKILL.md       # full case documentation: intake + analysis + ADO ticket → HTML
    biz-dokumentace/SKILL.md           # detailed business documentation for an existing ADO ticket (for devs)
    grill-me/SKILL.md                  # stress-test a plan or design via relentless interview
  dokumentace/                         # generated HTML documentation files
```

Anything beyond this is not yet established. New analyst skills, prompt templates, and reference docs are expected to be added here over time — keep them under `.claude/skills/<name>/SKILL.md` so they are auto-discovered.

## Common Analyst Tasks

| Task                       | What it usually means                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| "Validate ticket #X"       | Run the `ticket-validator` skill end-to-end.                                                                                                           |
| "Draft a User Story for …" | Produce a description that satisfies all 13 User Story checks before it is filed. Use the checklist as the outline.                                    |
| "Rework / fix ticket #X"   | Validate first, then propose a rewritten description/repro-steps that turns every ❌ into ✅. Do not edit the ticket directly unless explicitly asked. |
| "Is this a duplicate?"     | Search the TOM KB and ADO for similar tickets; report findings, do not auto-merge.                                                                     |
| "Nový požadavek" / "Zadat požadavek" | Run the `ROKA-SberPozadavku` skill — guided intake for logistics colleagues.                                                             |
| "Business dokumentace k #X" / "Dokumentace zadání" | Run the `biz-dokumentace` skill — fetches the ADO ticket, asks targeted questions to fill missing business context, and generates a detailed HTML specification for the dev team. |
