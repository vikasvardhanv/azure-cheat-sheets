# Contributing

Thank you for your interest in contributing to this project! This document
describes the conventions and processes we follow.

## 1. Getting Started

Fork the repository, create a feature branch, and open a pull request when your
changes are ready for review.

## 2. Branch Naming

Use descriptive branch names prefixed by their purpose:

- `feature/<short-description>` for new features
- `fix/<short-description>` for bug fixes
- `docs/<short-description>` for documentation-only changes

## 3. Commit Style

Write commit messages in the imperative mood ("Add", "Fix", "Update") and keep
the subject line under 72 characters. Reference the relevant issue number where
applicable.

## 4. Pull Request Checklist

Before requesting review, make sure that:

- [ ] Tests pass locally
- [ ] New code is covered by tests
- [ ] Documentation is updated
- [ ] Mermaid diagrams follow the conventions in section 10

## 9. Coding Standards

Follow the existing style of the codebase. Prefer clarity over cleverness, and
add comments for any non-obvious logic.

## 10. Mermaid Diagrams

When authoring or editing Mermaid diagrams in the documentation, choose the
diagram directive based on the diagram's purpose. This keeps diagram types
consistent across the project and avoids rework during PR review.

| Purpose | Directive |
|---|---|
| Decision flows (if/else trees) | `flowchart TD` |
| Hierarchy / containment / structure | `flowchart TD` |
| Sequential left-to-right pipelines | `graph LR` |
| Component / relationship overviews | `graph LR` |

### Decision-flow heading convention

For diagrams that represent decision flows (if/else trees), precede the diagram
with a heading phrased as a question, for example:

```markdown
### How is the input validated?

```mermaid
flowchart TD
    A[Receive input] --> B{Valid?}
    B -->|Yes| C[Process]
    B -->|No| D[Reject]
```
```

### Validation

All fenced `mermaid` blocks are validated with `scripts/validate_mermaid.py`,
which renders each diagram using `mmdc`. Run it locally before submitting a PR
to catch syntax errors early.
