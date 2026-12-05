---
name: go-guide
description: Write, review, refactor, or explain Go code using this repository's Go style guide, adapted from Uber's guide. Use for Go implementation work and Go code reviews, including naming, errors, concurrency, API design, and tests.
---

# Go Guide

Apply the conventions in [style.md](style.md) to the user's Go task. This is a
local adaptation of the Uber Go Style Guide; use its conventions rather than
assuming the upstream guide's defaults. Respect explicit user requirements and
the target project's instructions and supported Go version.

## Read the relevant guidance

Resolve reference paths relative to this skill directory, not the target project.
Start with the [Introduction](style.md#introduction), then use the table of
contents or search headings to read the sections relevant to the code being
written or reviewed. Do not load the entire guide for every task.

- Naming, formatting, imports, declarations, and documentation:
  [Style](style.md#style), especially "Use Descriptive Names and Avoid Shadowing",
  "Document Contracts and Ownership", and "Name Package-Level Values Clearly".
- Interfaces, receivers, ownership, errors, mutexes, goroutines, initialization,
  and process exit: [Guidelines](style.md#guidelines). For concurrency, include
  "Don't fire-and-forget goroutines" and "Wait for goroutines to exit"; for
  errors, include "Error Naming" and "Handle Errors Once".
- Allocation and conversion choices: [Performance](style.md#performance).
- Table tests and API configuration: [Patterns](style.md#patterns), including
  "Prefer Options Structs" and its exceptions for functional options.
- Formatting and static analysis tools: [Linting](style.md#linting).

Read the surrounding explanation and any exceptions before applying a rule.
Examples marked **Bad** demonstrate discouraged patterns.

## Apply the guide

For implementation work, follow the relevant rules in the changed code. Keep
broader convention migrations scoped to the user's request; explain conflicts
with existing package conventions when they affect the solution.

For reviews, identify concrete violations with file locations, the relevant guide
section, and a suggested correction. Distinguish correctness problems from style
preferences, and preserve context-dependent exceptions in the guide.

When changing Go code, format it with `gofmt` and run appropriate existing tests
and `go vet` when available. Report checks that could not be run. Use existing
lint configuration rather than adding tools solely to apply this skill.
