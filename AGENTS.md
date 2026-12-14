# AGENTS.md

Guidance for working in this resume repo.

## Purpose

This repo maintains **only two kinds of thing**:

- `main`: the **master record**: every fact, bullet, skill, project and recommendation any
  version of the résumé uses, so it runs longer than any one résumé. It is the source of
  truth, not a résumé anyone is sent, and it is not what the website shows.
- `role/*` branches: reusable **role archetypes** (generic role positionings, e.g.
  `role/technology-executive`, `role/engineering-manager`, `role/infrastructure-engineer`,
  `role/engineering-lead`, `role/ai-tooling-engineer`, `role/ai-engineer`). Each is a **cut of
  main**: it selects, orders, and rewrites the positioning lines (summary, section framing),
  but does not introduce facts main lacks. Archetypes are **generic**: no company names, no
  per-application tailoring.

New content goes onto `main` first, then reaches archetypes by merge. A fact first written on
an archetype is a bug: add it to `main` too.

## What the website shows

jacksenechal.com/resume serves one archetype: the branch named by `resume_branch` in the site
repo's `_config.yml` (currently `role/ai-engineer`). The site fetches that branch's head at
every build, with nothing pinned, so it shows whatever is pushed there as of the last
`./publish` in the site repo. Pushing that branch is publishing: `sync_archetypes.sh`
republishes the site whenever it moves the branch. After pushing it any other way, run the
site's `./publish` yourself.

Generated artifacts (`index.html`, `resume.pdf`) are kept up to date in commits that change
résumé content.

## This repo is PUBLIC — per-job tailoring does NOT happen here

**Never create `job/*` branches in this repo.** A branch named `job/<company>` publicly advertises
that Jack applied there; the whole point of the current setup is that the application list stays
private. `job/*` branches have been retired and deleted.

Per-job résumé tailoring lives in the **private jobs repo**:

- Copy the closest archetype into the application folder:
  `git -C ~/workspace/resume show role/<name>:resume.md > ~/workspace/jobs/applications/<id>/resume.md`
- Tailor it there, then render with the job-search skill's `scripts/make_resume_pdf.sh` (in the jobs repo, `.claude/skills/job-search/`)
  (self-contained; does not need this repo at runtime), to `applications/<id>/Resume - <Name> - <Role>.pdf`
  (always the named file, never a bare `resume.pdf`).
- Full workflow: the `job-search` skill's `SKILL.md` (Stage 2) and `~/workspace/jobs/CLAUDE.md`
  ("Resume Workflow").

So from a tailoring session this repo is effectively **read-only** (read `main` or a `role/*`
archetype via `git show`, never check out or branch).

## When to edit in THIS repo

Only to change the canonical résumé or an archetype itself:

- **`main`**: update Jack's canonical résumé (facts, structure, house style).
- **`role/*`**: refine a generic archetype so future applications branch from a stronger base.
  Keep archetypes generic — never add a company name or posting-specific content.

### Keeping archetypes current with main

Archetypes drift behind `main` as the canonical résumé gains fixed facts and convention changes, and a stale archetype tailors from wrong facts. The job-search skill's `scripts/sync_archetypes.sh` (`/job-search sync-archetypes`) merges `main` into each `role/*`, regenerates the artifacts, and pushes. Generated-file conflicts (`index.html`, `resume.pdf`) are noise and get regenerated; `AGENTS.md` takes main's copy. The jobs repo's steward runs it before every daily apply pass and resolves any conflicts the same day.

### Resolving a merge conflict

A `resume.md` conflict is the normal result of `main` editing a line an archetype rewrote. Merge `main` into the branch and resolve each hunk by one rule:

- **Main wins on substance**: facts, numbers, scope, attribution, and the wording of shared experience bullets. Where main corrects a fact inside a line the archetype rewrote, keep the archetype's phrasing and carry the correction into it.
- **The archetype wins on positioning**: its summary and headline, section framing, which bullets and sections it includes, and their order.
- Never introduce a fact main lacks, never add company or posting specifics, and trim recommendation quotes only at sentence boundaries.

Then `./_publish`, run the job-search skill's `check_claims.sh resume.md` until it is clean, commit, and rerun the sync script to push. A full content refresh (re-deriving the archetype from `main`) is for when the role's positioning itself needs rework, not for a conflict.

Never `rebase` a public `role/*` branch (it force-pushes shared history); always merge or refresh.

### Adding content to main without spreading it

A merge carries every addition on `main` into every archetype, including the one the website
shows. That is right for corrections and for facts every version should carry. For content
only some archetypes want (a section, a skill line, a recommendation), mark it merged in the
others without taking it, right after committing it on `main`:

```bash
git checkout role/<name> && git merge -s ours --no-edit main && git push origin role/<name>
```

`-s ours` discards **all** of main's unmerged changes for that branch, so the branch must be
up to date with `main` before the new commit (`git rev-list --count role/<name>..main` is 1).
Run `sync_archetypes.sh` first if it is not.

### Workflow for a main/archetype edit

1. Check out `main` or the `role/*` archetype.
2. Edit `resume.md`.
3. Run `./_publish` (regenerates `index.html` and `resume.pdf`).
4. Inspect the PDF (`xdg-open resume.pdf`; `open` may not exist in this environment).
5. Commit the source and the generated artifacts together; push.

`_publish` uses pandoc → HTML → headless Chrome → PDF. Keep it working across environments
(it has fallbacks when `pandoc` or `google-chrome-stable` are unavailable). The per-job render
script (`make_resume_pdf.sh`) embeds the same styling from `_pandoc/header_styles.html`, so if you
change the résumé CSS here, update that script too (or note the drift).

## Writing conventions (canonical set lives in the jobs repo)

The résumé voice/style conventions are maintained in `~/workspace/jobs/CLAUDE.md` ("Resume
Workflow") and `~/workspace/jobs/strategy/` (`facts.md`, `voice-profile.md`). Apply them here too:

- **Bolding = structural anchors only** (bullet-leading labels, section/category labels, project
  names). No inline emphasis on metrics, tech, or awards; no bold inside recommendation quotes.
  (Tailored per-job variants may add role-specific emphasis; the canonical/archetype base stays clean.)
- **Summary is a positioning statement**: frame overcoming as positive results; never lead with
  others' failures ("mass departures", "single engineer") — that context belongs in the body.
- **Tense**: gerund for current-role ongoing responsibilities ("Serving as fractional CTO"), past
  tense for finished work and past roles.
- **Register**: subject-elided / zero-subject (verb-led, pronoun suppressed); no relative clauses
  grafted onto noun phrases.
- **No em/en dashes** except the `*— Name, Title*` recommendation attributions. Never alter words
  inside recommendation quotes.
- **Facts**: `~/workspace/jobs/strategy/facts.md` is the source for verifiable particulars.

## ATS Formatting Guidance

Prefer simple, conventional section names and structures (the canonical résumé currently uses
`Summary`, `Professional Experience`, `Leadership Practice`, `Selected Open Source`, `Education`,
`Recommendations`; archetypes may vary the middle sections):

- Clear headings; dates, company names, and titles easy to parse.
- Standard over decorative formatting; concise, high-signal skills/practice.
- Compress older experience when an archetype is focused.
- Preserve readability in both Markdown and the generated PDF.

## Interview Prep Guides

**Never in this repo.** Interview prep documents contain named interviewers, hiring managers and
recruiters, interview locations, and comp negotiation strategy. This repo is public.

They belong in the private job-search repo at
`~/workspace/jobs/applications/<id>/interview-prep-<company>.md`. The guide for writing one is
`~/workspace/jobs/strategy/interview-prep-guide.md`.

The same rule covers anything with third-party names, comp figures, or private strategy: if it is
not the résumé itself, it does not go here.

## Personal Context

Personal context (project narratives, factual guardrails, self-assessment) is maintained outside
this repo, in the private jobs repo. The calling agent is responsible for providing relevant
context when requesting résumé edits.
