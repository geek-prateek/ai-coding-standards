# 🧠 AI Coding Standards & Agent Skills

[![skills.sh](https://skills.sh/b/geek-prateek/ai-coding-standards)](https://skills.sh/geek-prateek/ai-coding-standards)

**Understand. Preserve. Apply. Verify. Improve.**

A lightweight, universal, project-independent AI engineering standards framework built on the open [Agent Skills](https://agentskills.io) specification. Works across greenfield and brownfield projects regardless of language, framework, or architecture—keeping AI-generated code **readable, debuggable, and maintainable by human developers**.

---

## 📑 Core Skills & Rules

| Component | Purpose |
| :--- | :--- |
| **[`GLOBAL_RULES.md`](./GLOBAL_RULES.md)** | Concise, technology-independent global rules for automatic activation, behavior preservation, scope control, human-first clarity/debuggability, reuse, verification, conflict resolution, and learning isolation. |
| **[`prompt-intelligence`](./prompt-intelligence/SKILL.md)** | Clarify ambiguity, analyze impact/blast radius, separate intended changes from existing behavior, and scale regression verification proportionally. |
| **[`cite-or-stop`](./cite-or-stop/SKILL.md)** | Enforce evidence-backed claims in diagnostic/verification work, prevent repeated failed retries, and avoid unnecessary overhead on trivial edits. |
| **[`lesson-to-skill`](./lesson-to-skill/SKILL.md)** | Convert confirmed mistakes into reusable rules while isolating project-specific, technology-specific, and universal lessons. |
| **[`solid-principles`](./solid-principles/SKILL.md)** | Pragmatic SOLID design lens (learn, apply, verify) without unnecessary abstractions. |
| **[`precision-and-rounding`](./precision-and-rounding/SKILL.md)** | Preserve numeric precision, rounding modes, and calculation contracts. |
| **[`database-query-patterns`](./database-query-patterns/SKILL.md)** | Improve query correctness and measured performance while preserving semantics and security scoping. |

---

## 🚀 Installation

### 1. Install Skills Globally (via Vercel Skills CLI)

```bash
# Install all 6 core skills globally across supported agents
npx skills add geek-prateek/ai-coding-standards -g --all

# Install a specific skill globally
npx skills add geek-prateek/ai-coding-standards --skill prompt-intelligence -g

# List available skills in this repository
npx skills add geek-prateek/ai-coding-standards --list
```

### 2. Install External Dependencies (Optional, Recommended)

Superpowers, Ponytail, and REA are managed as **external dependencies** (never duplicated in this repository):

```bash
# Superpowers (structured planning, TDD, debugging, review)
npx skills add obra/superpowers -g --all

# Ponytail (anti-overengineering, YAGNI, minimal-diff discipline)
npx skills add DietrichGebert/ponytail -s ponytail -g -y

# Lean REA (lightweight reverse engineering)
npx skills add a16z/lean-rea -g -y
```

> For native plugin features (hooks/slash commands), see the agent-specific Superpowers plugin commands in the Compatibility Matrix below.

### 3. Add Global Rules (`GLOBAL_RULES.md`)

Back up your existing global instruction file first, then append the contents of [`GLOBAL_RULES.md`](./GLOBAL_RULES.md) (optionally wrapped in `<!-- BEGIN AI-CODING-STANDARDS -->` / `<!-- END AI-CODING-STANDARDS -->` so it is easy to update or remove later without affecting your other rules):

- **Claude Code:** `~/.claude/CLAUDE.md`
- **Codex:** `~/.codex/AGENTS.md` (or `$CODEX_HOME/AGENTS.md`)
- **Antigravity / Gemini CLI:** `~/.gemini/GEMINI.md`
- **Cursor:** `Settings → Rules → User Rules` (IDE-managed)
- **GitHub Copilot:** IDE profile user instructions (repo-level uses `.github/copilot-instructions.md`)

---

## 🖥️ Agent Compatibility Matrix

Verified against current official documentation and `npx skills` CLI (`v1.5.18`):

| Agent | Global Skills Path | Global Instructions Mechanism | Native Superpowers Plugin |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/` (or `~/.agents/skills/`) | `~/.claude/CLAUDE.md` | `/plugin marketplace add obra/superpowers-marketplace` → `/plugin install superpowers@superpowers-marketplace` |
| **Codex** | `~/.agents/skills/` (or `$CODEX_HOME/skills/`) | `~/.codex/AGENTS.md` | Plugin marketplace / `.codex/INSTALL.md` |
| **Antigravity** | `~/.agents/skills/` (also `~/.gemini/config/skills/`) | `~/.gemini/GEMINI.md` | `agy plugin install https://github.com/obra/superpowers` |
| **Gemini CLI** | `~/.gemini/skills/` (also `~/.agents/skills/`) | `~/.gemini/GEMINI.md` | `gemini extensions install https://github.com/obra/superpowers` |
| **Cursor** | `~/.cursor/skills/` (also reads `~/.agents/skills/`) | **Manual:** `Settings → Rules → User Rules` | `/add-plugin superpowers` |
| **GitHub Copilot** | `~/.copilot/skills/` (also reads `~/.agents/skills/`) | **Manual:** IDE profile settings | `copilot plugin marketplace add obra/superpowers-marketplace` → `copilot plugin install superpowers@superpowers-marketplace` |

---

## 🔄 Verify, Update & Uninstall

```bash
# Verify installed global skills
npx skills ls -g

# Update all global skills
npx skills update -g

# Uninstall core skills
npx skills remove -g cite-or-stop database-query-patterns lesson-to-skill precision-and-rounding prompt-intelligence solid-principles
```

To remove global rules, delete only the `GLOBAL_RULES.md` section from your agent's global instruction file (keeping your other settings intact).

---

## 🤖 Usage

Once installed globally, supported agents can activate skills automatically based on task intent and YAML `description` triggers—no manual `/skill` invocation is required. Because global instruction mechanisms vary by agent (some require manual IDE configuration as shown above), do not assume installation alone guarantees activation; verify skill and rule loading in your target agent.

- **Simple tasks** (typos, single-line renames, conceptual Q&A): Answered directly with zero unnecessary workflow overhead.
- **Ambiguous or brownfield tasks**: `prompt-intelligence` clarifies gaps, maps blast radius, and protects existing behavior.
- **Database or numeric tasks**: `database-query-patterns` and `precision-and-rounding` preserve contracts and verify exact semantics.
- **Diagnostics & blockers**: `cite-or-stop` grounds claims in evidence and stops repeated failing strategies after two hits.
- **Confirmed mistakes**: `lesson-to-skill` lands project-specific lessons locally and requires explicit approval before touching global skills.

---

## 📂 Repository Structure

```text
ai-coding-standards/
├── GLOBAL_RULES.md
├── EVALUATIONS.md
├── README.md
├── prompt-intelligence/
│   ├── SKILL.md
│   └── EVALUATIONS.md
├── cite-or-stop/
│   └── SKILL.md
├── lesson-to-skill/
│   └── SKILL.md
├── solid-principles/
│   ├── SKILL.md
│   ├── evals/
│   ├── examples/
│   └── references/
├── precision-and-rounding/
│   ├── SKILL.md
│   ├── evals/
│   ├── examples/
│   └── references/
└── database-query-patterns/
    ├── SKILL.md
    ├── evals/
    ├── examples/
    └── references/
```

---

## 🧪 Evaluation

See [`EVALUATIONS.md`](./EVALUATIONS.md) for cross-skill evaluation scenarios (greenfield, brownfield, bug fixes, regression prevention, simple edits, shared dependencies, DB/numeric changes, activation accuracy, token efficiency, and learning isolation) and each skill's `evals/` directory for domain-specific test cases.

---

## 📄 License

See [LICENSE](LICENSE).
