# Code conventions

Resolve the effective style for the files in scope before editing. A repository
can have different valid conventions across languages, packages, and paths.

## Find the effective rules

1. Read repository and package instructions for explicit requirements. Locate
   the tool version, formatter configuration, overrides, ignore rules,
   package scripts, editor configuration, and checks used by CI.
2. Determine which configuration the configured command actually applies to
   each path. Check its working directory, explicit config arguments, and
   language or package overrides. A nearby config only applies if the
   repository's invocation resolves to it.
3. Use representative maintained siblings to infer decisions the tools leave
   open, such as naming, import grouping, layout, DTOs, error shape, and test
   organization. Prefer comparable files in the same scope. When only
   inconsistent examples exist, describe the variation and ask before
   adopting a new shared standard.
4. If a written rule, formatter result, or CI check conflicts for the same
   path, identify the evidence and verify that the documented invocation is
   current. Ask which rule to adopt if resolving the conflict would change
   policy, configuration, or the requested result.

## Apply the smallest supported scope

- Inspect existing edits before choosing a formatter mode. Prefer a check
  that targets the affected files, then a write command that accepts explicit
  paths. Confirm how the command handles globs, ignored paths, and nested
  packages. Use the pinned formatter and package scripts when their scope
  matches the task.
- If a whole-file format would include existing user edits or unrelated
  changes, preview its output with the original file path and effective
  configuration. Apply the relevant changes when they can be made cleanly.
  If the formatter's required scope and the user's requested scope conflict,
  explain the conflict and ask before broadening the edit.
- If the repository only provides a repo-wide writer, look for a supported
  file-scoped invocation of the same tool. Use a read-only check or report
  the limitation when a safe scoped write is unavailable. Introducing or
  changing tooling requires a request that covers the convention itself.
- For read-only reviews, cite paths and the applicable rules. Run a
  non-mutating check when available and report which deviations are supported
  by a rule. Describe differing maintained conventions when no rule covers
  them.
- Review the resulting diff for unrelated hunks and preserved work. Check the
  same paths with the existing formatter or linter. If a whole-file check
  still reports existing issues outside scope, distinguish those from new
  issues using the initial check or preview. Add relevant behavioral checks
  if the edit includes changes beyond formatting.

## Example

A TypeScript package in a monorepo sets tabs in its local Prettier config. The
workspace root uses spaces and its default format script writes across all
packages. The task changes one package file, which already has working edits.

Confirm that the repository's Prettier invocation resolves the package config
for that file. Use the pinned Prettier version to preview and check that path.
Compare the proposed change with the starting diff before applying scoped
formatting. If the whole-file result requires separately formatting unrelated
working edits, report the limitation and ask before widening scope.
