---
name: prune-comments
description: Audit code comments for deletion, rewriting, retention or refactoring. Use for comment cleanup and deciding which workarounds to fix or remove.
---

# Prune comments

Comments explain what code cannot. Plan first, read-only.
Apply only user-approved items.

## 1. Account for every file

Ask which app if ambiguous. Within scope cover tracked files and named
untracked files (label them). Report revision. Exclude and list generated,
vendored and third-party code, lockfiles, snapshots and test fixtures.

Follow repository rules first (`AGENTS.md`, CONTRIBUTING, required docs).
Identify comment readers in lint, types, bundling, coverage, tests, codegen,
migrations, translation and docs.

Parse each file or list it as unparsed. Use a language parser or
`ast-grep` with `kind: comment`. Query docstrings and doc attributes
(`#[doc]`, `@doc`) separately. Text search alone also matches strings,
URLs and `${#arr}`. Leave unparsed files unreviewed.

## 2. Decide each comment

Check claims against code, history (`git log -L`, `git blame`) and issues.
Before correcting a contradiction, rule out a regression or plan a ticket.

Keep unknown directives verbatim. Rewrite mixed blocks and inaccurate docs,
preserving protected parts. Otherwise take the first applicable verdict.

1. **Keep** required text and facts the code cannot express.
   - Tool input (`//go:`, `# frozen_string_literal:`, `@__PURE__`,
     `webpackChunkName`). Keep justified suppressions, pragmas, bundler and
     SQL hints, migration and coverage markers, translator notes, shebangs,
     licences, SPDX and generation markers.
   - API docs used by callers, editors or doc sites, including parameters,
     results, errors, `@deprecated` and doctests.
   - External quirks with link or version, constraints with consequences,
     rejected alternatives with reasons.
   - Sole block contents (empty `catch`, `else`, stub).
   - Commented examples and disabled options in configs, templates
     and `.env.example`.
   - TODO/FIXME with an open ticket or live defect. For live defects
     with closed or missing tickets, keep the note and propose reopening
     or filing. Delete only when the reason is gone.
2. **Rewrite** useful but vague or incorrect text. Supply exact wording.
   Preserve API contracts. For unexplained suppressions retain the directive
   and add the reason in tool syntax
   (`// eslint-disable-next-line rule -- reason`).
3. **Refactor** when a name, function, constant or type can express the
   entire comment. Remove it together with the change. Flag behavioural
   risks from public, serialised or reflected renames, replacing runtime
   checks with types or moving `return`, `break` or `this`.
4. **Delete** only lossless cases. Look for narration, commented-out live
   code preserved in git, unexplained history or attribution, short-file
   banners and obsolete TODOs.

### Workarounds

Judge each hack with its code. Preserve security and protocol checks and
name the rule. Establish support from lockfiles, `engines`, browserslist
and CI. A local installation proves only one version.

- Local cause → refactor the root cause. If too large, keep the code and
  rewrite the comment with cause and ticket.
- External cause on any supported version → keep code and document cause.
- Proven gone across all supported versions → delete code and comment.
- Uncertain → leave untouched and name the missing evidence.

Account for every comment by verdict or reason unreviewed. At scale sample
to identify patterns, but read every proposed deletion in context and
trace history for hacks, TODOs and apparently stale claims.

## 3. Present the plan

In the user's language, give reviewed counts by area and verdict, separate
sample estimates and coverage gaps. Use this order for the plan.

1. Workarounds grouped by shared fix, then other refactors in the same format.
   Use a table with one row per item.
   `path:line | cause | code action | comment action | S/M/L | behaviour change | safety check`
2. Deletions by pattern with counts and two or three examples each.
3. Rewrites with `path:line`, current and replacement text.
4. Kept patterns with reasons and examples, then tickets to file.

Ask which parts to apply.

## 4. Apply on approval

Recheck locations and content. Return moved or changed items to unreviewed.
Leave user-modified files untouched. In a dirty tree run file-writing tools
in a copy including current edits and each applied batch, or ask first.

Run formatter in check mode, lint, types, tests and affected comment readers
once before editing and after every batch. Compare against that baseline.

1. Delete one pattern per batch, then rewrite. Verify only approved comments
   changed. Allow only explicitly approved documentation output changes.
   For any other difference, even a new pass, isolate and restore the
   responsible comment.
2. Separate each refactor and workaround removal. Add a test for the case
   it handled. Require that test to pass and fix or revert other regressions.

Commit only on request or per project workflow. Report applied items,
skips with reasons and unavailable checks. Only tested code changes and
explicitly approved docs output may differ as intended.

Offer a rule for `AGENTS.md` or `CLAUDE.md` based on Keep examples, including
tool syntax and ticketed TODOs. Add it only with consent.
