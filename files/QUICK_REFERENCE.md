# Finishing a Development Branch — Quick Reference

Use this skill when implementation is complete and all tests pass. Guide the user through structured options for merge, PR, or cleanup.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

---

## Step 1: Verify Tests

Run the project's test suite:

```bash
npm test        # Node.js
cargo test      # Rust
pytest          # Python
go test ./...   # Go
```

**If tests fail — STOP:**

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]

Cannot proceed with merge/PR until tests pass.
```

**NEVER** proceed to Step 2 with failing tests.

---

## Step 2: Determine Base Branch

```bash
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

If ambiguous, ask: "This branch split from main — is that correct?"

---

## Step 3: Present Options

Present **exactly** these 4 options — no added explanation:

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

---

## Step 4: Execute Choice

### Option 1 — Merge Locally

```bash
git checkout <base-branch>
git pull
git merge <feature-branch>
<test command>           # verify tests on merged result
git branch -d <feature-branch>
```

Then proceed to Step 5.

### Option 2 — Push and Create PR

```bash
git push -u origin <feature-branch>

gh pr create --title "<title>" --body "$(cat <<'EOF'
## Summary
<2-3 bullets of what changed>

## Test Plan
- [ ] <verification steps>
EOF
)"
```

Then proceed to Step 5.

### Option 3 — Keep As-Is

Report: "Keeping branch `<name>`. Worktree preserved at `<path>`."

**Do NOT clean up the worktree.**

### Option 4 — Discard

**Confirm first — require exact typed confirmation:**

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

If confirmed:

```bash
git checkout <base-branch>
git branch -D <feature-branch>
```

Then proceed to Step 5.

---

## Step 5: Cleanup Worktree

**Only for Options 1, 2, and 4.**

Check if in a worktree:

```bash
git worktree list | grep $(git branch --show-current)
```

If yes:

```bash
git worktree remove <worktree-path>
```

**For Option 3:** Keep the worktree.

---

## Decision Table

| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | **YES** | — | — | **YES** |
| 2. Create PR | — | **YES** | YES | — |
| 3. Keep as-is | — | — | **YES** | — |
| 4. Discard | — | — | — | **YES** (force) |

---

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Skipping test verification | Merge broken code or create a failing PR | **ALWAYS** verify tests first |
| Open-ended questions | Ambiguous next step | Present exactly 4 structured options |
| Auto worktree cleanup | Remove worktree when still needed (Options 2, 3) | Only cleanup for Options 1 and 4 |
| No confirmation for discard | Accidentally delete work | Require typed "discard" confirmation |

---

## Red Flags

**NEVER:**
- Proceed with failing tests
- Merge without verifying tests on the merged result
- Delete work without typed confirmation
- Force-push without an explicit user request

**ALWAYS:**
- Verify tests before presenting options
- Present exactly 4 options
- Require "discard" typed confirmation for Option 4
- Clean up worktree for Options 1 and 4 only
