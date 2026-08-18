# charles-claude-skills

Personal collection of Claude Code agent skills, distributed to every machine through a single
GitHub-hosted plugin marketplace. This repo is **both** the marketplace and its only plugin.

- Repo: https://github.com/CharlesXavier1126/charles-claude-skills
- Marketplace name: `charles-claude-skills`
- Plugin name: `charles-claude-skills` → install id `charles-claude-skills@charles-claude-skills`

| Skill | Invocation | Needs |
|---|---|---|
| `doc-refiner` | `/doc-refiner --doc <path> --repo <path>` | nothing |
| `frontend-beautify` | `/frontend-beautify "<abs path to brief>" [--human-decision]` | Playwright MCP; API keys in the **target repo's** `.env` |

For more usage details, full reference like frontmatter rules, per-skill setup, gotchas, check this doc: [docs/USAGE.md](docs/USAGE.md).

---

## Pushing is only half the loop

**Claude Code does not auto-pull skill changes.** Each machine pins its install to a specific
commit SHA and stays there until you explicitly update it. Pushing to `main` publishes the change;
it does not deliver it.

So after every push, on **each machine** that should get the change:

```sh
claude plugin marketplace update charles-claude-skills
claude plugin update charles-claude-skills@charles-claude-skills
```

Then **restart Claude Code** — skills are resolved at startup, so a running session will not see the
new skill even after a successful update.

The equivalent from inside a session is `/plugin`, which drives the same two steps through the UI.

### Why both commands

They touch different things, and running only the first is the usual reason an update "didn't work":

| Command | Updates | Location |
|---|---|---|
| `marketplace update` | the marketplace clone — the catalog Claude reads to *discover* plugins | `~/.claude/plugins/marketplaces/charles-claude-skills/` |
| `plugin update` | the installed plugin — the copy Claude actually *loads skills from* | `~/.claude/plugins/cache/charles-claude-skills/…/<sha>/` |

`marketplace update` alone refreshes the catalog while the installed copy stays pinned to the old
commit, so the new skill remains invisible.

### Verifying an update landed

```sh
cat ~/.claude/plugins/installed_plugins.json     # version / installPath / gitCommitSha → new SHA?
ls ~/.claude/plugins/cache/charles-claude-skills/charles-claude-skills/*/skills/
```

The second command should list every skill folder. If a skill is on GitHub but missing there, the
machine is still on an old commit.

## Install on a new machine

```
/plugin marketplace add CharlesXavier1126/charles-claude-skills
/plugin install charles-claude-skills@charles-claude-skills
```

Or write it into `~/.claude/settings.json` directly, which enables the plugin user-wide so every
repo on the machine gets the skills:

```json
{
  "extraKnownMarketplaces": {
    "charles-claude-skills": {
      "source": { "source": "github", "repo": "CharlesXavier1126/charles-claude-skills" }
    }
  },
  "enabledPlugins": {
    "charles-claude-skills@charles-claude-skills": true
  }
}
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter:

   ```markdown
   ---
   name: my-skill
   description: What this skill does AND when Claude should use it.
   ---
   ```

   `description` is what Claude matches on to auto-invoke the skill — state both *what* and *when*.

2. Commit and push. `marketplace.json` needs no edit: it lists one plugin sourced from `"./"`, so
   new `skills/` folders are picked up automatically.
3. Run the update loop above on each machine, and restart.

## Layout

```
charles-claude-skills/
├── .claude-plugin/
│   ├── plugin.json        ← makes this repo a PLUGIN
│   └── marketplace.json   ← makes this repo a MARKETPLACE
├── skills/
│   ├── doc-refiner/SKILL.md
│   └── frontend-beautify/
│       ├── SKILL.md
│       ├── tools/         ← scripts the skill runs
│       └── reference/     ← templates the skill copies
├── docs/USAGE.md
└── README.md
```

## Gotchas

- **Push means release.** Whatever is on `main` is what every machine pulls on its next update. Do
  work-in-progress on a branch.
- **Repo is public.** No secrets, tokens, or private paths in skill files.
- **`enabledPlugins` key is `<plugin>@<marketplace>`**, hence the doubled
  `charles-claude-skills@charles-claude-skills`. Skill names never appear in settings — they ride
  inside the plugin.
- **A skill that "never triggers"** usually has a missing or vague `description`. That is not an
  error; the skill just loses auto-invocation and only responds to `/name`.
