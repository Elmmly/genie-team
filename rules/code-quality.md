# Code Quality Standards

The `code-quality` skill carries the full checklist (naming, per-language error handling,
instrumentation, security). These points apply to every change:

- Follow the project's existing patterns (registry, repository, adapter and so on) rather
  than introducing new ones; when unsure which applies, ask rather than assume.
- Put configurable values in config or a registry, not inline.
- Handle errors at boundaries: log them with context, propagate meaningful errors, and
  don't swallow them silently, so failures stay diagnosable.
- Validate input at boundaries and never expose secrets or sensitive data.
