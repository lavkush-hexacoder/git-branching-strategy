# Git Branching Strategy Guide

## Overview
This document outlines the lightweight git branching strategy for the frontend application (`git-branching-strategy`). This strategy ensures stable releases, clear staging-to-production flow, and safe rollbacks while maintaining team productivity.

---

## Branch Structure

### 1. **Main Branches**

#### `main` (Production Branch)
- **Purpose**: Always production-ready, contains code currently deployed in production
- **Protection**: Highly protected, requires pull request reviews
- **Deployment**: Production deploys ONLY from tagged commits on main
- **Naming**: `main`
- **Merge Strategy**: Merge commits from `release/*` branches and `hotfix/*` branches only
- **Tags**: All production releases are tagged (e.g., `v1.1.0`, `v1.1.0`)
- **PR Required**: ✅ **YES**

#### `develop` (Integration Branch)
- **Purpose**: Integration branch for all feature development
- **Created From**: `main`
- **Protection**: Protected, requires pull request reviews
- **Naming**: `develop`
- **Merge Strategy**: Merge commits from `feature/*` branches
- **PR Required**: ✅ **YES**
- **Code Freeze**: No PRs merged during code freeze period (when release branch is active)

---

### 2. **Supporting Branches**

#### Feature Branches (`feature/*`)
- **Purpose**: Develop new features or enhancements
- **Naming Convention**: `feature/<short-description>`
  - Example: `feature/add-3d-configurator`
  - Example: `feature/user-authentication`
  - Example: `feature/dark-mode-toggle`
- **Created From**: `develop`
- **Merged Into**: `develop`
- **Lifetime**: Temporary, deleted after merge
- **PR Required**: ✅ **YES** (to merge into develop)
- **Best Practices**:
  - Pull and rebase from `develop` before creating PR
  - Keep features small and focused
  - Regularly sync with `develop` to avoid merge conflicts

#### Issue Branches (`issue/*`)
- **Purpose**: Fix bugs or issues identified during QA/UAT on release branch
- **Naming Convention**: `issue/<ticket-or-description>`
  - Example: `issue/fix-price-calculation`
  - Example: `issue/broken-submit-button`
  - Example: `issue/JIRA-456-payment-flow`
- **Created From**: `release/*` (active release branch)
- **Merged Into**: `release/*` (same release branch)
- **Lifetime**: Very short, only during release QA period
- **PR Required**: Yes
- **Important**: These are NOT merged into develop; they go to release only

#### Hotfix Branches (`hotfix/*`)
- **Purpose**: Urgent fixes for production issues
- **Naming Convention**: `hotfix/<issue-description>`
  - Example: `hotfix/fix-login-api`
  - Example: `hotfix/critical-payment-bug`
  - Example: `hotfix/security-patch`
- **Created From**: `main` (current production code)
- **Merged Into**: `main` first, then `develop` (NOT into release)
- **Lifetime**: Very short, immediate merge after fix
- **Deployment**: Immediate deployment to production after merge to main
- **PR Required**: ✅ **YES** (to main and develop)
- **Important**: Next merge of develop into release will automatically include the hotfix

#### Release Branches (`release/*`)
- **Purpose**: Prepare for production release, QA/UAT, and version bumping
- **Naming Convention**: `release/<version>`
  - Example: `release/1.3.0`
  - Example: `release/2.0.0`
- **Created From**: `develop`
- **Merged Into**: `main` (for production) AND `develop` (to keep history)
- **Lifetime**: Short (QA/UAT period, typically 1-3 days)
- **PR Required**: ✅ **YES**
- **Code Freeze**: When release branch is created, code freeze starts on develop
- **Activities**:
  - Run `npm version patch|minor|major` in this branch to update package.json
  - QA and UAT testing on staging environment
  - Bug fixes via `issue/*` branches
  - NO new features allowed
- **Code Freeze Ends**: After release is merged to main and develop

---

## Workflow Examples

### Feature Development Workflow

```bash
# 1. Start from develop
git checkout develop
git pull origin develop

# 2. Create feature branch
git checkout -b feature/add-dashboard

# 3. Work on feature, commit regularly
git add .
git commit -m "feat: add dashboard layout"
git commit -m "feat: implement dashboard widgets"

# 4. Pull and rebase before creating PR (IMPORTANT!)
git fetch origin
git pull --rebase origin develop

# 5. Push feature branch
git push feature/add-dashboard

# 6. Create Pull Request to develop
# - Add reviewers
# - Link ticket/issue
# - Pass CI/CD checks
# - Wait for approval

# 7. After merge, delete feature branch
git branch -d feature/add-dashboard
git push origin --delete feature/add-dashboard
```

### Hotfix Workflow (Production Emergency)

```bash
# 1. Start from main (current production code)
git checkout main
git pull origin main

# 2. Create hotfix branch
git checkout -b hotfix/fix-login-api

# 3. Make the fix
git add .
git commit -m "fix: resolve authentication token expiry issue"

# 4. Optionally bump the version
npm version patch

# 5. Push hotfix branch
git push origin hotfix/fix-login-api

# 6. Create PR to main (emergency review)
# - Get immediate review
# - Pass critical CI checks
# Production deployment happens from here

# 8. Merge hotfix to develop (NOT to release)
git checkout develop
git pull origin develop
git merge hotfix/fix-login-api
git push origin develop

# 9. Delete hotfix branch
git branch -d hotfix/fix-login-api
git push origin --delete hotfix/fix-login-api

# Note: Next develop -> release merge will include this hotfix
```

### Issue Fix Workflow (During QA/UAT on Release)

```bash
# 1. Start from active release branch
git checkout release/1.3.0
git pull origin release/1.3.0

# 2. Create issue branch
git checkout -b issue/fix-price-calculation

# 3. Fix the issue
git add .
git commit -m "fix: correct price calculation in checkout"

# 4. Push issue branch
git push origin issue/fix-price-calculation

# 5. Create PR to release branch (same release)
# - Get quick review
# - Merge back to release/1.3.0

# 6. After merge, delete issue branch
git branch -d issue/fix-price-calculation
git push origin --delete issue/fix-price-calculation

# Note: Issue fixes are NOT merged to develop directly
# They will be included when release merges back to develop
```

### Release Workflow (Complete Cycle)

```bash
# ========== STEP 1: Create Release Branch ==========
# 1. Start from develop
git checkout develop
git pull origin develop

# 2. Create release branch
git checkout -b release/1.3.0


# 3. Push release branch
git push origin release/1.3.0
git push --tags

# ========== CODE FREEZE STARTS ==========
# No PRs merged to develop until release is complete

# ========== STEP 2: QA/UAT Period ==========
# 4. Deploy release/1.3.0 to staging for QA/UAT
# QA team tests on staging environment

# 5. If bugs are found during QA, create issue/* branches
git checkout -b issue/fix-submit-button release/1.3.0
# Repeat for each bug found
# Fix bug, commit, create PR to release/1.3.0
# 6. Bump version in package.json using npm version
npm version 1.3.0
# This creates a commit with version update

# ========== STEP 3: Release Approval ==========
# 7. After QA approval, create PR from release/1.3.0 to main
# Get required approvals
# Merge release branch to main

# ========== STEP 4: Tag and Deploy ==========
# 8. Tag the release on main
git checkout main
git pull origin main
git tag -a v1.3.0 -m "Release version 1.3.0"
git push origin v1.3.0


# 9. Deploy production from tag ONLY
# Deploy v1.3.0 to production
# create release with the tag v1.3.0 in github

# ========== STEP 5: Merge Back to Develop ==========
# 10. Create PR from release/1.3.0 to develop
# This brings all issue fixes back to develop
git checkout develop
git pull origin develop
git merge release/1.3.0
git push origin develop

# ========== CODE FREEZE ENDS ==========

# 11. Delete release branch
git branch -d release/1.3.0
git push origin --delete release/1.3.0
```

---

## Branch Protection Rules

### `main` Branch
- ✅ Require pull request reviews (minimum 2 approvers)
- ✅ Require status checks to pass before merging
  - Build successful
  - Tests passing
  - Linting passing
  - Security scan passing
- ✅ Require conversation resolution before merging
- ✅ Do not allow force pushes
- ✅ Do not allow deletions
- ✅ Require linear history (optional)

### `develop` Branch
- ✅ Require pull request reviews (minimum 1 approver)
- ✅ Require status checks to pass before merging
  - Build successful
  - Tests passing
  - Linting passing
- ✅ Require conversation resolution before merging
- ✅ Do not allow force pushes
- ✅ Do not allow deletions

### Feature/Bugfix/Hotfix Branches
- ⚠️ No protection (developers have full control)
- ✅ Must pass CI checks before PR can be created
- ⚠️ Force push allowed (for rebasing/squashing)

---

## Staging Environment

### Staging Deployment Flow

1. **Initial Staging**: Code in `develop` branch is deployed to staging environment for early testing
2. **Release Staging**: When `release/*` branch is created, it becomes the new staging candidate
3. **QA/UAT**: All QA and UAT testing happens on the `release/*` branch deployed to staging
4. **Production**: Only tested and approved release branches move to production

### Environment → Branch Mapping

| Environment | Branch | Purpose |
|-------------|--------|---------|
| **Development** | `develop` | Early feature integration testing |
| **Staging** | `release/*` | QA/UAT testing before production |
| **Production** | `main` (tags) | Live user-facing environment |

---

## Version Numbering & Tagging

We follow **Semantic Versioning (SemVer)**:

### Format: `MAJOR.MINOR.PATCH`

- **MAJOR** (1.0.0 → 2.0.0): Breaking changes, incompatible API changes
- **MINOR** (1.0.0 → 1.1.0): New features, backwards-compatible
- **PATCH** (1.0.0 → 1.0.1): Bug fixes, backwards-compatible

### Version Bumping

Run `npm version` in the `release/*` branch:

```bash
# Patch release (bug fixes only)
npm version patch  # 1.2.5 → 1.2.6

# Minor release (new features, backwards-compatible)
npm version minor  # 1.2.6 → 1.3.0

# Major release (breaking changes)
npm version major  # 1.3.0 → 2.0.0

# Specific version
npm version 1.4.0  # Set specific version
```

### Version Compatibility Rules

**IMPORTANT**: Frontend and backend versions must be compatible:

| Backend Version | Compatible Frontend | Status |
|----------------|---------------------|--------|
| `v1.1.x` | `v1.1.y` | ✅ Compatible |
| `v1.2.x` | `v1.2.y` | ✅ Compatible |
| `v1.1.x` | `v1.2.y` | ❌ NOT Compatible |
| `v2.0.x` | `v1.x.y` | ❌ NOT Compatible |

**Rule**: Different major/minor versions are NOT compatible.

**Best Practice**: Use API versioning (`/api/v1/`, `/api/v2/`) to ensure rollbacks don't break clients.

---

## Pull Request Guidelines

### PR Title Format
Use conventional commit format:
```
feat(auth): implement JWT authentication
fix(ui): resolve button alignment issue
```

### PR Description Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Feature
- [ ] Bug Fix
- [ ] Hotfix
- [ ] Documentation
- [ ] Refactoring

## Related Tickets
- Closes #123
- Related to JIRA-456

## Testing Done
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] Browser compatibility checked

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

### Review Process
1. **Self-Review**: Author reviews their own code first
2. **Peer Review**: At least 1 reviewers (depending on branch)
3. **CI Checks**: All automated checks must pass
4. **Approval**: Required approvals obtained
5. **Merge**: merge commit (per branch policy)

---

## Best Practices

### Do's ✅
- **Commit Often**: Small, focused commits with clear messages
- **Pull Regularly**: Keep your branch updated with base branch
- **Test Locally**: Run tests and linting before pushing
- **Write Meaningful Commits**: Clear, descriptive commit messages
- **Keep Branches Short-Lived**: Merge features within 2-3 days
- **Delete Merged Branches**: Clean up after merging
- **Tag Releases**: Always tag production releases
- **Review Thoroughly**: Provide constructive feedback in reviews

### Don'ts ❌
- **Don't Commit Secrets**: Never commit API keys, passwords, tokens
- **Don't Force Push to Protected Branches**: Maintain branch integrity
- **Don't Merge Without Review**: Always get peer review
- **Don't Mix Concerns**: One feature/fix per branch
- **Don't Leave Branches Stale**: Keep branches updated or merge quickly
- **Don't Skip CI Checks**: Fix failing tests before merging
- **Don't Work Directly on Main/Develop**: Always use feature branches

---

## Rollback Strategy

### Tag-Based Rollback (Recommended)

**Production deployments are ALWAYS done from tags.** To rollback:

```bash
# 1. List recent production tags
git tag -l "v*" --sort=-version:refname
# Output:
# v1.3.0  (current, broken)
# v1.2.5  (last stable)
# v1.2.4

# 2. Identify last stable release tag
# Example: v1.2.5

# 3. Re-deploy that tag to production
# (Deployment process should support deploying from any tag)
# No code changes or rebuilds needed - just redeploy the tagged version

# 4. If urgent fix is needed instead of rollback:
#    Create hotfix/* branch → merge to main → tag → deploy
```

### Rollback Decision Flow

```
Production Issue Detected
         ↓
Is fix quick (< 15 min)?
         ↓
    YES ↙   ↘ NO
         ↓       ↓
  Create hotfix  Rollback to last stable tag
         ↓       ↓
  Merge → Tag    Re-deploy previous tag
         ↓       ↓
  Deploy fix     Create hotfix later (if needed)
```

### Emergency Rollback Commands

```bash
# Quick rollback: Just redeploy the previous stable tag
# Example: v1.2.5

# If you need to create hotfix after rollback:
git checkout main
git checkout -b hotfix/emergency-fix
# Make fixes
git add .
git commit -m "fix: emergency production fix"
# Create PR to main, merge, tag, deploy
```

See `CICD_ROLLBACK_STRATEGY.md` for detailed CI/CD rollback procedures and deployment automation.

---

## Quick Reference Commands

```bash
# Clone repository
git clone <repository-url>

# Create feature branch from develop
git checkout develop
git pull origin develop
git checkout -b feature/my-feature

# Update branch and rebase before PR
git fetch origin
git pull --rebase origin develop

# Create release branch from develop
git checkout develop
git pull origin develop
git checkout -b release/1.3.0
npm version 1.3.0  # Bump version
git push origin release/1.3.0

# Create issue branch from release
git checkout release/1.3.0
git pull origin release/1.3.0
git checkout -b issue/fix-bug

# Create hotfix branch from main
git checkout main
git pull origin main
git checkout -b hotfix/urgent-fix

# View branch structure
git log --graph --oneline --all

# Delete local branch
git branch -d feature/my-feature

# Delete remote branch
git push origin --delete feature/my-feature

# Tag release on main
git checkout main
git pull origin main
git tag -a v1.3.0 -m "Release 1.3.0"
git push origin v1.3.0

# List all frontend tags
git tag -l "v*" --sort=-version:refname

# Stash changes
git stash
git stash pop
```

---

## Action Items for All Developers

### ✅ DO

1. **Never commit directly to `main`**
   - Always use pull requests
   - Required reviews must be obtained

2. **Always branch from `develop` for features**
   - `feature/*` branches start from `develop`
   - Pull and rebase before creating PR

3. **Always create a `release/*` branch before production**
   - Never deploy to production without a release branch
   - QA/UAT must be completed on release branch

4. **Always tag releases**
   - Use format: `v1.3.0`
   - Tag on `main` branch after merge
   - Deploy production from tags ONLY

5. **Respect code freeze**
   - No PRs merged into `develop` during active release
   - Wait until release is merged back to develop

6. **Document compatibility in release notes**
   - Note compatible backend/frontend versions
   - Document breaking changes clearly

### ❌ DON'T

1. **Don't merge PRs into `develop` during code freeze**
   - Wait for release to complete
   - Coordinate with release manager

2. **Don't create `issue/*` branches from `develop`**
   - Issue branches are for release QA bugs only
   - They branch from and merge to `release/*`

3. **Don't merge hotfixes into `release/*`**
   - Hotfixes go to `main` then `develop`
   - Next develop→release merge will include hotfixes

4. **Don't deploy without tags**
   - Production deploys MUST be from tagged commits
   - This enables easy rollback

---

## Troubleshooting

### Merge Conflicts
```bash
# Update your branch
git fetch origin
git merge origin/develop

# Resolve conflicts in files
# Edit conflicted files, then:
git add .
git commit -m "chore: resolve merge conflicts"
```


### Need to Update Commit Message
```bash
# Last commit only
git commit --amend -m "New message"

```

---

## Workflow Summary

### Complete Development Lifecycle

```
1. Developers create feature/* branches → merge into develop
                                          ↓
2. develop deployed to staging for early testing
                                          ↓
3. When preparing release → create release/* from develop
                                          ↓
                           ⚠️ CODE FREEZE STARTS ⚠️
                                          ↓
4. QA tests release/* branch on staging
                                          ↓
5. Bugs found? → Create issue/* branches → merge to release/*
                                          ↓
6. QA approved → Create PR: release/* → main
                                          ↓
7. Merge to main → Tag release (v1.3.0)
                                          ↓
8. Deploy production from tag ONLY
                                          ↓
9. Merge release/* back to develop
                                          ↓
                           ✅ CODE FREEZE ENDS ✅
                                          ↓
10. Delete release/* branch
                                          ↓
                    Continue feature development
```

### Branch Flow Diagram

```
main     ──●────────────────●─────────────●──────────►  (production)
            ↑                ↑             ↑
            │(hotfix)    (release)    (release)
            │                │             │
develop  ──●──●──●──●───────●─────●───────●──●──●───►  (staging)
            ↓  ↓  ↓          ↑     ↑
         (features)    (issue fixes)
```

### Key Points

✅ **Stable `main`**: Only release and hotfix merges  
✅ **Clear staging → production flow**: Always through release branch  
✅ **Clean history**: Organized branches and meaningful commits  
✅ **Clear compatibility rules**: Version matching between frontend/backend  
✅ **Safe rollbacks**: Deploy from tags, easy to redeploy previous versions

---

## 📝 Important Notes

**These guidelines provide structure and consistency for the team.**

⚠️ **Flexibility**: These rules are not mandatory in every situation. Depending on:
- Urgency of the issue
- Scope of the change  
- Project context
- Team agreement

...the team may **adapt or simplify** the process as needed.

**Core Principle**: Maintain production stability and team collaboration above all else.

When in doubt, discuss with the team and make pragmatic decisions.

---

## Resources

- [Git Flow Workflow](https://www.youtube.com/results?search_query=gitflow+workflow) (YouTube)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [Git Documentation](https://git-scm.com/doc)

---

## Team Contact

For questions or clarifications about the branching strategy:
- Create an issue in the repository
- Contact the development team lead
- Discuss in team meetings
- Refer to team documentation

---

**Document Version**: 2.0.0  
**Last Updated**: October 10, 2025  
**Maintained By**: Development Team  
**Based On**: Lightweight Git Flow Strategy

