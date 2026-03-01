# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

This is the **Claude Code** open-source repository (`anthropics/claude-code`). Claude Code is Anthropic's agentic coding tool that runs in the terminal, IDEs, and on GitHub. This repo contains:

- **Plugins** — Official Claude Code plugins with commands, agents, hooks, and skills
- **Examples** — Hook and settings configuration examples for users and organizations
- **Scripts** — GitHub issue management automation (triage, deduplication, lifecycle)
- **GitHub Workflows** — CI/CD for issue triage, deduplication, auto-closing, and Claude Code Action integration
- **DevContainer** — Sandboxed development environment with firewall restrictions

The core Claude Code CLI is distributed as an npm package (`@anthropic-ai/claude-code`) and is **not** built from this repository. This repo is the public-facing companion for plugins, examples, issue tracking, and community interaction.

## Project Structure

```
.
├── .claude/
│   └── commands/            # Repo-level slash commands (commit-push-pr, dedupe, triage-issue)
├── .claude-plugin/
│   └── marketplace.json     # Plugin marketplace manifest listing all bundled plugins
├── .devcontainer/           # DevContainer config (Dockerfile, firewall, devcontainer.json)
├── .github/
│   ├── ISSUE_TEMPLATE/      # Bug report, feature request, documentation, model behavior templates
│   └── workflows/           # GitHub Actions (triage, dedupe, sweep, lifecycle, lock, etc.)
├── .vscode/
│   └── extensions.json      # Recommended VS Code extensions
├── Script/
│   └── run_devcontainer_claude_code.ps1  # Windows PowerShell DevContainer launcher
├── examples/
│   ├── hooks/               # Example PreToolUse hooks (bash command validator)
│   └── settings/            # Enterprise/org settings examples (lax, strict, bash-sandbox)
├── plugins/                 # Official Claude Code plugins (13 plugins)
│   ├── agent-sdk-dev/       # Agent SDK development kit
│   ├── claude-opus-4-5-migration/  # Model migration helper
│   ├── code-review/         # Automated PR code review
│   ├── commit-commands/     # Git commit/push/PR workflows
│   ├── explanatory-output-style/   # Educational output mode
│   ├── feature-dev/         # Structured feature development
│   ├── frontend-design/     # Frontend design guidance
│   ├── hookify/             # Custom hook creator
│   ├── learning-output-style/      # Interactive learning mode
│   ├── plugin-dev/          # Plugin development toolkit
│   ├── pr-review-toolkit/   # PR review agents
│   ├── ralph-wiggum/        # Iterative self-referential loops
│   └── security-guidance/   # Security pattern detection hook
├── scripts/                 # Issue management scripts (shell + TypeScript)
├── CHANGELOG.md             # Release changelog
├── LICENSE.md               # License
├── README.md                # Project readme
└── SECURITY.md              # Vulnerability disclosure info
```

## Plugin Architecture

Each plugin follows this standard structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Required: name, description, version, author
├── commands/                # Slash commands as markdown files (optional)
├── agents/                  # Specialized agent definitions (optional)
├── skills/                  # Agent skills (optional)
├── hooks/
│   └── hooks.json           # Hook definitions with matchers (optional)
├── .mcp.json                # MCP server configuration (optional)
└── README.md                # Plugin documentation
```

### Key conventions for plugins

- `plugin.json` must include `name`, `description`, `version`, and `author` fields
- Commands are markdown files with YAML frontmatter specifying `allowed-tools` and `description`
- Hooks use `hooks.json` with event types (`PreToolUse`, `PostToolUse`, `SessionStart`, `Stop`) and matchers
- Hook scripts reference `${CLAUDE_PLUGIN_ROOT}` for portable paths
- The marketplace manifest (`.claude-plugin/marketplace.json`) registers all plugins with metadata and categories

### Plugin categories

- `development` — Agent SDK, feature dev, frontend design, plugin dev, model migration, ralph-wiggum
- `productivity` — Code review, commit commands, hookify, PR review toolkit
- `learning` — Explanatory output style, learning output style
- `security` — Security guidance

## Scripts

### Issue management scripts (`scripts/`)

These scripts support the automated GitHub issue workflows:

| Script | Purpose |
|--------|---------|
| `gh.sh` | Restricted `gh` CLI wrapper — only allows `issue view`, `issue list`, `search issues`, `label list` with whitelisted flags. Scopes to current repo. |
| `edit-issue-labels.sh` | Adds/removes labels on issues. Validates labels exist in the repo. |
| `comment-on-duplicates.sh` | Posts duplicate-issue comments (max 3 duplicates). Hardcoded to `anthropics/claude-code`. |
| `auto-close-duplicates.ts` | Scheduled job to close confirmed duplicates. |
| `sweep.ts` | Enforces lifecycle timeouts (runs twice daily). |
| `lifecycle-comment.ts` | Posts lifecycle label explanations when labels are added. |
| `issue-lifecycle.ts` | Core lifecycle management logic. |
| `backfill-duplicate-comments.ts` | One-time backfill for duplicate comments. |

TypeScript scripts are run via `bun run scripts/<name>.ts`.

## GitHub Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `claude.yml` | `@claude` mentions in issues/PRs | Runs Claude Code Action for interactive assistance |
| `claude-issue-triage.yml` | Issue opened / commented | Auto-triages issues with labels via `/triage-issue` command |
| `claude-dedupe-issues.yml` | Issue opened / manual | Finds and marks duplicate issues via `/dedupe` command |
| `auto-close-duplicates.yml` | Daily schedule | Closes confirmed duplicate issues |
| `sweep.yml` | Twice daily | Enforces lifecycle timeouts on stale issues |
| `issue-lifecycle-comment.yml` | Issue labeled | Posts explanatory comments for lifecycle labels |
| `lock-closed-issues.yml` | Daily schedule | Locks closed issues after 7 days of inactivity |
| `issue-opened-dispatch.yml` | Issue opened | Dispatches event to internal tracking |
| `non-write-users-check.yml` | PRs touching `.github/` | Warns about `allowed_non_write_users` security changes |
| `remove-autoclose-label.yml` | Issue reopened | Removes autoclose labels on reopen |
| `log-issue-events.yml` | Various issue events | Analytics logging |
| `backfill-duplicate-comments.yml` | Manual | Backfills duplicate comments |

## Slash Commands (Repo-level)

Defined in `.claude/commands/`:

- **`/commit-push-pr`** — Creates a branch, commits, pushes, and opens a PR in one step
- **`/dedupe`** — Finds up to 3 likely duplicate issues for a given GitHub issue using parallel search agents
- **`/triage-issue`** — Triages issues by analyzing content and applying appropriate labels

These commands use `allowed-tools` frontmatter to restrict tool access for safety.

## DevContainer Environment

The DevContainer (`.devcontainer/`) provides a sandboxed Node.js 20 environment with:

- **Firewall restrictions** — Only allows outbound traffic to GitHub, npm registry, Anthropic API, Sentry, Statsig, and VS Code marketplace domains. All other traffic is blocked via iptables/ipset.
- **Pre-installed tools** — git, gh CLI, zsh, fzf, git-delta, jq, vim, nano
- **Claude Code** — Pre-installed globally via npm
- **VS Code extensions** — ESLint, Prettier, GitLens, Claude Code extension

Launch on Windows: `.\Script\run_devcontainer_claude_code.ps1 -Backend docker|podman`

## Development Conventions

### File formatting
- Line endings: LF (enforced via `.gitattributes`)
- Editor: Prettier as default formatter (devcontainer config)
- ESLint for linting with fix-on-save

### Git conventions
- Branch from `main`
- Use descriptive commit messages
- PRs should be created via `gh pr create`

### When adding new plugins
1. Follow the standard plugin directory structure
2. Include a comprehensive `README.md`
3. Add `plugin.json` in `.claude-plugin/` with full metadata
4. Document all commands, agents, and hooks
5. Register the plugin in `.claude-plugin/marketplace.json`
6. Update `plugins/README.md` table with the new entry

### When adding new scripts
- Shell scripts go in `scripts/` and must be `set -euo pipefail`
- TypeScript scripts use `bun` as the runtime (not `node`)
- GitHub wrapper scripts (`gh.sh`) enforce strict command whitelisting for security

### Security considerations
- The `gh.sh` wrapper prevents cross-repo access and restricts CLI subcommands
- `edit-issue-labels.sh` validates labels exist before applying
- `comment-on-duplicates.sh` validates issue numbers are numeric
- DevContainer firewall blocks all outbound traffic except explicitly allowed domains
- The `non-write-users-check` workflow flags PRs that modify `allowed_non_write_users`
- Never commit secrets or API keys — they are managed via GitHub Secrets

## Examples Directory

- `examples/hooks/` — Python hook example showing how to validate bash commands (e.g., redirect `grep` to `rg`)
- `examples/settings/` — Managed settings templates for enterprise deployments:
  - `settings-lax.json` — Disables bypass mode, blocks plugin marketplaces
  - `settings-strict.json` — All lax settings plus deny web tools, require bash approval, block user hooks/permissions
  - `settings-bash-sandbox.json` — Enforces bash sandboxing with restricted network access

## Useful Links

- [Official Documentation](https://code.claude.com/docs/en/overview)
- [Plugin System Documentation](https://docs.claude.com/en/docs/claude-code/plugins)
- [Setup Guide](https://code.claude.com/docs/en/setup)
- [Settings Reference](https://code.claude.com/docs/en/settings)
- [Hooks Documentation](https://docs.anthropic.com/en/docs/claude-code/hooks)
- [Discord Community](https://anthropic.com/discord)
- [Security Reports (HackerOne)](https://hackerone.com/anthropic-vdp)
