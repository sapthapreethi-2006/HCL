# Assignment 2 – Git Scenario-Based Assessment (Answers)

> Assumptions: Git 2.28+, bash-style terminal, `main` is the default branch, `origin` is the remote.

---

# Part 1 – Git Fundamentals

## Question 1 – Starting Version Control for a Billing Project

```bash
git init -b main
git status
```

`git status` lists `billing.c`, `utils.c` and `README.md` under *Untracked files*.

---

## Question 2 – Configuring Identity and Making the First Commit

```bash
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"
git add index.html style.css
git commit -m "Add initial landing page"
```

`--global` applies the identity to every repository on this computer.

---

## Question 3 – Committing Only the Finished Work

```bash
git add attendance.py report.py
git commit -m "Add attendance report"
git status
```

The final status shows `notes.txt` as *modified* under "Changes not staged for commit".

---

## Question 4 – Joining a Team by Cloning the Repository

```bash
git clone https://github.com/techsoft/inventory-system.git inventory
cd inventory
git log --oneline
```

---

## Question 5 – Publishing a Local Project to GitHub

```bash
git remote add origin git@github.com:karthik/library-app.git
git push -u origin main
git remote -v
```

`-u` sets `origin/main` as the upstream, so later `git push` / `git pull` need no arguments.

---

## Question 6 – Push Rejected: Syncing with Teammates

```bash
git fetch origin
git log main..origin/main --oneline
git merge origin/main
git push origin main
```

- `git fetch` downloads the remote commits without merging them.
- `git log main..origin/main` shows commits that are on `origin/main` but not on local `main`.

---

## Question 7 – Keeping Passwords and Build Files Out of Git

**.gitignore**

```gitignore
# Secrets
config.env

# Compiler output
build/

# Log files (all), except the audit log
*.log
!audit.log
```

**Commands**

```bash
git status
git add main.c utils.c audit.log .gitignore
git commit -m "Add source files and gitignore"
```

`git status` shows only `.gitignore`, `main.c`, `utils.c` and `audit.log` as untracked. The negation rule `!audit.log` must come *after* `*.log`.

---

## Question 8 – A Password Was Already Committed

**Commands**

```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

`--cached` removes the file from the index only, so the local copy stays on disk.

**Why `.gitignore` alone did not work:** `.gitignore` only affects files that are *untracked*. Since `config.env` was already committed, Git keeps tracking it until it is explicitly removed from the index.

**Other action:** Rahul should immediately change (rotate) the database password, because the old one is still visible in the repository history.

---

## Question 9 – Moving from HTTPS to SSH

```bash
# 1. Generate the key pair
ssh-keygen -t ed25519 -C "rahul@example.com"

# 2. Start the agent and add the private key
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 3. Display the public key (copy it into GitHub -> Settings -> SSH and GPG keys)
cat ~/.ssh/id_ed25519.pub

# 4. Test the connection
ssh -T git@github.com

# 5. Switch the remote to SSH and verify
git remote set-url origin git@github.com:rahul/payroll.git
git remote -v
```

---

## Question 10 – Fixing the Last Commit Before Pushing

**Commands**

```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline
```

**Why not on a pushed commit:** `--amend` replaces the commit with a new one (a new hash), which rewrites history. If teammates already have the old commit, their history diverges from the remote, and fixing it would need a force-push that can overwrite their work.

---

# Part 2 – Branching and Merging

## Question 11 – Building a Feature Without Touching main

```bash
git switch -c feature/search      # or: git checkout -b feature/search
git branch --show-current
git branch
```

---

## Question 12 – Renaming and Cleaning Up Branches

```bash
git branch -m featur/login feature/login
git branch -d feature/signup
git push origin --delete feature/signup
```

`-d` (lowercase) refuses to delete a branch that is not fully merged.

---

## Question 13 – Merging a Finished Feature in a Straight Line

```bash
git switch main
git merge --ff-only feature/search
git log --oneline --graph
```

`--ff-only` makes Git refuse the merge if a fast-forward is not possible. Result: `C1 → C2 → C3 → C4` in a straight line.

---

## Question 14 – Merging Parallel Work with a Merge Commit

```bash
git switch main
git merge --no-ff feature/reports -m "Merge feature/reports into main"
git log --oneline --graph
```

`--no-ff` always creates a merge commit (two parents).

---

## Question 15 – Resolving a Merge Conflict in the Website Title

**Start the merge and list conflicted files**

```bash
git merge feature/footer
git diff --name-only --diff-filter=U      # or: git status
```

**Final content of the conflicting lines in `index.html`** (markers removed)

```html
<title>TechSoft Student Portal</title>
```

**Mark as resolved and complete the merge**

```bash
git add index.html
git commit -m "Merge feature/footer into main"     # or: git merge --continue
```

---

## Question 16 – Cancelling a Risky Merge

```bash
git diff --name-only --diff-filter=U      # lists only conflicted files
git merge --abort
git status
```

`git status` reports: *nothing to commit, working tree clean*.

---

## Question 17 – Rebasing a Feature onto the Latest main

```bash
git switch feature/profile
git rebase main
git log --oneline
git switch main
git merge --ff-only feature/profile
```

After the rebase, the history reads `C1, C2, C3, C4, P1', P2'`, so `main` fast-forwards in a straight line.

---

## Question 18 – Conflict in the Middle of a Rebase

**Final content of the conflicting line in `pricing.c`**

```c
#define DISCOUNT_RATE 15
```

**Resolve and continue**

```bash
git add pricing.c
git rebase --continue
```

**Cancel the whole rebase instead**

```bash
git rebase --abort
```

---

## Question 19 – Merge or Rebase on a Shared Branch?

**Decision: Merge.**

**Justification:** `feature/api` is already pushed and Arun and Kavya are committing on top of it. Rebasing would rewrite commits they already have and require a force-push, which would break their history and could overwrite their work. Merging `main` into the branch adds a new commit without changing existing ones, so it is safe for a shared branch.

**Commands**

```bash
git fetch origin
git merge origin/main
# (resolve conflicts, git add <files>, git commit - only if a conflict occurs)
git push origin feature/api
```

---

## Question 20 – Release Week: Feature Branch to Production

```bash
# 1. Create the branch and commit
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"

# 2. Fetch and merge the latest main
git fetch origin
git merge origin/main
# -> CONFLICT in invoice.c

# 3. Resolve: edit invoice.c, keep BOTH changes, delete the
#    <<<<<<<, =======, >>>>>>> marker lines, then:
git add invoice.c
git commit -m "Merge origin/main into feature/invoice"    # or: git merge --continue

# 4. Push the feature branch
git push -u origin feature/invoice

# 5. Merge into main with a visible merge commit, then push
git switch main
git pull origin main
git merge --no-ff feature/invoice -m "Merge feature/invoice into main"
git push origin main

# 6. Delete the finished branch locally and on origin
git branch -d feature/invoice
git push origin --delete feature/invoice
```

`--no-ff` is required in step 5, because `feature/invoice` already contains `origin/main`, so Git would otherwise fast-forward and create no merge commit.
