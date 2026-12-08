---
name: repo-aware-development
description: >-
  Use when onboarding or bootstrapping a repository, implementing or reviewing a
  code change, or keeping multiple coding agents aligned on the same repository
  architecture, coding conventions, and security requirements.
---

# Repository-aware development

Use the repository's actual structure, contracts, and conventions to make the
smallest complete change. Validate the affected entry points and callers.

## One architecture per repository

Use the same versioned architecture document and scoped repository rules in
every agent session. The canonical document records the agreed boundaries and
points to the configuration and checks that apply. See
[shared agent guidance](references/architecture-memory.md#5-share-the-same-guidance-across-agents)
to connect the same rules to each agent.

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

## 3. Check the architecture before editing

- For a code change, identify the module that owns the behavior, the permitted
  dependency direction, a compatible implementation to reuse, and the
  security invariants and checks affected by the change. Verify these against
  the canonical document, scoped rules, configuration, and source. Keep this
  check brief for local edits.
- Extend the established structure and keep dependencies flowing across the
  same boundaries. Where legacy code leaves a gap, add only the separation the
  task needs. For greenfield code, start with the simplest framework-native
  structure that fits the requirements. Label proposed patterns until source
  verifies them. Describe deployment tiers only when deployment facts support
  that description.
- When code diverges from an explicit boundary, report the observed deviation
  and keep new code on the approved path. If that path cannot satisfy the task
  or applicable rules conflict, surface the conflict before changing the
  boundary. Keep boundary changes within the authorized scope and record
  approved decisions in the canonical document.
- For explicit architecture bootstrap or the first substantive, authorized
  development change with no usable baseline, follow
  [Architecture memory](references/architecture-memory.md). Reuse the
  canonical document and existing agent guidance where they cover the facts.
  Keep implicit documentation writes within the authorized scope. Pure
  formatting and read-only work can reuse existing docs directly. When the
  user explicitly requests bootstrap, keep the work documentation-only unless
  they also authorize source changes.
- Keep responsibilities cohesive and use names and file placement consistent
  with the owning module. Prefer the existing implementation, framework
  feature, or dependency that fits the contract. Introduce an abstraction or
  dependency only when its role is clear from the requirements and the
  existing code cannot serve it.

## 4. Implement and verify the affected paths

- Preserve public interfaces, error handling, and data integrity unless the
  requested behavior requires a change. Update the relevant wiring, callers,
  and tests together. For a bug fix, establish evidence of the failure and
  verify the corrected behavior at the contract boundary.
- For behavior changes, inspect affected trust boundaries before editing and
  review them again against the final diff. Check applicable invariants such
  as authentication, ownership, validation, output handling, data integrity,
  and secret handling. Verify the established controls on the affected path
  and the relevant denial or failure behavior. Use existing security tests or
  add focused defensive regressions with synthetic fixtures when warranted.
  For explicit security reviews, assess source and configuration defensively
  and report evidence, impact, and verification gaps. Keep autonomous exploit
  testing, live probes, and production data outside this workflow.
- Check the final diff against the agreed module boundaries, dependency
  direction, local style, and affected security controls. Run the applicable
  repository-defined architecture, formatter, lint, type, test, and build
  checks. Inspect what a runner executes on unfamiliar source and respect the
  execution permissions. Use static evidence when a check cannot run and mark
  the untested behavior as unverified. A failed or unverified required check,
  an unresolved architecture violation, or a material security gap blocks a
  ready-to-merge claim for the affected change.
- Refresh architecture memory only when durable architecture, conventions,
  verification commands, or security boundaries change. Confirm its links and
  keep statements aligned with source.

## Report

Use the user's language. For code changes, report where the change fits in the
architecture, which security controls or failure paths were checked when
relevant, and the actual check results. Identify failed or unverified checks
and the reason. For bootstrap, state which canonical document and agent entry
points were reused or updated. For format-only work, state the formatter and
the paths checked.
