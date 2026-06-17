# Agent Skills

Memory Journal MCP Server includes **shipped agent skills** that can be auto-discovered by AI agents (like GitHub Copilot, Cursor, or Windsurf) to power advanced structured workflows and establish permanent AI behavior paradigms.

## Native Agent Skills

Bundled natively into the server distribution, these foundational meta-cognitive capabilities set immediate boundaries on agent code generation and architectural execution:

### Memory Journal Maintenance
- **`mj-mcp-heal`** — Codebase healing skill for anti-hallucination guardrails, schema hardening, proxy interceptors, and alias management.
- **`mj-mcp-optimize`** — Guided database pruning and optimization — importance audits, orphan cleanup, duplicate detection, and safe soft-delete.

### GitHub Integration
- **`github-issue-commander`** — Issue Triage workflow. Analyze incoming issues, assign labels, link to related journal entries, and manage Kanban boards.
- **`github-pr-commander`** — Comprehensive PR review including code analysis, Copilot integration, test coverage checks, and mapping to architectural decisions in the journal.

### Adversarial Audits & Planning
- **`adversarial-code-quality`** — Multi-step codebase audit checking against project standards and logging results.
- **`adversarial-docs-marketer`** — Documentation and marketing copy audits ensuring tone, formatting, and technical accuracy.
- **`adversarial-github-actions`** — Master GitHub Actions CI/CD workflows with production-grade security and performance patterns.
- **`adversarial-performance`** — Check runtime performance and bundle sizes, documenting regressions.
- **`adversarial-planner`** — Translate an approved epic implementation plan into an agent-actionable structure.
- **`adversarial-security`** — Review dependencies and data flow for vulnerabilities.
- **`adversarial-seo`** — SEO compliance and markup audit for front-end assets.
- **`adversarial-skill-audit`** — Validate that custom AI skills are effective, bounded, and correctly formatted.
- **`adversarial-skill-builder`** — Guide for creating, evaluating, and refining AI agent instructions.
- **`adversarial-workflow-audit`** — Rigorous validation of system workflows and integration points.

## Installation & Packaging

While these skills ship directly embedded within the `memory-journal-mcp` server under the `skills/` directory, you can also inject them into standalone workspace repositories independently using our internal NPM package. This ensures your AI agent environments always have synchronized guidelines regardless of the active MCP context:

```bash
npx neverinfamous-agent-skills@latest
```
This utility command will automatically download and hydrate the latest `SKILL.md` rulesets directly into your `./.agents/skills/` directory.

## Discovery

Skills are exposed to the AI agent via the `memory://skills` resource.

- **Shipped Skills:** Automatically discovered from the npm package.
- **Custom Skills:** You can add your own skills by setting the `SKILLS_DIR_PATH` environment variable (or `--skills-dir` CLI flag) to point to a local directory containing your custom `SKILL.md` files.

*Note: User-defined skills in `SKILLS_DIR_PATH` will override shipped skills with the same name.*

## Usage

When the agent reads `memory://skills` (e.g., at session start via `memory://briefing`), it becomes aware of the available workflows. You can then prompt the agent:

> "Run the github-pr-commander skill on PR #42"

The agent will load the skill instructions on-demand and execute the structured workflow.
