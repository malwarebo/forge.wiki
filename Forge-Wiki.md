# Forge Wiki

## Table of Contents

- [Getting Started](#getting-started)
- [Authentication](#authentication)
- [Agent Panel](#agent-panel)
- [Inline Completions](#inline-completions)
- [Plan Mode](#plan-mode)
- [Verification Engine](#verification-engine)
- [Self-Healing](#self-healing)
- [Project DNA](#project-dna)
- [Decision Journal](#decision-journal)
- [Team Knowledge](#team-knowledge)
- [Context Mentions](#context-mentions)
- [Diff Review](#diff-review)
- [Background Agent](#background-agent)
- [Vision](#vision)
- [Task Queue](#task-queue)
- [GitHub Integration](#github-integration)
- [Codebase Indexing](#codebase-indexing)
- [Settings](#settings)
- [Project Files](#project-files)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)

---

## Getting Started

### Requirements

- Node.js 18+
- Anthropic API key ([get one here](https://console.anthropic.com))
- macOS 12+, Windows 10+, or Ubuntu 20.04+
- 8GB RAM minimum, 16GB recommended

### Install

```bash
git clone https://github.com/YOUR_USERNAME/forge.git
cd forge
yarn
yarn watch
./scripts/code.sh
```

On first launch, Forge asks for your Anthropic API key. Paste it in the welcome screen. The key is stored in your OS keychain and never written to disk.

### First steps

1. Open a project folder
2. Forge automatically scans your codebase and builds a Project DNA (takes under 2 minutes)
3. Open the Agent Panel (`Cmd+Shift+A`)
4. Ask the agent something about your code or give it a task

---

## Authentication

Forge uses a bring-your-own-key model. All API calls go directly from your machine to `api.anthropic.com`. There is no Forge backend.

### Setup

- Paste your key on the welcome screen, or go to Forge Settings > Account
- Key format: starts with `sk-ant-`, at least 40 characters
- Forge validates your key with a lightweight API call before accepting it

### Key storage

Your API key is stored exclusively in the OS keychain:
- macOS: Keychain Services
- Windows: Credential Manager
- Linux: libsecret / GNOME Keyring

The key is never written to any file, log, or environment variable.

### Connection status

The status bar at the bottom of the Agent Panel shows:
- Green dot: connected and working
- Amber dot: no API key configured
- Red dot: key invalid or API unreachable

Forge checks connection health every 5 minutes. If the connection drops, queued tasks pause automatically and resume when it recovers.

### No-key mode

Without an API key, Forge works as a normal code editor. All AI features are inactive. The editor, terminal, extensions, and git work as usual.

---

## Agent Panel

The Agent Panel is Forge's primary interface. Open it with `Cmd+Shift+A`.

### Header controls

**Mode dropdown** (top left): Switch between Agent, Plan, and Task Queue modes.

**Model dropdown** (top right): Select the active Claude model.
- Opus: complex reasoning, multi-file edits, planning
- Sonnet: general purpose, balanced speed and quality
- Haiku: fast completions, background analysis

The model dropdown shows only models your API key has access to. If a model tier isn't available on your plan, it appears dimmed.

### Welcome state

When no conversation is active, the panel shows:
- Quick action cards: Plan a feature, Fix errors, Write tests, Refactor. Each pre-fills the input with a relevant prompt.
- Project status: live indicators for DNA scan state, verification readiness, and memory count.
- Context mention chips: tap to append `@active`, `@errors`, `@git-diff`, etc. to your message.

### Input bar

- Type a message and press Enter to send (Shift+Enter for new line)
- Attach images with the paperclip button or paste from clipboard
- Capture a screenshot with the camera button
- Insert @-mentions with the @ button or type `@` directly
- The send button shows a stop icon while the agent is generating (click to cancel)

### Agent capabilities

The agent can:
- Read any file in your workspace
- Create and modify files
- Run terminal commands (npm, git, etc.)
- Create git commits and branches
- Analyze errors and diagnostics
- Search your codebase using the index

The confirmation level controls how much the agent can do without asking:
- **Cautious**: confirms all writes, commands, and git operations
- **Balanced** (default): auto-accepts reads and writes, confirms destructive actions
- **Autonomous**: auto-accepts everything except file deletes and git pushes

Set this in Forge Settings > Agent.

---

## Inline Completions

Ghost text appears as you type. Press Tab to accept.

### How it works

1. You type code
2. After 150ms of inactivity, Forge sends context to Claude Haiku
3. The completion appears as semi-transparent text at your cursor
4. Press Tab to accept, Escape to dismiss, or keep typing

### Context awareness

Completions include:
- The current file and cursor position
- Surrounding code (50 lines before, 20 after)
- Import statements
- Your recent edits in this file
- Project conventions from DNA (naming, patterns)
- Exported symbols from related open tabs

### Type checking

For TypeScript projects, completions pass a quick type check (under 50ms) using the language server before appearing. Completions that would introduce type errors are discarded.

### Keyboard

| Key | Action |
|-----|--------|
| Tab | Accept full completion |
| Cmd+Right / Ctrl+Right | Accept next word |
| Cmd+Down | Accept next line |
| Escape | Dismiss |
| Alt+] | Next alternative |
| Alt+[ | Previous alternative |

### Multi-line completions

Completions longer than 3 lines show the first 3 lines with a "+N more lines" indicator. Tab accepts all lines. Hover the indicator to preview the full completion.

### Performance

- Target: first token under 300ms
- Local cache: completions are cached for 30 seconds. Typing the same prefix again returns instantly.
- Maximum one API call in flight at a time. New keystrokes cancel the previous request.

### Configuration

Forge Settings > Agent > Completions:
- Trigger delay (50ms-500ms)
- Max completion length (1-30 lines)
- Enable/disable per language
- Toggle project convention awareness
- Toggle quick type check

---

## Plan Mode

Plan Mode is for complex, multi-file changes. Instead of the agent diving into code immediately, it creates a plan first.

### Workflow

1. Switch to Plan mode via the mode dropdown, or type a complex request and accept the "Want me to create a plan first?" suggestion
2. The agent analyzes your codebase and generates a step-by-step plan
3. You review the plan: edit step descriptions, reorder steps, add or remove steps, add notes
4. Click "Execute Plan" to start
5. The agent executes each step, running verification after each one
6. After each step, you can review the diff and verification report before proceeding
7. On completion, you see an aggregate report across all steps

### Plan review

During review, each step shows:
- Title and description
- Files that will be created or modified
- Commands that will run (installs, migrations)
- Dependencies on other steps

You can:
- Edit any step's description or add instructions
- Drag to reorder steps
- Delete steps or add new ones
- Click "Revise Plan" to give the agent feedback and regenerate

### Execution

During execution:
- Completed steps show a checkmark and inline verification status
- The current step shows a progress indicator
- Pending steps are dimmed
- Pause to review, modify upcoming steps, or cancel
- If a step fails verification and can't self-heal, execution pauses and asks what to do

### Plan persistence

Plans are saved to `.forge/plans/` and persist across editor restarts. If you close the editor during execution, the plan resumes in a paused state when you reopen.

### Configuration

Forge Settings > Agent > Plan Mode:
- Auto-suggest for complex tasks (default: on, threshold: 5+ files)
- Auto-proceed between steps vs. pause after each (default: pause)
- Always include test-writing step (default: on)
- Max steps per plan (default: 20)

---

## Verification Engine

Every code change the agent makes goes through a verification pipeline before you see it.

### Pipeline

The verification engine runs four checks in sequence:

1. **Type check**: Runs the project's type checker (tsc, pyright, mypy, cargo check, go vet) before and after the agent's changes. Only reports errors the agent introduced. Pre-existing errors are ignored.

2. **Test execution**: Detects the project's test framework (Jest, Vitest, pytest, Go test, Cargo test, RSpec), finds tests related to modified files, and runs them before and after. A regression is any test that passed before but fails after.

3. **Coverage analysis**: Measures what percentage of the agent's changed lines are covered by tests. If below the threshold (default 70%), the report flags it and suggests writing more tests.

4. **Import validation**: Checks that all imports in modified files resolve correctly and that no new circular dependencies were introduced.

### Framework detection

Forge auto-detects your test runner and type checker from config files and dependencies. If detection fails or your setup is non-standard, override the commands in Forge Settings > Agent > Verification.

### Verification report

The report appears at the top of the diff review panel:

```
Type check       0 new errors
Tests            47 passed, 0 failed, 0 regressions
Coverage         91% of changed lines
Imports          All resolved

Confidence: 94%
```

Each row is expandable for full details (error messages, test output, line-by-line coverage). The confidence score is weighted: type check 25%, tests 35%, coverage 20%, imports 10%, self-heal success 10%.

### Commit footer

When the agent creates commits, a verification summary is appended:

```
Forge-Verified: pass
Forge-Confidence: 94%
Forge-Tests: 47 passed, 0 failed
Forge-Coverage: 91% of changed lines
```

Disable this in Forge Settings > Agent > Verification > "Add verification footer to commits".

### Configuration

Forge Settings > Agent > Verification:
- Toggle each check independently
- Coverage threshold (0-100%, default: 70%)
- Max self-heal attempts (1-5, default: 3)
- Self-heal timeout (30s-300s, default: 120s)
- Test timeout per run (15s-300s, default: 60s)
- Override test/type check/coverage commands

---

## Self-Healing

When verification fails, the agent tries to fix its own mistakes before showing you anything.

### How it works

1. Verification detects a failure (type error, test regression, broken import)
2. The agent receives the failure details: error message, file, line number, context
3. The agent analyzes the failure and modifies its code to fix it
4. Verification runs again on the updated code
5. If it passes, the fixed version is what you see
6. If it still fails, repeat up to 3 attempts

### Guardrails

- Maximum 3 attempts (configurable)
- Total timeout: 120 seconds for the entire loop
- The agent cannot delete tests, skip tests, or mark tests as `.skip`/`.todo` to make them pass
- Each attempt is logged in the verification report so you can see what was tried

### When self-healing fails

If after 3 attempts there are still failures, the verification report shows status "failed" with the remaining issues. You decide what to do: review the diffs anyway, ask the agent to try a different approach, or discard.

---

## Project DNA

Forge automatically builds a structured understanding of your codebase called Project DNA.

### What it captures

- **Tech stack**: frameworks, databases, ORMs, test runners, linters, detected from config files and dependencies
- **Architecture**: module map, dependency graph, entry points, layering patterns (e.g., routes > controllers > services > repositories)
- **Code patterns**: recurring patterns detected across files (repository pattern, wrapper functions, error handling approaches), with confidence scores and file counts
- **Conventions**: naming (camelCase, PascalCase), import style (barrel exports, relative paths), formatting rules from linter configs
- **Git insights**: file hotspots (most changed files in last 90 days), file couplings (files that always change together), contributor stats, branch strategy
- **Tech debt**: TODO/FIXME/HACK comments with age (from git blame), largest files, most complex functions

### How it's built

On first project open (or when you click "Scan Now" in settings):

1. Config file scan (under 5 seconds): reads package.json, tsconfig, pyproject.toml, linter configs, framework configs
2. Code structure scan (under 30 seconds): uses the codebase index for symbols, imports, and module mapping
3. Pattern detection (under 60 seconds): samples representative files and sends to Claude Haiku for analysis. This is the only step that uses API tokens.
4. Git history scan (under 30 seconds): runs local git commands for hotspots, couplings, and commit analysis

Total: under 2 minutes for a 10,000+ file project.

### Incremental updates

After the initial scan, DNA updates automatically:
- On file save: re-analyze the changed file
- On git commit: update hotspot and coupling stats
- On dependency change: re-scan tech stack
- Full re-scan: weekly or manual

### How the agent uses it

A compressed summary (~1-2K tokens) is included in every agent request. This is how the agent knows to follow your patterns without being told. For example, if your DNA shows "repository pattern used in 12 files with 0.95 confidence," the agent creates repository files when writing database code.

### Storage

Stored at `.forge/project-dna.json`. Local only. Not committed to the repo.

### View DNA

Memory Browser > Project DNA tab shows the full DNA: tech stack tree, module map, detected patterns, conventions, hotspots, and tech debt items.

---

## Decision Journal

The Decision Journal captures architectural decisions and their rationale from your conversations and commits.

### How decisions are captured

**From conversations**: After each agent conversation ends (or is idle for 5+ minutes), Forge sends the conversation to Claude Haiku with an extraction prompt. If architectural decisions were discussed, they're stored with title, description, rationale, alternatives considered, and affected files.

**From commits**: On git commit, Forge checks if the commit message is substantial (50+ characters, 3+ files changed, or contains keywords like "switch to", "migrate", "replace"). If so, it extracts decisions from the commit message and diff.

**Manually**: Tell the agent "Remember that we decided to use BullMQ for background jobs because Redis pub/sub lost jobs on crash." Or use the command palette: `Forge: Add Decision to Journal`.

### Decision format

Each entry stores:
- Title (e.g., "Use tRPC for internal APIs")
- Description of what was decided
- Rationale (why this choice)
- Alternatives considered and why they were rejected
- Date, source (conversation, commit, or manual)
- Affected files and modules
- Tags for categorization

### How the agent uses it

When you ask the agent to build something, it searches the journal for relevant decisions by semantic similarity and by module. Relevant decisions appear in the agent's context so it follows past choices. For example, if the journal has "All user-facing errors must use AppError," the agent imports and uses AppError in new route handlers.

### View and manage

Memory Browser > Decisions tab shows all entries sorted by date. You can search, edit, delete, and manually add entries.

### Storage

SQLite table in `.forge/memory.db`. Entries have embeddings for semantic search, stored in the same vector store as the codebase index.

---

## Team Knowledge

Team Knowledge is a shared, human-reviewed knowledge base committed to your repo.

### File

`.forge/team-knowledge.md` in your workspace root. This is the one Forge file meant to be committed.

### Format

A plain markdown file with sections:

```markdown
# Team Knowledge

## Architecture
- Background jobs go through BullMQ, never direct setTimeout
- All user-facing errors must use the AppError class from src/lib/errors.ts

## Conventions
- Use conventional commit format
- All API routes must have input validation with Zod

## Why We Made These Choices
- BullMQ over Redis pub/sub: We lost jobs on crash. (2026-01-20)

## Known Gotchas
- The search index rebuild locks the products table for ~5 minutes on large catalogs
- Don't use prisma.user.findFirst() without a where clause

## Onboarding
- Run pnpm install then pnpm db:migrate then pnpm dev
- Seed script creates a test user: test@example.com / password123
```

### Agent suggestions

When Forge detects knowledge worth sharing (a high-confidence decision, a non-obvious gotcha, a new pattern), it suggests additions. Suggestions appear in the Agent Panel and in the Memory Browser > Team Knowledge tab with Approve/Reject buttons.

Approved suggestions are appended to the markdown file. You commit and push as part of your normal git workflow.

### Priority

Team Knowledge is the highest priority memory layer. Its contents always appear in the agent's system prompt before Project DNA or Decision Journal entries.

---

## Context Mentions

@-mentions control what the agent sees. Type `@` in the Agent Panel to trigger autocomplete.

### Built-in mentions

| Mention | Resolves to |
|---------|-------------|
| `@file <path>` | Full contents of a specific file |
| `@folder <path>` | File tree and summary of a directory |
| `@symbol <name>` | Definition of a function, class, or type |
| `@selection` | Currently selected text in the editor |
| `@active` | The currently open file |
| `@open` | All currently open tabs |
| `@git-diff` | Unstaged git diff |
| `@git-staged` | Staged changes |
| `@git-log <n>` | Last N commit messages and diffs |
| `@terminal` | Recent terminal output (last 100 lines) |
| `@errors` | All current diagnostics |
| `@tests` | Test files related to the current file |
| `@docs` | README and documentation files |
| `@deps` | package.json, requirements.txt, Cargo.toml, etc. |
| `@recent` | Files modified in the last 24 hours |
| `@search <query>` | Semantic search results from the index |
| `@url <url>` | Fetched content from a web URL |
| `@image` | Opens file picker for image attachment |
| `@project` | Project-level summary (tech stack, structure) |

### Custom mentions

Define custom mentions in `.forge/mentions.json`:

```json
{
  "mentions": [
    {
      "name": "api-routes",
      "description": "All API route handlers",
      "glob": "src/routes/**/*.ts"
    },
    {
      "name": "db-models",
      "description": "Database models",
      "glob": "src/models/**/*.ts"
    }
  ]
}
```

Custom mentions appear in the autocomplete alongside built-in ones.

### Token budget

If total context exceeds the budget (default: 30K tokens), mentions are prioritized:
1. Explicit @-mentions (you asked for these)
2. Active file context
3. Index-retrieved context
4. Ambient context (git status, diagnostics)

Lower-priority content is trimmed first. Configure the budget in Forge Settings > Advanced.

---

## Diff Review

When the agent modifies files, changes appear as reviewable diffs inside the editor.

### Per-hunk controls

Each diff hunk has inline buttons:
- Accept: apply this specific change
- Reject: discard this change
- Edit: open the hunk in an editable state
- Comment: send feedback to the agent about this hunk

### Per-file and global controls

- Accept/reject all hunks in a file
- Accept/reject all changes across all files
- Request revisions with specific instructions

### Verification report

The verification report appears at the top of the diff panel showing type check, test, coverage, and import results. If the agent self-healed, the history is expandable.

### Undo

All accepted changes are added to the editor's undo stack. `Cmd+Z` undoes agent changes per file. "Undo last Forge change" in the command palette undoes an entire changeset.

### Change decorations

Lines modified by the agent are highlighted briefly (30 seconds) after acceptance with a subtle background tint. A small Forge icon appears in the gutter. Both are toggleable in settings.

### Keyboard

| Key | Action |
|-----|--------|
| Cmd+Shift+Y | Accept current hunk |
| Cmd+Shift+N | Reject current hunk |
| Cmd+Shift+] | Next hunk |
| Cmd+Shift+[ | Previous hunk |
| Cmd+Shift+Enter | Accept all changes |

---

## Background Agent

The background agent watches your code and surfaces issues without being asked.

### What it monitors

| Trigger | What it checks |
|---------|---------------|
| File save | The saved file for bugs, security issues, quality |
| New error/warning | The error and surrounding code |
| Large paste (20+ lines) | The pasted content |
| Git stage | Staged diff for issues before commit |
| Test failure | Test output and related source |
| New dependency | Security and compatibility |

### Suggestion types

- Bug detection: null references, race conditions, logic errors
- Security warnings: hardcoded secrets, SQL injection, XSS
- Performance tips: N+1 queries, unnecessary re-renders, memory leaks
- Code quality: dead code, duplication, naming improvements
- Test suggestions: uncovered functions, missing edge cases
- Refactor opportunities: extract function, simplify conditionals
- Dependency alerts: vulnerable packages, deprecated APIs

### How suggestions appear

Colored dots in the editor gutter (red = critical, yellow = warning, blue = info). Hover for details. Click "Apply Fix" to let the agent fix it, or "Dismiss" to hide.

A suggestions tray at the bottom shows all active suggestions, sortable and filterable.

### Noise control

- Max 5 suggestions per file, 20 total
- Dismissed suggestions don't reappear for 24 hours
- Set minimum severity in settings
- Disable specific categories
- The agent tracks your dismiss rate and reduces frequency for categories you consistently ignore

### Modes

- **Active**: monitors in real time
- **On save**: analyzes only when you save a file
- **On commit**: analyzes only before commits
- **Off**: disabled

### Token budget

Background analysis uses Haiku by default with a separate daily budget (default: 500K tokens). Configure in Forge Settings > Features > Background Agent.

---

## Vision

Paste or attach images to the Agent Panel and the agent understands them.

### Input methods

- **Clipboard paste**: screenshot (Cmd+Shift+4) or copied image from any app
- **Drag and drop**: drag image files into the Agent Panel
- **File picker**: click the paperclip button in the input bar
- **Screenshot capture**: click the camera button, select a screen region
- **Editor screenshot**: right-click in editor > "Screenshot to Forge Agent"

### Supported formats

PNG, JPEG, GIF, WebP. Maximum 20MB. Up to 5 images per message.

### Processing

Images are automatically resized (max 2048px on longest side), compressed if needed, and stripped of EXIF metadata for privacy.

### Use cases

- Screenshot a terminal error: the agent reads the error and fixes the code
- Paste a Figma design: the agent builds the UI to match
- Photo a whiteboard diagram: the agent implements the architecture
- Screenshot a UI bug: the agent sees the visual issue and fixes it
- Paste API docs: the agent reads them and writes the integration

### Vision in Plan Mode

Attach a design mockup when creating a plan. The agent references the image when generating the plan and during step execution.

---

## Task Queue

Queue multiple tasks for the agent and let it work through them.

### Creating tasks

- From the Agent Panel: any request becomes a task
- Command palette: `Forge: Create Task`
- GitHub issues: "Implement issue #42" from the issue browser
- Inline: right-click code > "Create task: Refactor this"

### Task lifecycle

```
QUEUED > IN_PROGRESS > VERIFYING > AWAITING_REVIEW > COMPLETED
                                 > FAILED
                                 > REVISION (user feedback)
```

### Controls

- Pause/resume individual tasks or the entire queue
- Reorder by dragging or priority setting
- Cancel or skip tasks
- Set daily token budget (queue pauses when reached)

### Task panel

Shows all tasks with status, elapsed time, token usage, and verification results. Click any completed task to view its diff and verification report.

### Persistence

Tasks persist across editor restarts. Stored in `.forge/tasks.db`.

---

## GitHub Integration

### Authentication

Connect your GitHub account via OAuth in Forge Settings > Account. Supports GitHub Enterprise.

### PR creation

After the agent completes changes:
1. Agent suggests creating a PR
2. Forge auto-generates: title, description (summary of changes, testing notes, related issues), branch name, suggested reviewers (from CODEOWNERS)
3. You review and edit
4. One click: creates branch, commits, pushes, opens PR

PR descriptions are customizable via `.forge/pr-template.md`.

### Issue integration

- Browse assigned and open issues in the issue browser panel
- Select an issue > "Implement with Forge Agent": the agent reads the issue, proposes a plan, implements it
- Issue numbers mentioned in conversation (`#42`) are auto-linked with full context

### Review comment handling

Forge monitors PRs created in the current session for new review comments. Select a comment > "Respond with Forge Agent": the agent reads the feedback, modifies the code, and drafts a reply.

### CI monitoring

After pushing, the status bar shows GitHub Actions status. On CI failure, Forge fetches the logs and offers to investigate and fix.

### Git commands

Available from the command palette:
- `Forge: Create PR from Current Changes`
- `Forge: Generate Commit Message` (from staged diff)
- `Forge: Summarize PR #...`
- `Forge: Review PR #...`
- `Forge: Resolve Merge Conflicts`

---

## Codebase Indexing

Forge maintains a persistent, semantic index of your project so the agent finds relevant code instantly.

### How it works

A Rust-based indexing engine runs in the background (not implemented yet, indexer works in TS):
1. Parses every file for symbols (functions, classes, types), imports, and exports
2. Splits code into logical chunks (function bodies, class methods, top-level blocks)
3. Generates embeddings using a local model (all-MiniLM-L6-v2, runs on CPU, no API calls)
4. Stores everything in a local vector database (HNSW algorithm) at `.forge/index.db`

### Performance

- Initial index: under 60 seconds for 10,000 files
- Incremental update: under 500ms per file change
- Search: under 50ms for 100K chunks
- Disk: approximately 100MB for a 10,000-file project
- Memory: under 100MB steady state

### Incremental updates

The index updates on file save, file creation, file deletion, and branch switch. Only changed files are re-indexed.

### .forgeignore

The indexer respects `.gitignore` by default. Add a `.forgeignore` file for additional exclusions:

```
# Skip generated files
**/*.generated.ts
**/__snapshots__/**

# Skip large data files
data/fixtures/**
```

Default ignores: node_modules, dist, build, .git, binary files, images, lock files. Configurable max file size (default: 1MB) and max project files (default: 50,000).

---

## Settings

Forge has a dedicated settings page, separate from VS Code's native settings.

### Access

- Menu: Forge > Settings (macOS) / File > Forge Settings (Windows/Linux)
- Command palette: `Forge: Open Settings`
- Agent Panel: gear icon in the header

### Sections

**Account**: API key management, connection test, usage dashboard (tokens and cost per day/month/model/feature), GitHub connection.

**Models**: Default model, complex task model, background model. Dropdowns populated from available models on your API plan. Auto-select by task complexity toggle.

**Agent**: Confirmation level, max tokens per request, stream toggle, custom system prompt.

**Verification**: Toggle each check, coverage threshold, self-heal attempts and timeout, commit footer toggle, command overrides.

**Features**: Toggles and configuration for background agent, codebase indexing, diff review, memory, GitHub integration, and task queue.

**Completions**: Trigger delay, max lines, project convention awareness, quick type check toggle, per-language enable/disable, acceptance stats.

**Plan Mode**: Auto-suggest toggle and threshold, auto-proceed vs pause, test step inclusion.

**Vision**: Image processing settings, screenshot capture toggle, EXIF stripping.

**Privacy**: Telemetry (off by default), cloud sync (off by default), local data deletion.

**Keybinds**: Table of all Forge shortcuts with inline rebinding.

**Advanced**: Context token budget, always-include context, allowed shell commands, forbidden agent actions, log level.

### Storage

Global settings: `~/.forge/settings.json`
Per-project overrides: `.forge/config.json`

Per-project settings take precedence. Changes take effect immediately without restart.

---

## Project Files

Forge stores project-specific data in `.forge/` at your workspace root.

| File | Purpose | Commit? |
|------|---------|---------|
| `config.json` | Project settings | Optional |
| `team-knowledge.md` | Shared knowledge base | Yes |
| `mentions.json` | Custom @-mention definitions | Yes |
| `pr-template.md` | PR description template | Yes |
| `index.db` | Codebase index (SQLite + vectors) | No |
| `memory.db` | Decision journal and session memory | No |
| `project-dna.json` | Auto-generated project understanding | No |
| `tasks.db` | Task queue persistence | No |
| `usage.json` | Token usage tracking | No |
| `plans/` | Saved and archived plans | No |
| `pending-suggestions.json` | Team knowledge suggestions | No |

Add this to your `.gitignore`:

```
.forge/*
!.forge/team-knowledge.md
!.forge/mentions.json
!.forge/pr-template.md
!.forge/config.json
```

---

## Keyboard Shortcuts

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Toggle Agent Panel | Cmd+Shift+A | Ctrl+Shift+A |
| Quick agent input | Cmd+I | Ctrl+I |
| Send selection to agent | Cmd+Shift+I | Ctrl+Shift+I |
| Accept diff hunk | Cmd+Shift+Y | Ctrl+Shift+Y |
| Reject diff hunk | Cmd+Shift+N | Ctrl+Shift+N |
| Next diff hunk | Cmd+Shift+] | Ctrl+Shift+] |
| Previous diff hunk | Cmd+Shift+[ | Ctrl+Shift+[ |
| Accept all changes | Cmd+Shift+Enter | Ctrl+Shift+Enter |
| Toggle background agent | Cmd+Shift+B | Ctrl+Shift+B |
| Open memory browser | Cmd+Shift+M | Ctrl+Shift+M |
| Toggle task queue | Cmd+Shift+T | Ctrl+Shift+T |
| Accept inline completion | Tab | Tab |
| Dismiss inline completion | Escape | Escape |
| Accept next word | Cmd+Right | Ctrl+Right |
| Accept next line | Cmd+Down | Ctrl+Down |
| Next completion alternative | Alt+] | Alt+] |
| Previous completion alternative | Alt+[ | Alt+[ |

All shortcuts are rebindable in Forge Settings > Keybinds.

---

## Troubleshooting

### Agent not responding

1. Check the status bar for connection status
2. If red/amber: go to Forge Settings > Account and test your API key
3. If "Rate limited": wait 30 seconds, Forge retries automatically
4. Check your daily token budget hasn't been reached (Forge Settings > Account > Usage)

### Verification not running

1. Check Forge Settings > Agent > Verification is enabled
2. Click "Detect Test Framework" in verification settings to see if your runner is detected
3. If not detected, manually set the test command in the override field
4. Check that your tests actually run from the terminal with the detected command

### Slow completions

1. Check latency in Forge Settings > Agent > Completions > Stats
2. If p95 > 500ms: your network latency to Anthropic may be high
3. Reduce the trigger delay to compensate, or increase the cache TTL
4. Ensure only Haiku is selected for completions (not Sonnet/Opus)

### Index not building

1. Check the status bar for indexing progress
2. If stuck: run `Forge: Rebuild Codebase Index` from the command palette
3. Check `.forgeignore` isn't excluding too many files
4. For very large projects (50K+ files), increase `forge.indexer.maxProjectFiles`

### DNA scan incomplete

1. Run `Forge: Scan Project DNA` from the command palette
2. Check Memory Browser > Project DNA tab for scan errors
3. Pattern detection requires a valid API key (uses Haiku)
4. Git history scan requires a git repository with commit history

### Memory not capturing decisions

1. Check Forge Settings > Features > Memory > "Auto-extract decisions" is on
2. Extraction runs after conversations end or go idle for 5 minutes
3. Very short conversations (under 5 messages) may not contain extractable decisions
4. Check Memory Browser > Decisions tab for recent entries

### Extensions not working

Forge is compatible with all VS Code extensions. If an extension doesn't work:
1. Check if it depends on GitHub Copilot (which is disabled in Forge)
2. Try disabling and re-enabling the extension
3. Check the extension's output channel for errors
