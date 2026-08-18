# charles-claude-skills — Usage Manual

Personal collection of Claude Code agent skills (currently `doc-refiner` and `frontend-beautify`), shared across all repos via a single GitHub-hosted plugin marketplace.

- Repo: https://github.com/CharlesXavier1126/charles-claude-skills
- Marketplace name: `charles-claude-skills`
- Plugin name: `charles-claude-skills` (the repo is both the marketplace and its only plugin)

---

## How the marketplace mechanism works

Claude Code plugins are distributed through *marketplaces* — git repos containing a catalog file. This repo plays **both roles at once**:

```
charles-claude-skills/
├── .claude-plugin/
│   ├── plugin.json        ← makes this repo a PLUGIN (name, description)
│   └── marketplace.json   ← makes this repo a MARKETPLACE (catalog of plugins)
├── skills/
│   ├── doc-refiner/
│   │   └── SKILL.md       ← one folder per skill
│   └── frontend-beautify/
│       ├── SKILL.md
│       ├── tools/         ← bundled scripts the skill runs (ask.mjs + config.json)
│       └── reference/     ← templates the skill copies for the user
└── docs/
    └── USAGE.md           ← this file
```

- `marketplace.json` lists a single plugin whose `source` is `"./"` — i.e. "the plugin is this very repo". Adding a second skill never requires touching `marketplace.json`; just add another `skills/<name>/SKILL.md` folder.
- When a machine registers this marketplace, Claude Code clones the repo to `~/.claude/plugins/marketplaces/charles-claude-skills/`, and *separately* copies the plugin into `~/.claude/plugins/cache/charles-claude-skills/charles-claude-skills/<sha>/`. The cache copy is what skills are loaded from.
- **Versioning is by commit SHA.** There is deliberately no `version` field in `plugin.json` or in the marketplace entry, so every commit is a distinct plugin version. This means new installs always resolve to the tip of `main` — it does **not** mean existing installs follow it.

## Workflow: updating a skill

```
edit skill → commit → push → update each machine → restart Claude Code
```

**Pushing does not deliver a change.** Each machine records the commit SHA it installed in `~/.claude/plugins/installed_plugins.json` and stays pinned there until told otherwise. Consuming machines pick up the change only when you run:

```sh
claude plugin marketplace update charles-claude-skills          # refresh the catalog clone
claude plugin update charles-claude-skills@charles-claude-skills # move the install to the new SHA
```

then restart Claude Code — skills are resolved at startup, so a running session will not see a newly added skill even after a successful update. `/plugin` does the same two steps interactively.

Running only the first command is the classic failure: the catalog advances while the installed copy stays pinned, so the new skill never appears.

`installed_plugins.json` is maintained **by** `claude plugin update` — never hand-edit it as part of this workflow.

### Adding a brand-new skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter (see below).
2. Commit and push — no marketplace entry, no version bump.
3. Run the two update commands above on each machine, and restart.

### SKILL.md frontmatter (required)

Every `SKILL.md` must start with a YAML frontmatter block:

```markdown
---
name: my-skill
description: What this skill does AND when Claude should use it.
allowed-tools: Read Glob Grep Write
---

# my-skill
...instructions...
```

- `description` is what Claude Code uses to decide **when to auto-invoke** the skill — always include both *what* it does and *when* to use it. Without it, the skill only works via manual `/name` invocation.
- `allowed-tools` (optional) lists tools the skill may use without permission prompts during the invoking turn. It must be in the frontmatter — written as a markdown section it does nothing.

## Workflow: using the skills in any repo

Nothing per-repo is needed — the plugin is enabled **user-wide** via `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "charles-claude-skills": {
      "source": {
        "source": "github",
        "repo": "CharlesXavier1126/charles-claude-skills"
      }
    }
  },
  "enabledPlugins": {
    "charles-claude-skills@charles-claude-skills": true
  }
}
```

With that in place, every repo on the machine gets the skills automatically. On a **new machine**, either copy that block into `~/.claude/settings.json`, or run the interactive equivalent once:

```
/plugin marketplace add CharlesXavier1126/charles-claude-skills
/plugin install charles-claude-skills@charles-claude-skills
```

To make the skills available to **collaborators of one specific repo** instead, put the same JSON block in that repo's `.claude/settings.json` and commit it — anyone who clones and trusts the folder gets prompted to install.

### Invoking a skill

- Automatic: Claude invokes it when a task matches the skill's `description`.
- Manual: type `/doc-refiner --doc <path> --repo <path>` (skill names come from the folder name under `skills/`).

Current skills:

| Skill | Invocation | Needs |
|---|---|---|
| `doc-refiner` | `/doc-refiner --doc <path> --repo <path>` | nothing |
| `frontend-beautify` | `/frontend-beautify "<abs path to brief>" [--human-decision]` | Playwright MCP; API keys in the **target repo's** `.env` (see below) |

### frontend-beautify: per-repo setup

The skill is project-agnostic — it discovers each repo at run time, reading `README.md` **first**,
then `package.json`, the router, and other docs. Keeping dev-server commands, ports, base paths and
directory conventions in the target repo's `README.md` is what makes that discovery reliable.

The only per-repo setup is API keys, in that repo's gitignored `.env`:

```
GEMINI_API_KEY=...        # designer seat (vision) - https://aistudio.google.com
OPENROUTER_API_KEY=...    # reviewer seat          - https://openrouter.ai
```

Keys are read from the **working directory**, not from the plugin, so run it with the target repo
as cwd. A missing key is not an error — that seat reports DOWN and Claude self-performs the role,
labelled loudly as non-independent in the run report.

Swapping models or providers is an edit to `skills/frontend-beautify/tools/config.json`; every seat
speaks the OpenAI-compatible wire format, so no code changes. Model ids go stale often — probe a
candidate with `--model <id> --preflight` before committing the change.

## Hints & gotchas

- **Don't reintroduce a `version` field** — not in `plugin.json`, not in the plugin's `marketplace.json` entry. With no `version`, `claude plugin update` resolves to the tip of `main`; add one and it resolves to that string instead, so updates stop moving until you bump it. Absence of the field is what keeps the update command pointed at latest.
- **Push means release.** Whatever is on `main` is what every machine gets on its next update. Don't push half-finished skill edits to `main`; do work-in-progress on a branch and merge when ready.
- **A skill missing after an update** is almost always a machine still on an old commit. Check with `ls ~/.claude/plugins/cache/charles-claude-skills/charles-claude-skills/*/skills/` — if the folder isn't listed there, the update didn't land or Claude Code wasn't restarted.
- **`enabledPlugins` key format** is `<plugin-name>@<marketplace-name>` — here both happen to be `charles-claude-skills`, giving the slightly odd-looking `charles-claude-skills@charles-claude-skills`. The skill name (`doc-refiner`) never appears in settings; skills ride along inside the plugin.
- **A missing `description` in SKILL.md frontmatter** doesn't error — the skill just silently loses auto-invocation and shows its bare name in listings. Check the frontmatter first when a skill "never triggers".
- **Marketplace state is per-user, not per-repo** — stored in `~/.claude/plugins/known_marketplaces.json`. Removing a repo from disk doesn't uninstall anything.
- **Repo is public** — anyone can read these skills. Don't put secrets, tokens, or private paths into skill files.
