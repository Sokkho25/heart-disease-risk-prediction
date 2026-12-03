# Merge Conflict Notes

## 1. Conflict Overview
- **Conflicting File:** `README.md` (line 5)
- **Branches Involved:** `main` and `proposal` (during Pull Request #1: `proposal` → `main`)
- **Triggering Command:** `git merge main` while checked out on `proposal`

## 2. Competing Changes
Both branches modified the same status line in `README.md` independently after diverging from commit `b0d7934`:

- **Original baseline (`b0d7934`):**
  ```markdown
  **Project Status:** Initial repository setup complete; awaiting proposal review.
  ```
- **Edit on `main` (`dfb7d02`):**
  ```markdown
  **Project Status:** Active — baseline dataset verified on main branch.
  ```
- **Edit on `proposal` (`f4cde26`):**
  ```markdown
  **Project Status:** Proposal submitted via PR #1 for classification study review.
  ```

## 3. Git Conflict Output & Markers
Running `git merge main` on `proposal` produced:
```text
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

Git inserted the following conflict markers into `README.md`:
```markdown
<<<<<<< HEAD
**Project Status:** Proposal submitted via PR #1 for classification study review.
=======
**Project Status:** Active — baseline dataset verified on main branch.
>>>>>>> main
```

## 4. Manual Resolution Steps
1. Inspected `README.md` to review both incoming (`main`) and current (`HEAD` / `proposal`) changes.
2. Edited `README.md` manually to preserve both status updates in a single coherent line and removed all `<<<<<<<`, `=======`, and `>>>>>>>` markers:
   ```markdown
   **Project Status:** Active — baseline dataset verified on main; research proposal submitted via PR #1 for classification study review.
   ```
3. Verified no conflict markers remained in `README.md`.
4. Staged the resolved file (`git add README.md`), created this `CONFLICT_NOTES.md` file (`git add CONFLICT_NOTES.md`), and completed the merge commit on `proposal`.
5. Pushed `proposal` to GitHub (`git push origin proposal`) so Pull Request #1 became conflict-free and ready to merge into `main`.
