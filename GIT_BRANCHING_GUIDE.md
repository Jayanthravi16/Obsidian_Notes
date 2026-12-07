---
title: Git Branching & CI Workflow Guide
tags:
  - git
  - workflow
  - obsidian-notes
  - snapclass
  - ci-cd
created: 2026-12-01
---

# Git Branching & CI Workflow Guide

> [!info] Why Use Feature Branches?
> Keeping `main` clean means your working code is always deployable. You build new features in an isolated **feature branch**, commit freely as you go, and only merge into `main` when the feature is ready—which is also when your GitHub Actions CI runs.

---

## How Branches & CI Work Together

In this project ([`.github/workflows/ci.yml`](../.github/workflows/ci.yml)), CI is configured so you don't waste build time while experimenting:

```mermaid
flowchart LR
    M["main (stable)"] -->|"git switch -c feature/xyz"| F["feature/xyz (your work)"]
    F -->|"git add + git commit"| F
    F -->|"git push -u origin feature/xyz"| R["GitHub feature branch (no CI run)"]
    F -->|"Merge PR or local git merge"| M
    M -->|"Non-doc code changed"| T["Run unit-and-ui-tests (~1 min)"]
    M -->|"Doc-only (*.md / docs/**)"| S["CI Skipped"]
    T -->|"Dockerfile or requirements changed"| D["Run docker-build-and-verify"]
```

> [!note] CI Trigger Rules
> - **Feature branches (`feature/*`):** Pushing commits to a feature branch **does not** trigger GitHub Actions.
> - **Docs only (`*.md`, `docs/**`):** Pushing or merging documentation-only changes **skips** CI.
> - **Push or merge to `main`:** Runs `pytest -v tests/` automatically.
> - **Docker rebuild:** Only runs when `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `requirements.txt`, or `.github/workflows/ci.yml` changes (or when triggered manually via **Actions → Run workflow**).

---

## Step-by-Step Feature Workflow

### Step 1 — Check Your Starting State
Before creating a branch, check where you are and make sure you don't have leftover changes:

```bash
git status
```
- **What it does:** Shows your current branch name, modified files, and untracked files.

```bash
git branch
```
- **What it does:** Lists all local branches. The branch with `*` next to it is the one you're currently on.

---

### Step 2 — Sync `main` First
Always branch off the latest version of `main`:

```bash
git switch main
git pull origin main
```
- `git switch main` — moves you onto the `main` branch.
- `git pull origin main` — fetches and merges the latest commits from GitHub's `main` into your local `main`.

> [!tip] Older Tutorials Use `git checkout`
> You might see `git checkout main` and `git checkout -b <name>` online. `git switch` is the modern, clearer replacement specifically for branches (`git switch main` / `git switch -c <name>`).

---

### Step 3 — Create & Switch to a New Feature Branch
Pick a short, descriptive name using a prefix like `feature/` or `fix/`:

```bash
git switch -c feature/attendance-records
```
- `-c` (**create**) creates the new branch AND switches your working directory onto it immediately.
- Everything you edit and commit from here stays isolated on `feature/attendance-records` without touching `main`.

---

### Step 4 — Save Your Work with Commits
As you build the feature, save small, meaningful checkpoints:

```bash
git status
git add .
git commit -m "Add attendance records table and CSV export"
```
- `git add .` — stages all changed and new files in the repo (anything listed in `.gitignore`, like `.streamlit/secrets.toml` and `lenv/`, is automatically ignored).
  - To stage only specific files instead of everything: `git add src/screens/teacher_screen.py tests/test_app_ui.py`
- `git commit -m "..."` — saves the staged snapshot permanently to your current branch (`feature/attendance-records`).

> [!warning] Never Commit Secrets
> Always run `git status` before `git add .` to verify `.streamlit/secrets.toml` or `.env` never appears under untracked files.

---

### Step 5 — Push Your Feature Branch to GitHub
Push your branch to back up your work (or open a Pull Request later):

```bash
git push -u origin feature/attendance-records
```
- `origin` — the default name for your GitHub remote repository.
- `-u` (**set-upstream**) — links your local branch to the remote branch on GitHub. Next time you commit on this same branch, you only need to type `git push`.

---

### Step 6 — Run Tests Before Merging into `main`
Run the local offline test suite before merging so you know CI will pass:

```bash
./lenv/bin/python -m unittest discover -s tests -v
```

---

### Step 7 — Merge Your Feature into `main`

Choose **either** Option A (GitHub UI) or Option B (Terminal):

#### Option A: Merge via GitHub Pull Request *(Recommended)*
1. Push your feature branch (`git push -u origin feature/attendance-records`).
2. Open your repository on GitHub and click **Compare & pull request**.
3. Ensure the base branch is **`main`** and compare branch is **`feature/attendance-records`**.
4. Click **Create pull request** → review your diff → click **Merge pull request**.
5. Merging creates a commit on `main`, which **triggers your GitHub Actions CI**.
6. Sync your local `main` back to match GitHub:
   ```bash
   git switch main
   git pull origin main
   ```

#### Option B: Merge Locally from the Terminal
```bash
git switch main
git pull origin main
git merge feature/attendance-records
git push origin main
```
- `git switch main` — moves back to `main`.
- `git pull origin main` — ensures `main` isn't behind GitHub.
- `git merge feature/attendance-records` — brings all commits from your feature branch into `main`.
- `git push origin main` — pushes updated `main` to GitHub (**triggers CI**).

---

### Step 8 — Clean Up the Finished Branch
Once merged into `main`, delete the old feature branch so your branch list stays tidy:

```bash
git branch -d feature/attendance-records
```
- `-d` (**delete safely**) deletes the local branch *only if* Git sees it merged to both `HEAD` and its upstream tracking ref (`-D` force-deletes if your PR was squash-merged on GitHub or your local branch moved ahead of `origin/<branch>`).

If you also pushed the branch to GitHub and want to delete it there:
```bash
git push origin --delete feature/attendance-records
```

---

## How `git stash` & `git stash pop` Work

Think of **`git stash`** as a temporary clipboard/drawer inside `.git` for **uncommitted edits**:

- **`git stash`** *(or `git stash push -m "note"`)*:
  1. Takes all your uncommitted edits to tracked files (`modified` / `staged`) and saves them onto a hidden **stash stack** (`stash@{0}`).
  2. Resets your working folder back to a **clean state** matching the last commit—so `git switch main` or `git pull` won't complain about uncommitted changes being overwritten.
  - *(Note: brand-new untracked files are left alone unless you pass `-u`, i.e. `git stash -u`.)*
- **`git stash pop`**:
  1. Pulls the latest saved changes (`stash@{0}`) out of the drawer and **re-applies them** to whatever branch you are currently on.
  2. **Removes** that entry from the stash stack once applied cleanly.
- **Helpful variations:**
  - `git stash list` — see everything currently saved in your stash drawer.
  - `git stash apply` — re-applies `stash@{0}` **without deleting it** from the stash stack (useful if you want to apply the same WIP edits to multiple branches).
  - `git stash drop` — discards the top stash entry if you no longer need it.

> [!tip] Real Example: Moving Accidental Edits onto a New Branch
> ```bash
> git stash                  # 1. Tuck uncommitted edits into the stash drawer
> git switch main            # 2. Switch cleanly to main
> git pull origin main       # 3. Sync main with GitHub
> git switch -c fix/my-fix   # 4. Create a new branch
> git stash pop              # 5. Bring your edits back onto the new branch
> ```

---

## Common Rescue Commands (When Things Go Unexpectedly)

> [!example] "I started editing on `main` by mistake before creating a branch!"
> If you haven't committed yet, just create the branch right now—your uncommitted edits come with you:
> ```bash
> git switch -c feature/my-work
> ```

> [!example] "I need to switch branches, but Git says I have uncommitted changes"
> Temporarily tuck your uncommitted changes away with `stash`, switch branches, then bring them back:
> ```bash
> git stash push -m "wip"
> git switch main
> # ...do what you need, then switch back:
> git switch feature/my-work
> git stash pop
> ```

> [!example] "I want to discard edits to one file and reset it to the last commit"
> ```bash
> git restore path/to/file.py
> ```

> [!example] "I made a typo in my last commit message (before pushing)"
> ```bash
> git commit --amend -m "New fixed commit message"
> ```

> [!example] "I hit a merge conflict during `git merge`"
> 1. Run `git status` to see which files have conflicts (`both modified`).
> 2. Open the file, look for `<<<<<<<`, `=======`, `>>>>>>>` markers, keep the code you want, and delete the markers.
> 3. Mark it resolved and finish the merge:
>    ```bash
>    git add path/to/resolved_file.py
>    git commit
>    ```

---

## Quick Reference Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Check current branch & changed files | `git status` |
| List all local branches | `git branch` |
| Create & switch to a new branch | `git switch -c feature/<name>` |
| Switch to an existing branch | `git switch <branch>` |
| Pull latest updates into current branch | `git pull origin <branch>` |
| Stage all changes | `git add .` |
| Stage one specific file | `git add <file>` |
| Unstage a file (keep edits) | `git restore --staged <file>` |
| Commit staged changes | `git commit -m "message"` |
| Push new branch first time | `git push -u origin <branch>` |
| Merge `<branch>` into current branch | `git merge <branch>` |
| Delete a merged local branch | `git branch -d <branch>` |
| Delete a remote branch on GitHub | `git push origin --delete <branch>` |
| View recent commit history | `git log --oneline -n 10` |
| Temporarily save & restore WIP edits | `git stash` / `git stash pop` |
| List or apply stash without deleting | `git stash list` / `git stash apply` |
