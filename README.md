# Git Debugging Exercise Solution

This repository has been fixed as part of the Git debugging exercise. Below is a summary of the fixes and the technical approach taken.

## Task 1: History Inspection

Problematic commits identified:

- **Mixed Changes**: `2ee27fa` ("quick fix") touched README, config, and notes.
- **Incorrect Content**: `4a0530f` introduced an error in `todo.txt`.
- **Sensitive Info**: `f6cd227` leaked an API key in `secrets.txt`.

## Task 2: Clean Up Commit History

The "quick fix" commit was split into 3 logical commits using **Interactive Rebase** (`git rebase -i`):

1. `feat: Add configuration file`
2. `docs: Update README with feature list`
3. `refactor: Update project status in notes`

## Task 3: Fix the Mistake Safely

The incorrect line in `todo.txt` was removed using `git revert`.
**Why Revert?** Revert creates a new commit that undoes the changes, which is safer for shared history than a reset, as it preserves the timeline and avoids force-pushing.

## Task 4 & 6: Rebase and Sync

The `feature/login` branch was rebased onto `main`.
**Why Rebase vs Merge?** Rebase was chosen to maintain a linear project history. It makes the history cleaner and easier to follow than a merge commit, especially for a single feature branch. Conflicts in `notes.txt` were resolved by combining the valid changes from both branches.

## Task 5: Remove Leaked Secrets

The API key was removed from `secrets.txt` and replaced with a placeholder.
**Production Scenario Approach:**
If this happened in production, I would:

1. **Immediately revoke/rotate the secret** (this is the most critical step).
2. Use `git filter-repo` or `BFG Repo-Cleaner` to completely scrub the secret from the entire Git history.
3. Update CI/CD environments with the new secret.
4. Notify the security team and audit logs for any unauthorized access.

## Task 7: Recover Lost Commit (Bonus)

Successfully recovered commit `104d95f` ("feat: Add helper documentation") using `git reflog`.
**Process:**

1. Ran `git reflog` to see the history of HEAD movements.
2. Located the commit hash that was lost after a `git reset`.
3. Cherry-picked the lost commit back into the `feature/login` branch.

## How to Avoid These Issues in a Team

- Use **Pre-commit hooks** to scan for secrets (e.g., `gitleaks`).
- Enforce **Code Reviews** for all Pull Requests.
- Use **Feature Branches** and linear rebase-based workflows for cleaner history.
- Write **Atomic Commits** that focus on a single logical change.
