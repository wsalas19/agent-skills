---
name: pr-draft-dev
description: Generates an insightful pr description via markdown content
disable-model-invocation: false
---

generate a markdown response with an insightful yet efficient PR description that explain the changes that this branch introduces.
the changes can be contrasted comparing the current branch againts develop and it needs to follow not strictly bur very closely the following template:

# Summary

<!-- Brief overview of what this PR does. -->

### Rationale & Context
<!-- Why is this change necessary? Link to any relevant tickets, issue numbers, or design docs. -->
* 

### Overview of File Changes
<!-- High-level summary of key architectural or file-level changes made. -->
* **`path/to/component-or-module/`**: 

---

## Technical Details & Risk Assessment

- **Breaking Changes?** <!-- [ ] Yes / [x] No -->
  - [ ] **No**
  - [ ] **Yes** <!-- If yes, describe the breaking change and migration/rollback plan below -->
- **Edge Cases & Considerations**
  - <!-- e.g., Network timeouts, empty states, large payloads, race conditions -->

---

## How to Test

### Manual Testing Steps
1. 
2. 

### Testing Checklist
- [ ] I have performed manual testing locally to validate all changes.
- [ ] I have tested edge cases (e.g., error states, empty inputs, mobile viewports).

> **Note:** If any testing step was skipped, please explain why here:
>
