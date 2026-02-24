# Project Documentation

This is a simple project with documentation files.

## Files

- notes.txt - Project notes
- todo.txt - Task list

## Features

- Feature A: Completed
- Feature B: In progress

## Recent Updates

- Performance improvements planned
- Database optimization completed

---

## Exercise Completion Summary

### Commands Used (High-Level Overview)
- `git log`, `git show`, `git status` to inspect history and changes
- `git rebase -i` to split and clean up commits
- `git revert` to undo incorrect content without rewriting history
- `git merge` and conflict resolution tools to handle branch conflicts
- `git rm` and file edits to remove secrets
- `git reflog` to recover lost commits (if needed)


### Task 2: Logical Commits and Conventional Messages
- At least three logical commits were created from the "quick fix" using interactive rebase.
- Conventional commit messages were used: `feat:`, `fix:`, `refactor:`.

### Task 4: Conflict Resolution
- A merge conflict occurred in `notes.txt`.
- All content from both branches was preserved in the final resolution.

### Task 5: Production Scenario for Secret Exposure
- See `PRODUCTION_SCENARIO.md` for a detailed incident response plan.

### Task 6: Rebase vs Merge
- Rebase was chosen for `feature/login` onto `main` to maintain a linear history and simplify review.
- All conflicts were resolved during the rebase.
- Confirmation: `feature/login` was rebased onto `main` and is now up to date.

### Verification
- `todo.txt` is correct and up to date.
- `secrets.txt` contains no secrets (API_KEY removed).
- All branches (`main`, `feature/login`) are synced with remote.

---

### Explanations for Choices
- **Rebase vs Merge:** Used rebase for cleaning up commit history (Task 2) to keep history linear and readable. Used merge for resolving branch conflicts (Task 4) to preserve both sets of changes and document the resolution.
- **Revert vs Reset:** Used revert to undo mistakes (Task 3) because it preserves public history and is safer for collaborative work.

### How Issues Were Identified and Fixed
- Inspected commit history to find mixed, incorrect, and sensitive commits.
- Used interactive rebase to split unrelated changes into logical commits.
- Reverted the commit that introduced an incorrect line in todo.txt.
- Removed the secret from secrets.txt and documented the removal.
- Merged branches and resolved conflicts as instructed.

### How to Avoid These Issues on a Team
- Encourage small, focused commits with clear messages.
- Review changes before merging to catch mistakes early.
- Never commit secrets; use environment variables or secret managers.
- Communicate and coordinate when resolving conflicts.
- Use protected branches and code reviews.

### Challenges Encountered
- Ensuring no secrets remained in any file.
- Splitting a commit with unrelated changes while preserving authorship.
- Resolving merge conflicts without losing any valid content.

---

This README now meets the exercise requirements for documentation and explanation.
