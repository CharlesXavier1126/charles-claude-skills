# charles-claude-skills — Usage Manual

Personal collection of Claude Code agent skills (currently `doc-refiner`), shared across all repos via a single GitHub-hosted plugin marketplace.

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
│   └── doc-refiner/
│       └── SKILL.md       ← one folder per skill
└── docs/
    └── USAGE.md           ← this file
```

- `marketplace.json` lists a single plugin whose `source` is `"./"` — i.e. "the plugin is this very repo". Adding a second skill never requires touching `marketplace.json`; just add another `skills/<name>/SKILL.md` folder.
- When a machine registers this marketplace, Claude Code clones the repo to `~/.claude/plugins/marketplaces/charles-claude-skills/` and auto-pulls it shortly after each startup.
- **Versioning is by commit SHA.** There is deliberately no `version` field in `plugin.json` or in the marketplace entry. Claude Code therefore treats *every commit* as a new plugin version, so every push propagates automatically to all machines.

## Workflow: updating a skill

```
edit skill → commit → push → done
```

That's the whole workflow. No version number is written anywhere, ever.

Consuming machines pick up the change:
- **automatically** shortly after their next Claude Code startup (background `git pull` of the marketplace), or
- **immediately** by running `/plugin marketplace update charles-claude-skills`.

### Adding a brand-new skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter (see below).
2. Commit and push. Nothing else — no marketplace entry, no version bump.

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

## Hints & gotchas

- **Don't reintroduce a `version` field** — not in `plugin.json`, not in the plugin's `marketplace.json` entry. The moment a `version` string exists in either place, updates pin to it and pushes silently stop propagating until you bump the string. Absence of the field is what makes commit-SHA auto-versioning work.
- **Push means release.** Whatever is on `main` is what every machine runs. Don't push half-finished skill edits to `main`; do work-in-progress on a branch and merge when ready.
- **`enabledPlugins` key format** is `<plugin-name>@<marketplace-name>` — here both happen to be `charles-claude-skills`, giving the slightly odd-looking `charles-claude-skills@charles-claude-skills`. The skill name (`doc-refiner`) never appears in settings; skills ride along inside the plugin.
- **A missing `description` in SKILL.md frontmatter** doesn't error — the skill just silently loses auto-invocation and shows its bare name in listings. Check the frontmatter first when a skill "never triggers".
- **Marketplace state is per-user, not per-repo** — stored in `~/.claude/plugins/known_marketplaces.json`. Removing a repo from disk doesn't uninstall anything.
- **Repo is public** — anyone can read these skills. Don't put secrets, tokens, or private paths into skill files.
