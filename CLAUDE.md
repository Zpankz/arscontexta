# CLAUDE.md — Ars Contexta

Conversational derivation engine that generates agent-native memory architecture from natural conversation. Claude Code plugin (v0.8.0, MIT).

## Repository Overview

This is a **Claude Code plugin**, not a standard application. It has no build system, package manager, or compiled output. The entire codebase is markdown files, YAML, JSON configs, and bash scripts that Claude Code loads at runtime.

The plugin generates personalized knowledge management systems ("vaults") through a conversational onboarding flow. Every architectural decision traces to one of 249 bundled research claims.

## Project Structure

```
arscontexta/
├── .claude-plugin/          # Plugin manifest + marketplace listing
├── agents/                  # Subagent definitions (1 file: knowledge-guide.md)
├── generators/              # CLAUDE.md template + 17 composable feature blocks
│   ├── claude-md.md         # Main generation template
│   └── features/            # Composable blocks assembled per-config
├── hooks/                   # Hook config (hooks.json) + 5 bash scripts
│   ├── hooks.json           # Event→script mappings
│   └── scripts/             # vaultguard, session-orient, write-validate, auto-commit, session-capture
├── methodology/             # 249 research claim files (flat, prose-titled)
├── platforms/               # Platform-specific generation adapters
│   ├── claude-code/         # Hook templates, generator docs
│   └── shared/              # Cross-platform references
├── presets/                 # 3 pre-validated configs (research, personal, experimental)
├── reference/               # Core specs, kernel, templates, test fixtures
│   ├── kernel.yaml          # 15 universal primitives (the invariant core)
│   ├── three-spaces.md      # self/ + notes/ + ops/ architecture spec
│   ├── methodology.md       # Universal methodology reference
│   ├── claim-map.md         # Topic→claim navigation
│   ├── templates/           # 9 note templates
│   └── test-fixtures/       # 5 derivation test scenarios
├── scripts/                 # Dev utilities (sync-thinking.sh)
├── skill-sources/           # 16 generated command templates (deployed to user vaults)
└── skills/                  # 10 plugin-level commands (always available)
```

## Key Concepts

### Plugin vs. Generated Vault

- **Plugin** (`skills/`, `hooks/`, `agents/`): Always available after install. Lives in the plugin directory.
- **Generated vault** (user's workspace): Created by `/arscontexta:setup`. Contains `self/`, `notes/` (domain-named), `ops/`, templates, hooks, and skills copied from `skill-sources/`.

### 15 Kernel Primitives (`reference/kernel.yaml`)

Every generated system must include these. The kernel is constant; the derivation engine varies everything above it. Primitives include: markdown-yaml frontmatter, wiki-links as graph edges, MOC hierarchy, tree injection, description field, topics footer, schema enforcement, self-space (configurable), session rhythm, semantic search (configurable), unique addresses, discovery-first design, operational learning loop, task stack, and methodology folder.

### Three-Space Architecture (`reference/three-spaces.md`)

| Space | Purpose | Growth Pattern |
|-------|---------|----------------|
| `self/` | Agent persistent mind (identity, methodology, goals) | Slow (tens of files) |
| `notes/` | Knowledge graph (domain-named, e.g., `claims/`, `reflections/`) | Steady |
| `ops/` | Operational coordination (queue, sessions, observations) | Fluctuating |

### Eight Configuration Dimensions

Atomicity, Organization, Linking, Processing, Session, Maintenance, Search, Automation — each scored 0-1 and mapped to research claims via `reference/dimension-claim-map.md`.

### Vocabulary Transforms (`reference/vocabulary-transforms.md`)

Universal terms map to domain-specific vocabulary. "notes" becomes "claims" (research), "reflections" (therapy), "decisions" (PM), etc. Skills read vocabulary from `ops/derivation-manifest.md` at runtime.

## File Conventions

### Skill Structure (`skills/` and `skill-sources/`)

Every skill is a directory with two files:

- **`skill.json`**: Metadata — name, description, version, context (`fork`/`inline`), model (`opus`/`sonnet`), allowed-tools, argument-hint.
- **`SKILL.md`**: The prompt. Step 0 always reads `ops/derivation-manifest.md` for vocabulary, then `ops/config.yaml` for config. Has fallback defaults if files are missing. Ends with an `EXECUTE NOW` section.

Model selection: `sonnet` for mechanical/routine tasks (help, setup phases), `opus` for quality-sensitive reasoning (ask, health, architect, tutorial, and all generated skills).

### Methodology Files (`methodology/`)

249 flat markdown files. Filenames are prose propositions (e.g., `LLM attention degrades as context fills.md`). Each has YAML frontmatter with metadata. These back every configuration decision.

### Generator Feature Blocks (`generators/features/`)

17 composable markdown blocks. Each contains a `Context File Block` section that gets composed into the user's generated CLAUDE.md based on preset and dimension values.

### Hook Scripts (`hooks/scripts/`)

Bash scripts invoked by `hooks.json`. All scripts call `vaultguard.sh` first, which checks for a `.arscontexta` marker file to confirm the workspace is a vault. Scripts use `jq` when available with `grep` fallbacks.

### Presets (`presets/`)

| Preset | Key Traits |
|--------|-----------|
| `research` | High atomicity (0.8), semantic search on, self-space off, neutral-analytical personality |
| `personal` | Moderate atomicity (0.5), self-space on, warm-supportive personality |
| `experimental` | All dimensions null (user-chosen), everything negotiable |

Each preset directory contains `preset.yaml`, `categories.yaml`, `vocabulary.yaml`, and `starter/` MOCs.

## Development Workflow

### Installing for Development

```bash
# Add local directory as marketplace source
/plugin marketplace add ~/path-to-arscontexta

# Install
/plugin install arscontexta@agenticnotetaking

# After changes, reinstall
/plugin uninstall arscontexta@agenticnotetaking
/plugin install arscontexta@agenticnotetaking
```

### Syncing Research Claims

```bash
VAULT_PATH=/path/to/vault ./scripts/sync-thinking.sh
# Supports --dry-run
```

### Key Files for Contributors

| File | Why It Matters |
|------|---------------|
| `reference/kernel.yaml` | 15 invariant primitives — the constitutional layer |
| `skills/setup/SKILL.md` | The derivation engine — most complex single file |
| `generators/claude-md.md` | CLAUDE.md generation template |
| `generators/features/*.md` | Composable feature blocks |
| `skill-sources/*/SKILL.md` | Generated command templates |
| `reference/use-case-presets.md` | Full preset documentation |
| `hooks/hooks.json` | Event→script hook configuration |

## External Dependencies

| Tool | Required | Purpose |
|------|----------|---------|
| Claude Code v1.0.33+ | Yes | Plugin host |
| `tree` | Yes | Workspace structure injection in hooks |
| `ripgrep` (`rg`) | Yes | YAML queries, schema validation, graph analysis |
| `jq` | Recommended | JSON parsing in hooks (grep fallback exists) |
| `git` | Yes | Auto-commit and session capture hooks |
| `qmd` (`@tobilu/qmd`) | Optional | Semantic/vector search over notes |

## Testing and Validation

There is no automated test suite. Validation is done through:

- **`reference/validate-kernel.sh`**: Shell script that checks kernel primitive compliance.
- **`reference/derivation-validation.md`**: 9 derivation tests (e.g., self-derivation reproducing actual vault from "research & academic" input).
- **`reference/test-fixtures/`**: 5 test scenarios — `research-minimal.md`, `therapy-full.md`, `novel-domain-gaming.md`, `multi-domain.md`, `edge-case-constraints.md`.
- **`/arscontexta:health`**: Runtime diagnostic (8 categories: schema, orphans, links, descriptions, three-space boundaries, throughput, stale notes, MOC coherence).

## Architecture Invariants

These must not be violated when making changes:

1. **Kernel is constant.** The 15 primitives in `kernel.yaml` are invariant. The derivation engine varies everything above the kernel, never the kernel itself.
2. **No content deletion.** `/reseed` and `/refactor` never delete user content.
3. **Fresh context per phase.** Processing phases (reduce, reflect, reweave, verify) run in isolated subagent context windows via the Task tool. Chaining phases in one context degrades quality.
4. **Vocabulary indirection.** Skills read domain vocabulary from `ops/derivation-manifest.md` at runtime. Hardcoded domain terms in skill prompts are bugs.
5. **Vault guard.** All hooks check for `.arscontexta` marker before executing. Hooks must not fire in non-vault repos.
6. **Discovery-first design.** Every note must be optimized for future agent discovery, not human aesthetics. The `description:` YAML field exists for agent scanning.
7. **Recommend, never execute.** `/next`, `/architect`, and `/recommend` suggest actions but never auto-implement changes.

## Common Tasks

### Adding a New Research Claim

Create a markdown file in `methodology/` with a prose-proposition filename and YAML frontmatter. Update `reference/claim-map.md` if the claim relates to a mapped topic.

### Adding a New Feature Block

Create a markdown file in `generators/features/` with a `Context File Block` section. Update `generators/claude-md.md` to compose the block under appropriate conditions.

### Adding a New Generated Skill

Create a directory in `skill-sources/` with `SKILL.md` and `skill.json`. Step 0 must read `ops/derivation-manifest.md` and `ops/config.yaml`. Set the model field in `skill.json` (use `opus` for quality-sensitive reasoning, `sonnet` for mechanical tasks).

### Adding a New Plugin-Level Skill

Create a directory in `skills/` with `SKILL.md` and `skill.json`. Plugin-level skills are always available and don't require a generated vault.

### Modifying Hooks

Edit scripts in `hooks/scripts/`. Update `hooks/hooks.json` if changing event bindings or timeouts. All scripts must call `vaultguard.sh` as their first action.
