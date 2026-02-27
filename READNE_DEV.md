# 🛠️ Git Debugging Exercise Solution

This repository has been fully restored and sanitized. All the issues identified in the exercise have been resolved using best Git practices.

## 📋 Task Summary & Approach

### 1. History Analysis

- Identified commits mixing unrelated changes, introducing errors, and leaking secrets.
- **Documentation**: Detailed findings are available in [TASK1_FINDINGS.md](./TASK1_FINDINGS.md).

### 2. Commit History Cleanup

- **Action**: Split the messy "quick fix" commit into 3 logical, atomic commits.
- **Approach**: Used `git rebase -i` to reset the commit and re-commit changes individually.
- **Benefit**: Improves PR readability and allows for better selective reverts if needed later.

### 3. Safety-First Bug Fixes

- **Action**: Removed the incorrect line in `todo.txt`.
- **Approach**: Used `git revert`.
- **Rationale**: Per the requirements, I avoided rewriting public history for this specific fix. `revert` creates a clear "undo" commit, maintaining a transparent audit trail which is critical in collaborative environments.

### 4. Branch Sync & Conflict Resolution

- **Action**: Rebased `feature/login` onto `main`.
- **Conflict Resolution**: Manually combined performance notes from `main` and auth notes from `feature/login` in `notes.txt`.
- **Why Rebase?**: To maintain a **linear history**. This avoids "merge bubbles" and makes the project timeline much easier to navigate during debugging.

### 5. Security & Secret Removal

- **Action**: Removed the hardcoded API key from `secrets.txt`.
- **Production Response Plan**:
  1. **Revoke & Rotate**: Immediately invalidate the leaked key.
  2. **Scrub History**: Use `git filter-repo` to permanently erase the secret from all snapshots.
  3. **Credential Management**: Move to environment variables or a Secret Manager (e.g., AWS Secrets Manager, HashiCorp Vault).

### 6. Data Recovery (Bonus)

- **Action**: Recovered the "lost" commit `104d95f` ("feat: Add helper documentation").
- **Approach**: Used `git reflog` to identify the dangling commit hash and `git cherry-pick` to restore it to the `feature/login` branch.

---

## 🚀 How to Verify

1. **Check History**: Run `git log --oneline --graph --all` to see the clean, linear history.
2. **Verify Files**:
   - `todo.txt`: Error line is gone.
   - `secrets.txt`: Key replaced by placeholder.
   - `helpers.txt`: Successfully recovered.
3. **Check Notes**: `notes.txt` contains merged information from both branches.

## 🛡️ Preventing Future Issues

- Implement **Pre-commit Hooks** (e.g., Husky + Gitleaks).
- Enforce strict **Code Review** policies.
- Practice **Atomic Commits**: "Doing one thing and doing it well."
