# Marketing Skills for Claude Code

Twelve [Claude Code](https://code.claude.com/docs) skills that take a small business through its marketing one decision at a time: who the customer is, what the offer is, what it costs, and then the pages, emails, ads and webinars that sell it.

The skills share one set of business files, so you explain your business once. They are written in Greek, for the Greek market.

> **Στα ελληνικά:** 12 skills που δουλεύουν το marketing μιας μικρής επιχείρησης βήμα-βήμα. Κάνε την [εγκατάσταση](#installation), άνοιξε το Claude Code στον φάκελο της επιχείρησής σου και γράψε `/themelia`. Μετά γράψε `/ariadni` για να βρεις από πού να ξεκινήσεις.

## What makes them useful

- **Shared memory.** Every marketing skill reads the same business profile, customer quotes, proof and past results.
- **Evidence before copy.** Customer wording is recorded word for word with its source. Assumptions are labelled, and missing facts become `[ΣΥΜΠΛΗΡΩΣΕ: ...]` instead of invented testimonials or numbers.
- **Arithmetic before advice.** Offers, programs and priorities are checked against your prices, your hours and the number of clients you can take on.
- **Greek context.** Includes notes on Greek email consent rules, online sales to consumers and Meta ad policy, each with a link to its source.
- **A review step.** Customer-facing text is checked for clarity, proof and difference from competitors before you get it.

## Installation

You need [Claude Code](https://code.claude.com/docs) and Git. The skills are plain Markdown files, with no scripts or dependencies.

**macOS, Linux or Git Bash**

```bash
git clone https://github.com/georgehadji/marketing-skills
mkdir -p ~/.claude/skills
cp -r marketing-skills/.claude/skills/* ~/.claude/skills/
```

**Windows PowerShell**

```powershell
git clone https://github.com/georgehadji/marketing-skills
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force marketing-skills\.claude\skills\* "$HOME\.claude\skills"
```

Copy all 12 folders together, because they share the files in `themelia`. To install for a single project, copy them into that project's `.claude/skills/` folder instead.

To update, run `git -C marketing-skills pull` and repeat the copy step. This overwrites any changes you made to the installed copies.

## Quick start

1. Open a new Claude Code session in your business folder.
2. Run `/themelia` and choose **Προφίλ**. It takes about 10 minutes and creates your business profile.
3. Run `/ariadni`. It finds the one priority worth your time and builds a 90-day plan that says which skill to use next.

Type the command yourself rather than waiting for Claude to pick a skill, especially if you have many installed.

## The skills

| Stage | Command | Role | What you get |
|---|---|---|---|
| Start here | [`/themelia`](.claude/skills/themelia/SKILL.md) | Foundations | Business profile, specific audience, problem to result, offer, one-page blueprint |
| Start here | [`/ariadni`](.claude/skills/ariadni/SKILL.md) | Marketing clarity check | Diagnosis, one priority, 7, 30 and 90-day plans |
| Strategy | [`/sokratis`](.claude/skills/sokratis/SKILL.md) | Customer avatar | Avatar report with customer quotes, objections and an interview script |
| Strategy | [`/aristotelis`](.claude/skills/aristotelis/SKILL.md) | Unique mechanism | Why your method works, how it differs, 5 name ideas |
| Strategy | [`/archimidis`](.claude/skills/archimidis/SKILL.md) | Offer and price | Scorecard, one-page offer, price arithmetic, a test with real prospects |
| Strategy | [`/ifaistos`](.claude/skills/ifaistos/SKILL.md) | Premium program | 8-week plan, program economics, pilot group |
| Assets | [`/ermis`](.claude/skills/ermis/SKILL.md) | Marketing message | Core message, 10, 30 and 60-second pitches, hero text, bio |
| Assets | [`/daidalos`](.claude/skills/daidalos/SKILL.md) | Landing page | Page structure, full copy, a standalone HTML page |
| Assets | [`/athina`](.claude/skills/athina/SKILL.md) | Email sequences | Strategy, sending schedule, complete emails with subject lines |
| Assets | [`/dimosthenis`](.claude/skills/dimosthenis/SKILL.md) | Webinar | Canvas, timed blueprint, slides with speaker notes, promotion plan |
| Assets | [`/peitho`](.claude/skills/peitho/SKILL.md) | Meta ads | 3 distinct ads, hooks, creative directions, lead form, test plan |
| Personal | [`/epiktitos`](.claude/skills/epiktitos/SKILL.md) | Mindset coach | One obstacle, one next step. Not therapy. |

## Example

From a test with an invented business: a speech therapist, fully booked at 34 sessions a week and €30 each, with 11 children on a waiting list. She wanted 25% more revenue and was considering €300 a month in ads. `/ariadni` answered, translated from Greek:

> You are not short of clients, you are short of hours. Don't run ads. Change the price.

| Price | Weekly revenue, 34 sessions | Change | Sessions needed for +25% |
|---|---|---|---|
| €35 | €1,190 | +17% | not reachable |
| **€38** | **€1,292** | **+27%** | **34** |
| €40 | €1,360 | +33% | 32 |

## How it works

Each skill offers a few start modes, then asks one question at a time and confirms a summary at the end of each stage. If you are in a hurry, ask for the **γρήγορη έκδοση** (quick version): you get the full result at once, with every assumption marked.

Decisions are saved in a `marketing/` folder in your project:

| File | Contents |
|---|---|
| `epixeirisi.md` | Business profile: offers, prices, capacity, budget, 90-day goal, writing samples |
| `fones-pelaton.md` | Customer quotes, each with its source |
| `apodeixeis.md` | Proof you can use, and whether you may publish it |
| `apotelesmata.md` | What you published and how it performed |
| `plano-90.md` | The 90-day plan |
| `themelia/` | The four foundation documents |
| `ergasies/` | One file per piece of work, which also lets you resume it later |
| `prosopiko/` | Personal notes from `/epiktitos`, saved only if you agree. The other skills do not read them. |

After you publish something, come back with the numbers. The skills record them and use them in the next version.

## Privacy

`marketing/` holds real business data, so keep it out of public repositories. This repository's `.gitignore` already excludes it, but your own project needs the same line:

```gitignore
marketing/
```

The skills have no server of their own. As in any Claude Code session, what you type and the files Claude reads are sent to your model provider. Remove customer names and personal details before you share messages or reviews.

## Limits

- **Testing is limited.** `/ariadni` and `/peitho` were compared with their earlier versions on one brief each. The others have only been checked for valid structure and links. No effect on sales has been measured.
- **Only Greek output has been tested.** The skills are told to reply in the language you write in.
- **Benchmarks are for planning.** The figures in [`dedomena.md`](.claude/skills/themelia/dedomena.md) were checked in December 2026 and are averages, not promises.
- **Legal notes are not legal advice.** Ask a lawyer when a decision depends on them.
- **Research needs web access.** Without a search tool, the skills work from what you give them.
- **Nothing is published for you.** The skills do not post, send emails or spend ad budget.

## Editing the skills

- [`themelia/shared.md`](.claude/skills/themelia/shared.md): shared rules for files, questions, deliverables and honesty
- [`themelia/erevna.md`](.claude/skills/themelia/erevna.md): customer research, competitor research and the copy review
- [`themelia/dedomena.md`](.claude/skills/themelia/dedomena.md): benchmarks, Greek law and Meta ad rules. Give every new figure a source link.

## Credits

The agent names, start modes and order of stages follow MSC AI Lab by Marketing School (Vasilis Pappas). The instructions were written independently and are not that app's prompts. This project is not affiliated with or endorsed by Marketing School.

## License

No license has been chosen yet, so default copyright applies.
