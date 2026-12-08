# Repository-aware development

An agent skill for working in an existing codebase. It uses the repository's
actual architecture, coding conventions, and verification commands to guide
onboarding, code changes, and reviews.

## Use the skill

From the local skills directory configured by your agent, clone the repository:

```bash
git clone https://github.com/quangns/agent-code-standards.git repo-aware-development
```

Keep the directory name `repo-aware-development` so it matches the name in
`SKILL.md`. Select the skill in your agent or ask for it by name. For example:

> Use repo-aware-development to bootstrap this repository. Summarize the code
> architecture and conventions, then link that summary from the existing
> agent guidance. Limit changes to documentation.

## Use one architecture across agents

Keep the agreed architecture in a versioned repository document such as
`ARCHITECTURE.md`. Point Codex, Claude Code, Gemini CLI, or a ChatGPT project to
that document and the same scoped rules. The skill asks each agent to check
module boundaries, coding conventions, and security controls against the diff
and report the results of the repository's existing checks. Follow the
[shared guidance setup](references/architecture-memory.md#5-share-the-same-guidance-across-agents)
for the tools your project uses.

The strength of the verification depends on which repository checks each
agent can run. A change with a required check still unverified is reported as
such.

## Included files

- [SKILL.md](SKILL.md) defines the repository discovery, implementation, and
  verification workflow.
- [Architecture memory](references/architecture-memory.md) explains how to
  create or update a concise architecture summary.
- [Code conventions](references/code-conventions.md) explains how to resolve
  formatter and linter rules and limit formatting to the files in scope.
