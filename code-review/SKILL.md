---
name: code-review
description: Structured code review checklist for pull requests.
category: quality
portability: universal
---

# code-review

Review every PR against this checklist:

1. Does it do what the description says?
2. Are there tests for new behavior?
3. Are error paths handled?
4. Is the change minimal — no unrelated cleanup?
5. Would a new team member understand this diff?

## Anti-patterns to flag

- God methods (>50 lines)
- Silent error swallowing
- Hardcoded credentials
- Missing input validation at system boundaries
