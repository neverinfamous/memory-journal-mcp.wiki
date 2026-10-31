# Agent Skills

> [!IMPORTANT]
> **Value Proposition:** Supercharge agent behavior with native MCP Prompts and bundled agent skills. Embedding workflow instructions directly into prompts and shipping the core `memory-journal-mcp` skill ensures structured, highly reproducible, and precise agent execution.

## 1. Workflow Skills Evolved into Native MCP Prompts

> [!NOTE]  
> Workflow skills (like PR reviews, issue triage, and adversarial audits) have evolved into zero-configuration native MCP Prompts, offering a deeply integrated experience. Seamlessly orchestrate complex workflows directly through our precision-engineered prompt interfaces. See the [Prompts Guide](Prompts) for the complete reference.

## 2. Bundled `memory-journal-mcp` Agent Skill & `memory://skills`

In addition to workflow prompts, the server natively bundles the `memory-journal-mcp` agent skill in `skills/memory-journal-mcp` (`SKILL.md` and `references/`).

- **SEP-2640 & Resource Discovery:** The bundled skill is served via SEP-2640 and indexed automatically via the `memory://skills` resource (with `source: 'shipped'`).
- **Custom User Skills:** You can also point the server to a custom skills directory using `--skills-dir` or `SKILLS_DIR_PATH`. Any `SKILL.md` files found there are indexed alongside the shipped skill (with `source: 'user'`, overriding shipped skills of the same name).
- **Security:** When reading `memory://skills`, host filesystem paths are stripped from the response (`{ configured: true, count, skills: [{ name, excerpt, source }], _meta: { tokenEstimate } }`). See [Resources](Resources) for details.
