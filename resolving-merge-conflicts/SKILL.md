---
name: resolving-merge-conflicts
description: "Use when you need to resolve an in-progress git merge/rebase conflict."
---

1. **See the current state** of the merge/rebase. Check git history, and the conflicting files.

2. **Find the primary sources** for each conflict. Understand deeply why each change was made, and what the original intent was. Read the commit messages, check the PRs, check original issues/tickets.

3. **Resolve each hunk.** Preserve both intents where possible. Where incompatible, pick the one matching the merge's stated goal and note the trade-off. Do **not** invent new behaviour. Always resolve; never `--abort`.

4. Discover the project's **automated checks** and run them, typically typecheck, then tests, then format. Fix anything the merge broke.

5. **Hand off or finish within authorization.** Resolve and verify the conflicts within the authorized scope. Stage only relevant resolved paths when authorized, preserving unrelated staged changes. Commit or continue the merge/rebase only when covered by explicit user authorization; when authorized to finish the operation, continue through all remaining commits. Otherwise report the resolved files, check results, and pending operation without claiming the merge/rebase is complete.
