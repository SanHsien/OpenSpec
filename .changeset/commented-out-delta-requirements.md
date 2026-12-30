---
"@fission-ai/openspec": patch
---

### Bug Fixes

- `openspec archive` no longer applies a requirement that is inside an HTML comment block in a delta spec. A commented-out requirement under `## REMOVED Requirements` was deleted from the main spec without a warning.
