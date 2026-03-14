# Technical Design: Agentic DevX

## Purpose

Provide a complete, tech-stack agnostic development environment that gives any project the full Agentic SDLC from day one. A developer clones the project, opens it in a DevContainer-capable editor, and immediately has: agent tooling, multi-layer code review, prompt/context engineering coaching, metrics tracking, quality gates, and structured workflows.

No project should bootstrap its own SDLC. That infrastructure is extracted here, once, and inherited everywhere.

---

## Design Principles

### 1. Tech-Stack Agnostic

Nothing in this repo assumes Ruby, TypeScript, Python, or any specific language. Language-specific tools (RuboCop, ESLint, pytest) are the project's responsibility. The DevContainer provides the universal layer: mise, `.githooks/`, markdownlint, Claude Code, Graphite.

### 2. `mise` is the Universal Layer

| Concern | Traditional | mise |
|---------|------------|------|
| Runtime management | nvm, rbenv, pyenv | `mise install` — one tool for all runtimes |
| Task runner | npx, rake, make | `mise run` — universal task API |
| Tool installer | brew, apt, npm -g | `mise use` — declarative, version-pinned |
| Config file | `.nvmrc` + `.ruby-version` + `pyproject.toml` | `.mise.toml` — single source of truth |

### 3. Separation of Concerns: SDLC vs. App

| Owned by DevContainer (SDLC) | Owned by Project (App) |
|-------------------------------|----------------------|
| Claude Code, Graphite CLI, gh CLI | PostgreSQL, Redis, Elasticsearch |
| mise, `.githooks/`, markdownlint | Language runtimes (Ruby, Node, Python) |
| Claude Code hooks (PE/CE, metrics, journal) | App-specific quality gates (RuboCop, ESLint) |
| Base CLAUDE.md, issue/PR templates | Project CLAUDE.md, workspace CLAUDE.md files |
| Base CI workflow (Gemini review) | Extended CI (app tests, app linters, SARIF) |
| SDLC skills (`adx:` prefix) | Workspace skills (`mn:`, `bk:`, etc.) |

### 4. Self-Dependency Extraction Principle

An issue must never depend on infrastructure that IS its own deliverable. When that happens, extract the dependency as a separate issue. Stack the PRs with Graphite.

---

## Component Inventory

### Bootstrap (#1)

Delivers the complete SDLC scaffold in a single PR via a 19-step choreography:

- **DevContainer** — mise, Claude Code, Graphite CLI, gh CLI
- **CI** — `scripts/ci-review.sh` + `.github/workflows/ci-review.yml` (Gemini review)
- **Multi-layer review** — Claude self-review (layer 1), PAL cross-model (layer 2), Gemini CI (layer 3)
- **`.githooks/`** — native git hooks (pre-commit, commit-msg, post-checkout). No lefthook, no commitlint.
- **Branch naming** — `type/issue-N-desc` validated on checkout via `.githooks/post-checkout`
- **Commit format** — `type(#N): message` validated via `.githooks/commit-msg` (shell script)
- **markdownlint + mdformat** — markdown quality gates
- **CLAUDE.md** — base constitution with enforceable rules
- **Templates** — issue + PR templates
- **Repo settings** — squash-only merge, branch protection (activates after merge)
- **4 skills** — `/adx:create-issue`, `/adx:worktree`, `/adx:review-pr`, `/adx:post-merge`

### PE/CE Coach Hook (#2)

- Fires: after each prompt submission
- Scores PE (16 techniques) and CE (15 techniques), 0-100
- Generates recommendations, stores lesson-learned entries
- Defines output contract consumed by #3
- PRECONDITIONS: #1

### Work Tracker + Journal (#3)

**Metrics DB:**
- `.claude/metrics.db` (SQLite) with 29-field schema
- Fields: session_id, prompt_content, pe_score, ce_score, pe/ce_recommendations, model_used, input/output tokens, estimated_cost_usd, tool_calls, files_read/modified, git_diff_lines, tests_passed, context_window_pct_used, wave, feature_area, task_type, outcome_quality
- PE/CE scores always populated (no nullable fields)

**Journal:**
- Entries: `id`, `content`, `type` (insight/reflection/reversal), `session_id`, `wave`, `status` (raw/drafted/published), `timestamp`
- PE/CE Coach lesson-learned patterns flag journal entries
- `triage-text.sh` for subagent self-triage

- PRECONDITIONS: #2

---

## Bootstrap Choreography (#1)

The bootstrap issue orders its 19 internal steps so each enforcement tool validates itself within the same PR:

```mermaid
graph TB
    S1["1. Create .github/ISSUE_TEMPLATE/issue.md"]:::step
    S2["2. Create /adx:create-issue skill (don't commit yet)"]:::step
    S3["3. Create README.md using /adx:create-issue skill<br/>(tests the skill against the issue.md template)"]:::step
    S4["4. Install mise + .githooks/ (pre-commit, commit-msg, post-checkout)<br/>+ git config core.hooksPath .githooks"]:::step
    S5["5. Create /adx:worktree skill"]:::step
    S6["6. Use /adx:worktree to create the first worktree<br/>(branch naming hook validates)"]:::step
    S7["7. Commit non-markdown files<br/>(commit validated by .githooks/commit-msg)"]:::step
    S8["8. Install markdownlint + mdformat"]:::step
    S9["9. Commit linted bootstrap markdown files"]:::step
    S10["10. CLAUDE.md base constitution + commit<br/>(linted by markdownlint)"]:::step
    S11["11. .github/PULL_REQUEST_TEMPLATE.md + commit<br/>(linted by markdownlint)"]:::step
    S12["12. GitHub repo settings script + commit"]:::step
    S13["13. DevContainer scaffold + commit"]:::step
    S14["14. scripts/ci-review.sh +<br/>.github/workflows/ci-review.yml + commit"]:::step
    S15["15. /adx:post-merge skill + commit"]:::step
    S16["16. /adx:review-pr skill + commit<br/>(review workflow coded as a skill)"]:::step
    S17["17. Push → create PR conforming to PR template<br/>(PR must exist for review comments)"]:::step
    S18["18. /adx:review-pr executes:<br/>- /review → 2 PR comments (output + accepted/dismissed)<br/>- PAL review → 2 PR comments (output + accepted/dismissed)<br/>- scripts/ci-review.sh locally → 2 PR comments<br/>(CI posts its own once ci-review.yml is operational)"]:::step
    S19["19. Graphite installed by DevContainer<br/>→ PRs stay stacked till full SDLC validated"]:::step

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10 --> S11 --> S12 --> S13 --> S14 --> S15 --> S16 --> S17 --> S18 --> S19

    classDef step fill:#e3f2fd,stroke:#1565c0
```

**Key properties:**
- `/adx:create-issue` skill creates a README using the issue template it just introduced (step 2-3)
- `/adx:worktree` skill creates the worktree with branch naming validation (step 5-6)
- Issue template validates the issue that introduces it (step 1-3)
- Branch naming hook validates its own branch (step 4-6)
- `.githooks/commit-msg` validates its own commit — markdown files deferred until markdownlint is ready (step 7-8-9)
- Markdownlint lints the templates and CLAUDE.md that it enables (step 8-10-11)
- `/adx:review-pr` executes the review workflow it defines (step 16-18)
- CI review script reviews its own PR locally (step 14-18)
- PR must exist before review comments can be posted (step 17-18)
- Branch protection activates after merge — all subsequent PRs are protected
- `/adx:post-merge` handles cleanup after the bootstrap merges (step 15)
- Graphite is available from the first PR onward
- PRs stay stacked until the full SDLC is validated

---

## Acceptance Criteria

### Bootstrap (#1)

- `/adx:review-pr` works end-to-end
- 6 PR comments posted:
  - `/review` output + accepted/dismissed reasoning
  - PAL cross-model review output + accepted/dismissed reasoning
  - `scripts/ci-review.sh` output + accepted/dismissed reasoning
- `devcontainer build` succeeds
- `claude --version`, `gt --help`, `mise --version`, `gh auth status` pass inside container
- All enforcement tools self-validate within the bootstrap PR

### Repo-Level (all issues complete)

1. `devcontainer build` succeeds
2. `claude --version`, `gt --help`, `mise --version` pass inside container
3. `.githooks/` hooks fire on git lifecycle events (pre-commit, commit-msg, post-checkout)
4. Multi-layer review fires on every PR
5. PE/CE coaching scores every prompt
6. Metrics DB records every interaction
7. Agent journal captures insights
8. Branch protection blocks direct pushes to `main`
9. All skills functional
10. All dependencies pinned to resolved `x.x.x` versions
11. A project can clone this, add a `docker-compose.yml`, and have the full SDLC active

---

## Reference Implementations

- **DevContainer:** `the-agentic-engineer/.devcontainer/` (check-auth.sh, install-tools.sh, link-claude-config.sh, devcontainer.json)
- **Review skill:** `sass-lint/.claude/skills/review-pr/SKILL.md` (5-phase pattern: AC verification, PAL codereview, Graphite submission, CI monitoring, evidence-based triage, human handoff)
- **Hooks:** `the-agentic-engineer/.claude/hooks/` (triage-quotes.sh for subagent self-triage)
