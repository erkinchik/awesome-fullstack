> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Git]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Git — Interview Prep

> [!important]
> Git questions test both conceptual understanding and practical workflow knowledge. These come up at every seniority level. Be ready to walk through commands live.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| 1 | [[#git merge vs git rebase]] | 🔴 High priority |
| 2 | [[#git cherry-pick]] | 🟡 Medium |
| 3 | [[#Git Branching Strategies]] | 🔴 High priority |
| 4 | [[#Resolving Merge Conflicts]] | 🟡 Medium |
| 5 | [[#git reset vs git revert vs git checkout]] | 🔴 High priority |
| 6 | [[#Interactive Rebase]] | 🟡 Medium |
| 7 | [[#git stash]] | 🟢 Easy |
| 8 | [[#git bisect]] | 🟡 Medium |
| 9 | [[#Conventional Commits]] | 🟢 Easy |
| 10 | [[#Pre-commit Hooks]] | 🟡 Medium |

---

## git merge vs git rebase
🔴 High priority

**The question:** What is the difference between `git merge` and `git rebase`? When do you use each?

**git merge:**
Integrates changes from one branch into another by creating a new **merge commit** that has two parents.

```
main:    A──B──C──────────M
                 \       /
feature:          D──E──F
```

- Preserves the full history of when branches diverged and merged
- Non-destructive — doesn't change existing commits
- Creates a merge commit (noise in history, but honest record)
- Safe to use on shared/remote branches

```bash
git checkout main
git merge feature/login
```

**git rebase:**
Replays the commits from one branch on top of another, creating **new commits** with new SHAs. The history becomes linear.

```
Before:          After rebase:
main:    A──B──C      main:    A──B──C──D'──E'──F'
             \
feature:      D──E──F
```

- Linear, clean history — easier to read `git log`
- Rewrites commit history (new SHAs) — **never rebase shared/public branches**
- Makes `git bisect` and `git log` much cleaner

```bash
git checkout feature/login
git rebase main          # replay feature commits on top of main
```

**Decision:**
- Use **merge** for: integrating `main` into a long-lived feature branch (preserving context), merging PRs (clear record of what was integrated and when)
- Use **rebase** for: cleaning up local commits before opening a PR, keeping a feature branch up to date with main locally

> [!warning]
> **Golden rule of rebase:** Never rebase commits that have been pushed to a shared remote branch. Rebasing rewrites history; if others have based work on those commits, it causes serious conflicts. The rule: "rebase local, merge public."

---

## git cherry-pick
🟡 Medium

**The question:** What is `git cherry-pick` and when would you use it?

`git cherry-pick` applies the changes from a specific commit (or range of commits) onto the current branch, creating a new commit with the same changes but a different SHA.

```bash
git cherry-pick <commit-sha>
git cherry-pick abc123..def456   # range (exclusive start)
git cherry-pick abc123^..def456  # range (inclusive start)
```

**Use cases:**

1. **Hotfix to multiple branches** — You fixed a bug on `main`. You need that fix on `release/v1.2` too, without merging all of main.
```bash
git checkout release/v1.2
git cherry-pick a1b2c3d
```

2. **Salvaging a commit from a wrong branch** — You committed to `main` by mistake. Cherry-pick it to the feature branch, then revert from main.

3. **Selectively pulling changes** — You only want specific commits from a colleague's branch, not the entire branch.

**Caveats:**
- Creates a duplicate commit (same diff, different SHA) — can cause confusion if both versions later merge together
- If the commit depends on other commits not in the target branch, you'll get conflicts
- Prefer merge/rebase when you need an entire branch

> [!tip]
> After cherry-picking a hotfix, remember to also apply it forward (to main / development branch) so it doesn't get lost in the next release.

---

## Git Branching Strategies
🔴 High priority

**The question:** Compare GitFlow, GitHub Flow, and trunk-based development.

### GitFlow
Two permanent branches (`main`, `develop`) plus short-lived branches:
- `feature/*` → branches off `develop`, merges back to `develop`
- `release/*` → branches off `develop`, merges to `main` and back to `develop`
- `hotfix/*` → branches off `main`, merges to both `main` and `develop`

```
main:     ──────────────────────────────────────────── (production tags)
               ↑ merge                        ↑ merge
develop:  ─────────────────────────────────────────────
            ↑ merge          ↑ merge
feature:  ──────           ──────────
```

Pros: Structured, good for scheduled releases, clear separation of in-progress work from stable code.
Cons: Complex, many long-lived branches, slow integration, not suited for CD.

### GitHub Flow
Simple: `main` is always deployable. Feature branches are short-lived.
1. Create feature branch from `main`
2. Make commits
3. Open PR, review
4. Merge to `main`
5. Deploy immediately (or via CI/CD)

Pros: Simple, fast, enables CD, good for web services deployed continuously.
Cons: Requires feature flags for long-running features, requires robust CI/CD.

### Trunk-Based Development
Everyone commits to `main` (trunk) directly or via very short-lived branches (1-2 days max). Feature flags control what's visible to users.

Pros: Maximum integration frequency, no merge hell, forces small commits, ideal for CI/CD.
Cons: Requires mature CI/CD pipeline, feature flags management, discipline.

**Recommendation:** GitFlow for teams with scheduled releases (mobile apps, versioned software). GitHub Flow or Trunk-Based for teams shipping web services continuously.

> [!tip]
> At a senior level, advocate for trunk-based development with feature flags. It's what high-performing teams (Google, Facebook, Netflix) use. It forces small commits and continuous integration in the true sense.

---

## Resolving Merge Conflicts
🟡 Medium

**The question:** How do you resolve merge conflicts?

A merge conflict occurs when two branches have modified the same part of the same file and Git can't determine which change should prevail.

**Step-by-step:**
```bash
git checkout feature/my-feature
git merge main   # conflict!

# Git marks conflicts in files:
<<<<<<< HEAD (your branch)
const timeout = 5000;
=======
const timeout = 3000;
>>>>>>> main
```

1. **Identify conflicts:** `git status` shows files with conflicts (marked as "both modified")
2. **Open each file** — decide which version to keep, or combine both
3. **Remove conflict markers** — the `<<<<<<<`, `=======`, `>>>>>>>` lines
4. **Stage resolved files:** `git add <file>`
5. **Complete the merge:** `git commit`

**Tools to help:**
```bash
git mergetool          # Opens configured visual merge tool
# Or use VS Code's built-in merge editor (shows 3-way diff)
```

**Preventing conflicts:**
- Integrate frequently (short-lived branches)
- Small, focused commits
- Clear module ownership
- Avoid mass reformatting in separate commits

**If you want to abort:**
```bash
git merge --abort   # Return to pre-merge state
```

> [!tip]
> Mention `git rerere` (Reuse Recorded Resolution) — Git can record how you resolved a conflict and apply the same resolution automatically next time it sees the same conflict. Useful for long-lived branches.

---

## git reset vs git revert vs git checkout
🔴 High priority

**The question:** When do you use `git reset`, `git revert`, and `git checkout`?

### git reset
Moves the branch pointer backward in history. Can change what's in the index (staging) and working directory.

```bash
git reset --soft HEAD~1   # Undo last commit, keep changes staged
git reset --mixed HEAD~1  # Undo last commit, keep changes unstaged (default)
git reset --hard HEAD~1   # Undo last commit, DISCARD all changes (destructive!)
```

- Use for: undoing local commits before pushing. **Never reset public history.**
- `--hard` destroys work — use with caution

### git revert
Creates a **new commit** that undoes the changes of a previous commit. Does not rewrite history.

```bash
git revert abc123         # Creates a "Revert" commit
git revert abc123..def456 # Revert a range of commits
git revert --no-commit abc123  # Stage the revert without committing
```

- **Safe for public branches** — history is preserved, nothing is rewritten
- Use when you need to undo something that's already been pushed and shared

### git checkout / git restore
- `git checkout <branch>` — switch branches
- `git checkout <file>` — discard unstaged changes in a file (restore it from the index/staging area; same as `git restore <file>`). To restore from the last commit: `git checkout HEAD -- <file>` / `git restore --source=HEAD <file>`
- Modern syntax: `git restore <file>` (same as above, more explicit)
- `git checkout <sha> -- <file>` — restore a file to its state at a specific commit

**Summary:**

| Command | Rewrites history? | Safe for public? | Use when |
|---------|------------------|-----------------|----------|
| `reset` | Yes | No | Undo local commits before push |
| `revert` | No | Yes | Undo pushed commits |
| `restore` | No | Yes | Discard local file changes |

> [!important]
> The key interview point: `git reset --hard` is destructive and should never be used on pushed commits. `git revert` is always safe. Know when NOT to use reset.

---

## Interactive Rebase
🟡 Medium

**The question:** What is interactive rebase and what can you do with it?

Interactive rebase (`git rebase -i`) lets you rewrite commit history for a range of commits. It opens an editor where you specify what to do with each commit.

```bash
git rebase -i HEAD~4   # Interactively rebase the last 4 commits
git rebase -i main     # Rebase all commits since diverging from main
```

The editor shows:
```
pick a1b2c3d Add user model
pick e4f5g6h Fix typo
pick h7i8j9k Add auth middleware
pick k1l2m3n WIP - more auth

# Commands:
# p, pick   = use commit as-is
# r, reword = use commit, but edit the message
# e, edit   = use commit, but stop to amend
# s, squash = combine with previous commit (keeps both messages)
# f, fixup  = combine with previous commit (discards this message)
# d, drop   = remove commit entirely
# reorder lines to reorder commits
```

**Common workflows:**

**Squashing commits before PR review:**
```
pick a1b2c3d Add user authentication feature
f e4f5g6h   Fix typo in variable name
f h7i8j9k   Address code review comments
f k1l2m3n   Fix lint errors
```
Result: one clean commit instead of four noisy ones.

**Rewording a commit message:**
```
r a1b2c3d Add user authentication feature  # change 'pick' to 'r'
```

> [!warning]
> Like regular rebase, interactive rebase rewrites history (new SHAs). Only use on commits that haven't been pushed, or on a branch where all collaborators know the history will be rewritten.

---

## git stash
🟢 Easy

**The question:** What is `git stash` and when would you use it?

`git stash` saves your current uncommitted changes (both staged and unstaged) and reverts your working directory to the last commit, giving you a clean slate.

```bash
git stash                         # Stash all changes
git stash push -m "WIP: login UI" # Stash with a description
git stash list                    # View all stashes
git stash pop                     # Apply most recent stash and remove it
git stash apply stash@{2}         # Apply a specific stash (keep it in list)
git stash drop stash@{2}          # Delete a specific stash
git stash clear                   # Delete all stashes
git stash branch feature/xyz      # Create a branch from stash
```

**Use cases:**
- You're in the middle of something when an urgent bugfix is needed. Stash your work, fix the bug, pop the stash.
- You committed to the wrong branch. Stash, checkout correct branch, pop.
- You want to test a clean state without losing work.

> [!tip]
> By default, `git stash` doesn't stash untracked files (new files). Use `git stash -u` (or `--include-untracked`) to include them. Use `git stash -a` to include ignored files too.

---

## git bisect
🟡 Medium

**The question:** What is `git bisect` and how do you use it to find bugs?

`git bisect` uses binary search through your commit history to find the commit that introduced a bug. Instead of checking commits one by one, it narrows down the search logarithmically.

```bash
git bisect start
git bisect bad                 # Current commit is broken
git bisect good v1.2.0         # Tag/commit where it worked

# Git checks out a commit halfway between good and bad
# Test the code, then tell git:
git bisect good    # This commit is fine
# or
git bisect bad     # This commit is broken

# Repeat until Git identifies the exact bad commit:
# "abc123 is the first bad commit"

git bisect reset   # Return to original HEAD
```

**Automated bisect:**
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
git bisect run npm test -- --testPathPattern="failing-test"
# Git automatically runs the command after each checkout
# Return code 0 = good, non-zero = bad
```

**Why it matters:**
- A repo with 1000 commits: manual search = up to 1000 checks. Bisect = ~10 checks (log₂(1000) ≈ 10).
- Essential skill for tracking down regressions.

> [!tip]
> `git bisect run` with an automated test is very powerful. If you can write a script that reliably reproduces the bug, bisect can find the culprit commit fully automatically.

---

## Conventional Commits
🟢 Easy

**The question:** What are Conventional Commits?

A specification for writing standardized commit messages that are human and machine-readable.

**Format:**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat` — A new feature → triggers a MINOR version bump
- `fix` — A bug fix → triggers a PATCH version bump
- `docs` — Documentation changes only
- `style` — Formatting changes (no logic change)
- `refactor` — Code change that's neither a fix nor feature
- `perf` — Performance improvement
- `test` — Adding or modifying tests
- `build` — Build system / dependency changes
- `ci` — CI/CD configuration changes
- `chore` — Maintenance tasks

**Breaking changes** — add `!` after type or add `BREAKING CHANGE:` footer → triggers a MAJOR version bump.

**Examples:**
```
feat(auth): add JWT refresh token support

fix(payment): prevent double charge on retry

feat!: remove support for Node.js 14

BREAKING CHANGE: minimum Node.js version is now 18
```

**Benefits:**
- Enables **semantic versioning automation** (tools like `semantic-release`, `standard-version`)
- Auto-generates changelogs
- Makes `git log` scannable
- Communicates intent clearly to reviewers

---

## Pre-commit Hooks
🟡 Medium

**The question:** What are Git hooks and how do you use pre-commit hooks?

**Git hooks** are scripts that Git executes automatically before or after events such as commit, push, and merge. They live in `.git/hooks/`.

**Useful hooks:**
- `pre-commit` — Runs before a commit is created. Use to: run linters, formatters, type checks, tests.
- `commit-msg` — Validates the commit message format (enforce Conventional Commits).
- `pre-push` — Runs before pushing. Use to: run full test suite, prevent pushing broken code.

**Managing hooks with Husky (Node.js):**
```bash
npm install --save-dev husky lint-staged
npx husky init
```

`.husky/pre-commit`:
```bash
#!/bin/sh
npx lint-staged
```

`package.json`:
```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{js,json,md}": ["prettier --write"]
  }
}
```

**Commit message validation with commitlint:**
```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

`.husky/commit-msg`:
```bash
#!/bin/sh
npx --no -- commitlint --edit $1
```

**Benefits:**
- Prevents bad code from entering the repository
- Enforces standards automatically (no "please remember to run the linter")
- Fast feedback — catches issues locally before CI runs

> [!tip]
> Husky + lint-staged is the standard combo for Node.js projects. `lint-staged` ensures you only lint changed files (fast), not the entire codebase. Always include in new project setup.
