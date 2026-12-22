# Personal fork

This is a public fork of [mattpocock/skills](https://github.com/mattpocock/skills).
It keeps the full upstream structure and MIT license. Changes here are personal
refinements, not proposed upstream defaults.

## Branches and remotes

- `origin`: `https://github.com/rootson-hen/skills.git`
- `upstream`: `https://github.com/mattpocock/skills.git`
- `personal`: the customized branch and this fork's default branch.
- `main`: the upstream branch as copied when the fork was created; not the
  customized branch and not required for updates.

The initial baseline was upstream **v1.3.1**. After an update, the merge commit
records the upstream commit it adopted as the new baseline.

## Make a customization

Keep each meaningful refinement in a small, focused commit. Explain the need it
serves, not just the wording that changed. Keep related skill documentation and
any required changeset in the same commit; follow `AGENTS.md`.

Use Git history as the change ledger. Do not rebase, squash, or force-push
published customization history. To inspect changes since a release:

```sh
git log --first-parent --oneline personal
git log --oneline v1.3.1..personal --not upstream/main
git diff v1.3.1 personal -- skills/
```

Substitute the most recently merged upstream commit for `v1.3.1` after updates.

## Adopt the upstream tip

The target is always the tip of `upstream/main`: the owner has decided that the
fork follows upstream's latest work, and release tags are milestones along the
way, not gates. Fetching discovers updates without changing `personal` or any
installed skills. Review and merge explicitly.

Start with a clean working tree:

```sh
git switch personal
git status --short
git fetch upstream --tags
```

Measure the gap from the baseline recorded by the last merge. For example, when
adopting the tip from baseline `5863806` (replace it with the actual baseline):

```sh
git log --oneline 5863806..upstream/main
git diff --stat 5863806 upstream/main
git merge --no-ff --no-commit upstream/main
```

Resolve conflicts, then review the staged changes and each affected personal
customization. A conflict-free merge does not prove that the skill still serves
its intended purpose. Keep, adapt, or explicitly retire refinements based on that
purpose. Check affected docs and run the repository's relevant validation.

```sh
git diff --cached
git diff --check
git commit -m "merge: adopt upstream main at <short sha>"
git push origin personal
```

Use `git merge --abort` to abandon an in-progress update. Adaptations made later
should be separate focused commits that explain why the customization changed.

## Installation is separate

This repository does not prescribe an agent, installation directory, or deployment
method. Editing or updating this checkout does not install its contents. The
upstream README's installation examples still refer to upstream, not this fork.

The initial setup leaves `~/.agents`, `~/.bob/skills`, and existing symlinks
untouched. Agent-specific installation remains a separate decision.

## Initial customization audit

The initial audit compared 28 installed skills from `mattpocock/skills` with the
per-skill Git trees recorded in `~/.agents/.skill-lock.json`: 81 files, including
53 supporting files. Only `grilling/SKILL.md` was customized. Its final paragraph
now requires an agreed summary and an immediate stop, without modifying project
files; the user invokes a downstream skill to continue. No files were added or
removed, and no supporting files were customized.

Differences from a newer upstream release alone are not customizations. In
particular, the installed `resolving-merge-conflicts` folder matches its recorded
historical tree but is absent at v1.3.1. It is not copied into this release-based
fork as a personal customization.

## Refinement decisions

One entry per merge cluster, with the reasoning and the session evidence it
rested on, so the next upstream collision can re-decide with context rather
than from zero.

**2026-11-14, upstream `5863806` (tip):**

- `implement-spec` step 4 (implementer startup): took upstream verbatim (fresh
  subagent per ticket, reset onto integration branch). No incident anywhere
  supports the fork's preserve-and-report line (T3 threads, Claude transcripts
  and the Bob store were searched; the only reset episode, Bob 2026-10-23,
  fired correctly on an empty worktree), and the commit that added it
  (`362a307`) records no rationale. The protection survives in
  `t3-implement-spec`'s references, where real usage runs. Step 7 (final
  review): kept the fork's adjudicated review, folding in upstream's "single
  fresh implementer subagent" as repair owner; upstream's own docs still
  describe the four-hour fix-loop as unresolved. Evidence: t3-implement-spec
  runs jira-cli HEN-5/23/80 and ekmf specs, 2026-11-10 to 13.
- `implement`: kept the fork's pinned-base review paragraph (upstream's
  one-liner walks into the empty-diff problem their own shared FAQ documents),
  adopting upstream's "call the Skill tool with" verb form. Evidence:
  code-review's 34 invocations, including the ekmf DB2-alpha reviews at a
  pinned merge-base, 2026-11-10 to 12.
- `code-review`: kept the fork throughout (findings ledger, blind discovery,
  tracker resolution via `AGENTS.md`/`CLAUDE.md` configuration pointers; a
  2026-11-10 T3 finding showed the fixed tracker-config path assumption
  failing) and added upstream's explicit fresh-context-window sentence.
- `grilling`: kept the fork verbatim. The hard stop is this fork's founding
  refinement; upstream's doc ending ("before it acts on what you agreed")
  would contradict the auto-merged `SKILL.md`.
- `retro`: kept the fork verbatim. The doc was written 2026-11-13 (`0387bc8`)
  for the decision-ready skill that auto-merged unchanged; upstream's doc
  describes their simpler skill.
- `ask-matt`, `prototype`: kept the fork. The conflicted additions document
  fork-only skills (`commit`, `t3-implement-spec`) that survive the merge.
- `setup-matt-pocock-skills`: blended. Kept pointer-following and
  preserve-exceptions semantics; took upstream's existing-section check and
  the legacy `CONTEXT.md` migration.
- Post-merge coherence pass: nine fresh reviewers, one per skill changed on
  both sides (the eight above plus `tdd`, whose supporting files the fork had
  converted to Java while upstream changed its `SKILL.md`). Twelve fixes
  applied, all small: stale bug claims and counts in `ask-matt` and `tdd`
  docs, the tdd Java example, the setup label-creation contradiction (docs
  said labels are never created; the merged skill creates them), setup's
  undocumented `CONTEXT.md` migration and hardcoded template paths, a
  private-workspace clause removed from `retro` docs, and wording alignments
  in `code-review` and `implement-spec`. Known and left alone: fork docs link
  fork-only skills to `aihero.dev/skills-<name>` URLs that upstream does not
  publish; that is a pre-existing fork-wide convention, not a merge
  regression.

**2026-12-02, upstream `fe3b143` (tip, standing policy: the fork always follows the tip):**

- `implement` closing paragraphs: adapted. Upstream's `fe3b143` (#1478) now
  commits before `code-review`, which fixes the empty-diff problem the fork's
  2026-11-14 pinned-base paragraph was written for, so the interim-commit and
  uncommitted-scope explanation was retired. Kept: the `commit` skill for both
  commits (leaving unrelated changes out), the pinned base, blind discovery with
  the findings policy, and the validation-evidence and ticket-closure lines.
  Evidence: no empty-diff review occurred in any store. The wording fired in two
  real runs (ekmf 2026-11-24, jira-cli 2026-11-26: commit, review at a pinned
  base, repairs on top) and upstream's order gives the same outcome in both.
  Adjacent orchestrated runs kept unrelated files out of interim commits (a
  stray `README.md`, an uncommitted `pom.xml`, twelve unfinished files), which a
  blanket "commit your work" would sweep in. T3 and Bob had no direct
  `/implement` runs; three delegated T3 implementers had the review step
  overridden by the parent.
- Coherence pass, granted: stale review-before-commit wording in `ask-matt`
  (skill and docs), the two README blurbs, `implement` and `code-review` docs
  pages; the `commit` skill named for the repair commit; `t3-implement` says the
  implementer returns with work committed or made reviewable; `release-watch`
  moved into the flat `in-progress` list; `triage` docs no longer claim setup
  fails to create labels. Declined: recording the base before committing
  (upstream's `code-review` asks for a fixed point and stops on an empty diff,
  and both real runs chose a correct base); re-validating after repairs (a
  pre-existing gap with no incident, and the ekmf run re-ran tests unprompted);
  an "It's working if" bullet and a "now" wording nit; a fallback for a missing
  `issue_dependencies_summary` in upstream's GitHub frontier query.
- Auto-merged without a decision: `issue-tracker-github.md` (fork's orchestration
  persistence section next to upstream's sub-issue frontier query) and
  `in-progress/README.md`. Strict `claude plugin validate` fails on one
  `CLAUDE.md` warning that predates this merge.

**2026-12-22, upstream `6634aff` (tip):**

- `code-review` and `implement`: adapted. Kept scoped commits, a pinned
  committed-only review by default, tracker pointers, blind discovery and a
  separate findings ledger. Uncommitted inputs require explicit scope and a
  shared, read-only snapshot. Took linked-spec fetch and dropped the reviewer
  word cap. A December implementation used review and repair commits over a
  pinned base; later reviews recorded optional work and verified blockers
  separately. Validation and tracker closure remain separate.
- `implement-spec`: adapted. A December adapter run withheld acceptance after a
  green test run produced no receipt. Kept exact-source validation, adjudication,
  targeted repair verification, and cleanup gates. Took delegated debugging and
  adapted authorized PR closeout to preserve closing references and publish only
  a public-safe adjudicated summary, not raw discovery reports.
- `ask-matt`: adapted. Took the on-ramp count and ticket-plus-spec clarification.
  A December router run used the upstream ticket-splitting route. The fork's
  T3 routes were used separately and remain available, so their context and
  execution differences stay in the map.
- `prototype`: took upstream. No direct use found in the searched session stores.
  There was no observed need for mandatory `commit` invocation or a particular
  branch name; upstream still preserves the prototype off main.
- `retro`: adapted. Kept a decision-ready first proposal and an approval gate:
  December retrospectives returned evidence-backed proposals and waited for a
  separate approval. Took upstream's steering-file style-guide wording.
- `setup-matt-pocock-skills`: adapted. December setups supplied usable checkpoint
  policies; the earlier fixed-path incident supports preserving existing pointers
  and local exceptions. Took bounded contexts, safer glossary migration, and
  GitLab updates. Retired the optional commit-policy interview; existing policy
  files remain readable by `commit`.
- `tdd`: adapted. December Java runs exercised the loop and supporting guides.
  A live acceptance check caught a response shape that green offline tests had
  missed. Kept Java examples and added upstream's independent-source mock-drift
  guidance.
- `grilling`: adapted. December runs returned the agreed summary without editing
  and resumed only on a separate invocation. Kept that hard stop; took upstream's
  requirement to settle relevant facts before finishing and dropped the explicit
  instruction to keep asking unrelated questions while lookups are pending.
- The in-progress index auto-merged the upstream `ea` rename and the fork's
  `release-watch` entry.

- Coherence pass: applied pinned review reads and original observation identity,
  review-mode docs and router wording, tracker-aware spec resolution, explicit
  implementation review bases, T3 snapshot handoffs, final-identity validation,
  repair integration and repeat-safe PR closeout, release-note alignment, safer
  glossary migration and in-place refresh, Java mock guidance, and the grilling
  completion FAQs. Deferred existing frontier and test-seam orchestration gaps,
  multi-context and selective-install setup gaps, caller approval boundaries,
  and older router inaccuracies as separate work.
