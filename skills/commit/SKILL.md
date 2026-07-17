---
name: commit
description: Runs build/type checks, then commits current branch, opens a PR to dev/main, and merges it. Invoke when user says '/skill:commit' to ship changes.
---

# Commit (PR → dev/main → merge)

Ships the **current branch** through a PR into the target branch:

- Verifies you are **not** on protected branches (`dev`, `main`, `master`)
- Detects which package(s) changed and runs their **typecheck/build**
- Commits, pushes, creates a PR, and merges the PR

## Hard Rules

- Stop immediately if current branch is `dev`, `main`, or `master`
- Do not create a new branch; use the current branch only
- Do not proceed if build/typecheck fails
- Do not proceed if PR creation fails
- Never stage secrets (`.env*`, credentials files)

## Workflow

### 0) Branch Guard

```bash
BRANCH=$(git branch --show-current)
if [ -z "$BRANCH" ]; then echo "Detached HEAD. Checkout a feature branch first."; exit 1; fi
if [ "$BRANCH" = "dev" ] || [ "$BRANCH" = "main" ] || [ "$BRANCH" = "master" ]; then
  echo "Refusing to run on protected branch: $BRANCH"
  exit 1
fi
```

### 1) Ensure There Are Changes

```bash
if [ -z "$(git status --porcelain)" ]; then echo "No changes to commit."; exit 1; fi
```

### 2) Detect Changed Packages

```bash
CHANGED=$(git status --porcelain | cut -c4-)
HAS_BACKEND=$(echo "$CHANGED" | grep -q "^backend/" && echo 1 || echo 0)
HAS_FRONTEND=$(echo "$CHANGED" | grep -q "^frontend/" && echo 1 || echo 0)
```

### 3) Build + Typecheck Gates (only for changed packages)

```bash
if [ "$HAS_BACKEND" = "1" ]; then
  cd backend && npm run type-check && npm run build && cd ..
fi
if [ "$HAS_FRONTEND" = "1" ]; then
  cd frontend && npm run typecheck && npm run build && cd ..
fi
```

### 4) Stage Safely

```bash
git add -A
git reset HEAD -- .env .env.* 2>/dev/null || true
```

### 5) Create Commit (Conventional Commits)

```bash
# Type: fix|feat|chore|refactor|test|docs|build|ci|perf|revert
# Scope: backend|frontend|monorepo
git commit -m "feat(scope): description"
```

### 6) Push Current Branch

```bash
git push -u origin "$BRANCH"
```

### 7) Create PR (requires gh CLI)

```bash
if ! command -v gh &> /dev/null; then echo "gh CLI is required."; exit 1; fi
gh auth status

TITLE=$(git log -1 --pretty=%s)
gh pr create --base dev --head "$BRANCH" --title "$TITLE" --body "## Summary\n- Changes described\n\n## Validation\n- Build and tests passed"
```

### 8) Merge PR

```bash
PR_NUMBER=$(gh pr view "$BRANCH" --json number --jq '.number')
gh pr merge "$PR_NUMBER" --merge --delete-branch=false
```

## Output

- Branch name
- Commit SHA + subject
- PR URL
- Merge status
