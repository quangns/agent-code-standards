# Repository-aware development

An agent skill for working in an existing codebase. It uses the repository's
actual architecture, coding conventions, and verification commands to guide
onboarding, code changes, and reviews.

## Use the skill

From the local skills directory configured by your agent, clone the repository:

```bash
git clone https://github.com/quangns/repo-aware-development.git
```

Keep the directory name `repo-aware-development` so it matches the name in
`SKILL.md`. Select the skill in your agent or ask for it by name. For example:

> Use repo-aware-development to bootstrap this repository. Summarize the code
> architecture and conventions, then link that summary from the existing
> agent guidance. Limit changes to documentation.

## Included files

- [SKILL.md](SKILL.md) defines the repository discovery, implementation, and
  verification workflow.
- [Architecture memory](references/architecture-memory.md) explains how to
  create or update a concise architecture summary.
- [Code conventions](references/code-conventions.md) explains how to resolve
  formatter and linter rules and limit formatting to the files in scope.
