---
name: repo-aware-development
description: >-
  Inspect a repository's architecture and coding conventions before working in it.
  Use when onboarding or bootstrapping a repository, documenting architecture,
  implementing or reviewing a change, or making code formatting consistent
  across an existing project or monorepo.
---

# Repository-aware development

Use the repository's actual structure, contracts, and conventions to make the
smallest complete change. Validate the affected entry points and callers.

## 1. Establish scope and gather evidence

- Identify the task mode (analysis, review, formatting, development, or
  architecture bootstrap), the relevant repository or package, and the files
  the user authorized you to change. Check the working tree and current
  revision when Git is available. Preserve unrelated edits. Analysis, review,
  and audit requests are read-only unless the user authorizes edits.
- Read applicable repository and package instructions, existing architecture
  docs, and authoritative configuration. On first contact, identify the
  manifests, tooling, entry points, module ownership, dependency direction, and
  relevant runtime boundaries. Expand only as needed for the task. Skip
  dependency trees, generated output, and files likely to contain live secrets.
- If a current CodeGraph index is available for the workspace, use it to locate
  definitions, callers, and reusable code. Verify the relevant claims in
  source, especially runtime wiring and configuration. Use targeted local
  searches when a graph is unavailable.
- Trace the normal entry point, affected callers and tests, error paths, and
  side effects. Distinguish source-backed facts, explicit rules, inferred
  conventions, and unknowns. Track the smallest set of paths and symbols that
  supports your conclusions.

## 2. Apply the local coding conventions

Read [Code conventions](references/code-conventions.md) when changing or
reviewing code style. Resolve conventions for each affected path from scoped
instructions, the effective formatter and linter configuration, and comparable
maintained code. Use the existing package manager and pinned tooling.

For formatting-only work, inspect the effective style and existing edits, apply
the requested formatting, and verify the diff and tool output. Limit any
repository-wide reformat to the scope explicitly requested. When the task
requires a shared style and no effective rule settles a conflict, ask which
convention to adopt. For read-only reviews, report the observed variation.

## 3. Reuse the architecture and its memory

- Extend the established structure and keep dependencies flowing across the
  same boundaries. Where legacy code leaves a gap, add only the separation the
  task needs. For greenfield code, start with the simplest framework-native
  structure that fits the requirements. Label proposed patterns until source
  verifies them. Describe deployment tiers only when deployment facts support
  that description.
- For explicit architecture bootstrap or the first substantive, authorized
  development change with no usable baseline, follow
  [Architecture memory](references/architecture-memory.md). Reuse the
  canonical document and existing agent guidance where they cover the facts.
  Keep implicit documentation writes within the authorized scope. Pure
  formatting and read-only work can reuse existing docs directly. When the
  user explicitly requests bootstrap, keep the work documentation-only unless
  they also authorize source changes.
- Before implementation, identify the relevant contract, reusable code,
  affected callers, and verification commands. Prefer an existing
  implementation, framework feature, or dependency that fits the contract.
  Add only the code and tooling the task needs.

## 4. Implement and verify the affected paths

- Preserve public interfaces, error handling, and data integrity unless the
  requested behavior requires a change. Update the relevant wiring, callers,
  and tests together. For a bug fix, establish evidence of the failure and
  verify the corrected behavior at the contract boundary.
- For behavior changes, inspect affected trust boundaries before editing and
  review them again against the final diff. Check applicable invariants such
  as authentication, ownership, validation, output handling, data integrity,
  and secret handling. Add defensive regression checks with synthetic fixtures
  where risk warrants. For explicit security reviews, assess source and
  configuration defensively and report evidence, impact, and verification
  gaps. Keep autonomous exploit testing, live probes, and production data
  outside this workflow.
- Run repository-defined, scoped formatting, lint, type, test, or build checks
  appropriate to the change and permitted by the environment. Inspect what a
  runner executes before trusting it on unfamiliar source. Use static evidence
  and report unrun checks when untrusted code cannot run in an authorized,
  isolated environment. Review the final diff for scope, unintended changes,
  and lost working edits. For
  security-sensitive changes, surface any unresolved material regression or
  missing high-impact verification before claiming readiness.
- Refresh architecture memory only when durable architecture, conventions,
  verification commands, or security boundaries change. Confirm its links and
  keep statements aligned with source.

## Report

Use the user's language. State the observed conventions and material findings,
the affected files, the checks actually run, and any unresolved gaps. For
bootstrap, state which architecture document and agent guidance were reused or
updated. For format-only work, state the applicable formatter and the scope
that was checked.
