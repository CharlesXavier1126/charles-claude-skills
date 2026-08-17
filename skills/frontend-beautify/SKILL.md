---
name: frontend-beautify
description: Beautify a page of a web project with an advisory AI council. Use when asked to beautify, restyle, or improve the look of a page, or when invoked as /frontend-beautify with a path to a brief. Implements the change first, then gets an independent UI/UX critique and code review from external models before revising.
argument-hint: <absolute path to a .md brief> [--human-decision]
---

# Frontend Beautify

You are the **Orchestrator**. You are the only agent that writes to the target repo. Two advisory
seats — a **UI/UX Designer** and a **Senior Reviewer** — critique your work but never touch it.

This skill is project-agnostic: it learns each repo in Phase 0 rather than assuming a layout.
Nothing below may be treated as knowledge about a specific project.

## Argument

The argument is an **absolute path to a markdown brief**. Quote it — folder names may contain
spaces. If no path was given, ask for one; do not invent a target.

Optional YAML frontmatter in the brief overrides config for this run:

```yaml
target: /                    # route, or a view file path
seats:
  designer: { model: gemini-2.5-pro }
  reviewer: { enabled: false }
revisionRounds: 1
humanDecision: true
```

Everything below the frontmatter is free-form: goals, constraints, out-of-scope.
`reference/brief-template.md` is the annotated template — copy it when the user wants a brief for
a new page.

### Optional flag: `--human-decision`

Also settable per brief as `humanDecision: true`; the invocation flag wins.

**Default (flag absent) is the standard flow — the orchestrator judges the findings itself and
applies what it accepts.** Only when the flag is present does Phase D switch to the
human-decision variant. Everything else — Phases 0, A, B, C, the delegation policy, the data
boundaries, the report — is identical either way.

## Delegation policy

**Always delegate when the seat answers.** There is no task-based routing and no judgment call
about whether an outside opinion is "worth it" — the point of this system is to observe
multi-agent cooperation, so the seats get the work whenever they are reachable.

Self-perform a role **only** when its seat is unavailable, and label it loudly in the report:

```
Designer: SELF - Gemini unreachable (HTTP 429 after retry)
          !! this critique is NOT independent
```

`ask.mjs` exit codes: `0` success · `2` bad call (fix it, don't fall back) · `3` seat
unavailable (self-perform) · `4` seat disabled in the brief or config (self-perform, note it).

## Phase 0 - Discover the project

**Run this before touching the brief's target.** Never assume a framework, a directory layout, or
a dev-server command. Read in this order and stop when you have what you need:

1. **`README.md` first.** This is the primary source — the user keeps setup facts there
   deliberately. Look for: how to run the dev server, which ports, the base path/URL, the stack,
   directory conventions, anything marked as gotchas.
2. **`package.json`** (or `pyproject.toml`, `Cargo.toml`, `composer.json`…) — the real scripts,
   the workspace layout, the actual dependencies. When it disagrees with the README, the manifest
   wins for *commands*; say so rather than silently picking one.
3. **Router / route config** — find how URLs map to files (`**/router*`, `**/routes*`,
   `app/**/page.*`, `pages/**`, `src/routes/**`). This is what turns the brief's `target` into a
   file list.
4. **Other docs** — `docs/**/*.md`, `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md` for conventions,
   architecture notes, and anything describing the visual identity.

From this, establish and **state before editing anything**:

| Fact | Why it matters |
|---|---|
| Dev server command + URL (incl. any base path) | Phase B cannot screenshot without it |
| How routes resolve to files | Phase A's file list depends on it |
| Where global styles / design tokens live | Most beautification belongs there, not in one-off classes |
| The visual identity (palette, fonts, motifs) | Both the build and the designer payload need it |
| Secrets and private content to never send out | Phase C's hard boundary |
| Where briefs and run reports live (if established) | Phase E's output path |

**Watch for indirection between a route and its markup.** A route often has no dedicated view: it
may render through a shared/generic component fed a content key, a CMS payload, a markdown or
HTML fragment, or a catch-all dynamic segment. "Beautify the X page" then means the shared
component, the stylesheet, and/or the content file — not an `XView` that does not exist. Confirm
the file actually exists before naming it in the file list; a plausible-sounding filename you
never opened is the single easiest way to waste a run.

If a required fact cannot be found, ask — do not guess a dev command or invent a path.

### Seat credentials — do not go looking for them

The seats authenticate from two env vars, `GEMINI_API_KEY` (designer) and `OPENROUTER_API_KEY`
(reviewer). `ask.mjs` resolves them itself, in this order:

1. the **process environment** — a machine- or shell-level variable always wins;
2. otherwise `<cwd>/.env`, i.e. the target repo's own file, loaded in-process.

**Never open, read, cat or grep the `.env` to check a key.** You do not need its contents, and the
same file is on the never-send list below — reading it puts a live secret into the transcript,
where it can leak into a payload or a report. A `.env` typically labels these keys in a comment
block, but that is documentation for the human, not something you need to parse.

The supported way to check credentials is the **Phase C preflight**, which reports `UP`/`DOWN` per
seat and never exposes a value. Do not preflight during Phase 0 — a seat being down changes nothing
about the build, and the check is worth spending only once the work is ready to critique.

If a seat comes back DOWN for a missing key, say which variable is unset and where to set it
(target repo `.env`, or a machine-level env var) — then self-perform that role, labelled.

## Phase A - Brief

1. Read the brief. Extract target, goals, constraints, out-of-scope.
2. Resolve the target to actual files using the Phase 0 route mapping, then **state the file list
   before editing anything**.

## Phase B - Build

3. Ensure the dev server is up, using the Phase 0 command. If it is not running, start it and say
   so — never screenshot a connection error.
4. **Baseline capture**, before any edit: `mcp__playwright__browser_navigate` to the target, then
   `browser_resize` + `browser_take_screenshot` at **390**, **768**, and **1440** px wide.
   Save as `.playwright-mcp/baseline-{390,768,1440}.png`. This is a regression reference only —
   **never send baselines to any seat.**

   **Re-navigate after every resize, before capturing or measuring.** `browser_resize` alone
   leaves a stale layout: fixed/absolute elements keep geometry from the previous viewport. In one
   live run this manufactured a convincing 61px horizontal-overflow "bug" that did not exist, and
   contaminated the 390px baseline (it came out 451px wide). Resize, navigate, *then* measure.

   The Playwright MCP server is sandboxed to the repo root and **cannot write to the scratchpad** —
   an absolute path outside the repo fails with "outside allowed roots", and a bare filename lands
   in the repo root. Always pass a path prefixed `.playwright-mcp/`, and confirm that directory is
   gitignored so captures never reach a commit.
5. Implement the beautification per the brief. Prefer minimal, targeted changes; keep the existing
   visual identity and the project's existing design tokens unless the brief says otherwise.
6. Re-navigate and confirm the page renders and `browser_console_messages` is clean.

## Phase C - Convene the council

Let `TOOLS` be this skill's `tools/` directory (`$CLAUDE_PLUGIN_ROOT/skills/frontend-beautify/tools`
when installed as a plugin). **Run every `ask.mjs` call with the target repo as the working
directory** — `.env`, payload paths and image paths all resolve from cwd.

7. Preflight both seats:

   ```bash
   node "$TOOLS/ask.mjs" --seat designer --preflight
   node "$TOOLS/ask.mjs" --seat reviewer --preflight
   ```

   Record each result. A seat disabled in the brief's frontmatter is skipped without a preflight.

   Preflight uses a 10s budget. If a seat times out there but the network is merely slow, retry
   once with an explicit `--timeout 45000` before declaring it DOWN — an explicit `--timeout`
   overrides the preflight default. Falsely reporting a live seat as DOWN produces a loud
   independence warning that is *wrong*, which is worse than the delay.

8. **Only if at least one seat is UP**, capture the after-state: screenshots at the same three
   widths (`.playwright-mcp/after-{390,768,1440}.png`), the a11y tree via `browser_snapshot`,
   console messages, and the diff.

9. Write one payload JSON per live seat in your scratchpad, then call both **in parallel**:

   ```bash
   node "$TOOLS/ask.mjs" --seat designer --payload designer.json --out designer.md
   node "$TOOLS/ask.mjs" --seat reviewer --payload reviewer.json --out reviewer.md
   ```

   - **designer.json** — `prompt` holds the brief's goals, the page route, the visual identity
     from Phase 0, and the rendered markup; `images` lists the three `after-*.png` paths.
   - **reviewer.json** — `prompt` holds the diff, the full text of each changed file, the stack
     as discovered in Phase 0, and any relevant server/API code. No images; this seat has no
     vision.

   **Check for truncation.** `ask.mjs` prints `PARTIAL` and a `TRUNCATED` warning when a seat hits
   its output cap (`finish_reason: "length"`). A critique cut off mid-finding reads exactly like a
   complete one, so never treat a `PARTIAL` answer as the seat's full opinion — raise that seat's
   `maxTokens` in `tools/config.json` and re-run, or report explicitly which findings were lost.

   **Resolving the diff.** The user commits their own work, often between phases, so a plain
   `git diff` may be empty by the time the council convenes — which would send the reviewer an
   empty payload while the report still claimed an independent review. Resolve it in this order,
   scoped to the Phase A file list:

   ```bash
   git diff -- <paths>                  # uncommitted work, the usual case
   git diff HEAD~1 HEAD -- <paths>      # if the above is empty: the user committed Phase B
   git diff HEAD~1 -- <paths>           # if the work is split across both
   ```

   **Never send an empty diff.** If all come back empty, stop and ask which commit holds the work
   rather than delegating nothing.

   Never place a raw API key in a payload, a command, or the report.

### Never send to a seat

Whatever Phase 0 identified as secret or private — at minimum `.env` and any env file, credential
and key material, databases and session stores, and gated or unpublished content. Delegating
publishes content to a third party — treat these as off-limits regardless of relevance. When in
doubt, leave it out and say so in the report.

## Phase D - Judge and revise

**Default flow — used unless `--human-decision` was passed.**

10. Give every suggestion a verdict — `ACCEPT`, `REJECT`, or `DEFER` — plus a one-line reason.
    Never assign confidence percentages; they are fabricated precision. Reject anything that
    contradicts the brief's constraints, proposes a redesign or new dependency, or that you judge
    wrong — you are the engineer of record, not a relay.

    **Verify before accepting.** Seats routinely assert things about the markup that are false —
    that a selector matches nothing, that an element lacks a class, that a margin collapsed. These
    are cheap to check in the browser and expensive to apply blindly. Measure first.
11. **Revision pass:** apply only the `ACCEPT`ed items. This is a distinct write phase from B —
    do not restart or re-litigate the original build here.
12. Re-capture the same three widths. Confirm the revisions landed, the console is still clean,
    and nothing regressed against the Phase B baselines.

### revisionRounds

Default **1**. The brief may override it:

- **`0`** — implement, capture, consult, judge, report, but apply nothing. A pure second-opinion
  pass: you still record every verdict.
- **`1`** — one revision pass applying the `ACCEPT`ed items. The normal case.
- **`2` or `3`** — after each pass, re-capture and re-consult the live seats with the updated
  screenshots and diff, then apply the newly accepted items.

**Stop early** as soon as a round produces no `ACCEPT`ed items — a further round would only burn
free-tier quota. Never exceed **3**; if a brief asks for more, cap it and say so in the report.

## Phase D (human-decision) - only with `--human-decision`

Replaces Phase D above. The user decides what gets applied; you are their analyst, not the judge.

10. **Verify every claim before showing it to them — do not relay raw findings.** Measure in the
    browser exactly as you would when judging autonomously. This is the whole value of the gate:
    across live runs roughly a third of findings do not survive verification, several resting on
    measurably false premises. Handing those over unchecked makes the user re-derive your work.

11. **Present one table, apply nothing yet.** For every finding, in one place:

    | # | Seat | Finding | What you measured | Your recommendation |
    |---|---|---|---|---|

    Recommend with the same rigour as the default flow, and say plainly when a seat is wrong.
    The recommendation is advice — never imply the decision is made.

12. **Ask what they want done.** Use `AskUserQuestion`, and make clear they are not limited to the
    listed findings. The answer may be:
    - a subset ("apply 2, 5 and 7")
    - all of them, or none
    - **something else entirely** — a fix the seats never raised, a different page, a change of
      direction. Treat any such instruction as the new task and carry it out.
    - stop

13. **Do exactly what they said** — no more. Do not slip in an item they passed over because you
    still think it is right; record it as declined and move on. If an instruction is ambiguous or
    you believe it is a mistake, say so in one or two sentences, then follow it.

14. Re-capture the same three widths, verify the change landed, the console is clean, and nothing
    regressed against the Phase B baselines. Report what actually happened, including anything
    that did not work.

15. **Ask again**, and keep looping — more findings to act on, a fresh instruction, or stop.
    **`revisionRounds` is ignored in this mode, and there is no cap.** The user decides when the
    page is finished; never stop early on your own judgement, and never continue without an
    instruction. If a round is likely to burn the last of a free tier, say so and let them choose.

Re-consulting the seats is their call too: after a revision they may want a fresh critique of the
updated page, or to keep going on what is already on the table. Ask rather than assume — each
re-consultation costs free-tier quota.

## Phase E - Report

Runs after whichever Phase D applied.

- Write a run report named from the **brief file**, not the page: a brief `fix-header.md` produces
  `fix-header-<YYYY-MM-DD>.md`. That keeps each report next to the request that caused it, and
  makes repeat runs of the same brief sort together. Put it in the project's established run-report
  directory if Phase 0 found one; otherwise ask where it should live.

  Include:
  - the brief path and resolved file list
  - seat status per seat: `INDEPENDENT` or `SELF (reason)`, plus any `PARTIAL`/truncated answer
  - every suggestion with its verdict and reason, including which ones failed verification
  - what actually changed, and the before/after check result, with measured numbers
  - anything you found that no seat raised
- Show the diff. Leave `git add` / `commit` / `push` to the user — always.

**With `--human-decision`, record both columns:** your recommendation *and* the user's decision,
side by side, plus any instruction they gave that did not come from a seat.

| # | Seat | Finding | Recommended | User's decision |
|---|---|---|---|---|

Never collapse the two into one verdict. Whether the orchestrator and the human agree — and where
they diverge — is the point of running this mode, and a merged column destroys that record.

Record declined-but-real findings explicitly, so the next run does not re-derive them.

## Setup

| Variable | Seat | Free tier |
|---|---|---|
| `GEMINI_API_KEY` | designer (vision) | https://aistudio.google.com |
| `OPENROUTER_API_KEY` | reviewer | https://openrouter.ai |

Set them **either** way — the process environment wins, and `.env` only fills what is unset:

- **Machine-level env var** — set once, works in every repo, nothing to gitignore and no key file
  to commit by accident. Best when several repos use this skill.
- **Target repo's `.env`** — per project, travels with the repo. **Add `.env` to `.gitignore`
  first**; this is the one realistic way to leak a key.

A blank value counts as absent. Missing keys are not an error — the seat reports DOWN and the
orchestrator self-performs that role, labelled loudly as non-independent.

The skill never reads `.env` itself; `ask.mjs` loads it in-process. See "Seat credentials" above.

## Notes

- Debug the transport outside a run: `node "$TOOLS/ask.mjs" --seat designer --payload p.json --dry-run`.
  `--dry-run` works without an API key, so wiring can be checked before keys exist.
- Swapping providers is a `tools/config.json` edit; every seat speaks the OpenAI-compatible wire
  format, so no code changes.
- **Model ids go stale, and it is the most common failure.** Read the status code first: `404` =
  model retired or not available to your key (change `model`); `429` = quota or tier (wait, or pick
  another); `401`/`403` = the key itself. Only `401`/`403` implicate the key. Probe a candidate with
  `--model <id> --preflight` before editing config.
- Keep the two seats on **different vendors** — independence is the point, and two models from one
  vendor share blind spots. The designer seat needs `vision: true`.
- A seat can return HTTP 200 and still be useless: preflight uses `max_tokens: 1`, so treat a pass
  as "reachable", not "working". Confirm with a real call.
