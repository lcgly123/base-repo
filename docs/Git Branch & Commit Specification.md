# Git Branch & Commit Specification

## 1\. Overview

This document defines the **GitFlow and Commit Specification**,

The core design principle: **permanent branches for environment isolation, short\-lived temporary branches for business changes; forbid direct code push to protected branches**\.

## 2\. Branch Classification \& Definition

All branches are divided into **permanent long\-running branches** and **temporary short\-lived branches**\. Temporary branches will be deleted after merge to avoid repository bloat\.

### 2\.1 Permanent Branches \(Always Exist\)

Three core protected branches with strict merge permission control\.

- **main**: Production branch\. Stores officially released stable code\. All codes deployed to production environment must come from this branch\. Direct commit and forced push are strictly prohibited\.

- **dev**: Daily development integration branch\. Aggregates all new features and iterative bug fixes, serving as the baseline for daily development and next\-version iteration\.

- **release**: Pre\-release \& test  branch\. Used for version freeze, QA regression and pre\-production verification\. No new features are allowed after version freeze, only bug fixes\.

### 2\.2 Temporary Branches \(Short\-lived, Delete After Merge\)

- **feature/\***: New feature development branch\. Used for independent business requirement development\.

- **bugfix/\***: Iteration bug fix branch\. Fixes non\-production bugs found during development and testing iteration\.

- **hotfix/\***: Production emergency fix branch\. Solves critical bugs and failures in online production environment\.

## 3\. Standard Code Flow Rules

All branch code flows follow unified standards to ensure consistent iteration and traceability\.

### 3\.1 New Feature Development

`dev → feature/* → dev`

1. Check out feature branch from the latest `dev` branch

2. Complete feature development, self\-test and unit test

3. Submit MR/PR, complete code review

4. Merge back to `dev` branch

5. Delete the feature branch after successful merge

### 3\.2 Iteration Bug Fix \(Non\-production\)

`dev → bugfix/* → dev`

1. Check out bugfix branch from `dev`

2. Fix iterative test bugs

3. Merge back to `dev` after verification

4. Delete the bugfix branch

### 3\.3 Version Freeze \& QA Test

`dev → release`

1. When iteration requirements are completed, merge latest `dev` code into `release` branch to freeze version

2. `release` branch only accepts bug fixes, no new feature access

3. All test regression verification is completed on the release branch

### 3\.4 Official Production Release

`release → main`

1. After QA full regression passes, merge `release` to `main`

2. Create version tag \(e\.g\. v1\.2\.0\) on `main` for version tracing

3. Deploy `main` branch code to production environment

4. Synchronize stable production code from `main` back to `dev` and `release` to keep branch consistency

### 3\.5 Production Emergency Hotfix

`main → hotfix/* → main & release & dev`

1. Check out hotfix branch from the stable `main` branch \(only hotfix branches are derived from main\)

2. Fix online critical failures and complete emergency verification

3. Merge to `main` first for emergency online release

4. Sequentially synchronize fixes to `release` and `dev` branches

5. Delete the hotfix branch after all merges are completed

## 4\. Branch Naming Convention

All temporary branches follow kebab\-case naming rules, concise and semantic:

- Feature: `feature/module-function` \(e\.g\. feature/user\-login\)

- Bugfix: `bugfix/issue-id-(desc)` \(e\.g\. bugfix/21-order\-timeout\-error\)

- Hotfix: `hotfix/production-issue-id-(desc)` \(e\.g\. hotfix/33-payment\-fail\)

## 5\. Git Commit Specification

Adopt standard **Conventional Commits** specification, support CHANGELOG generation, version automation and multi\-person collaboration tracing, compatible with Co\-authored\-by signature\.

### 5\.1 Commit Format

```Plain Text
<type>(<scope>): <short summary>

<detailed body description>

<footer>
```

### 5\.2 Allowed Type List

- **feat**: New business feature

- **fix**: Bug repair

- **docs**: Documentation modification only

- **style**: Code format adjustment, no logic change

- **refactor**: Code refactoring \(no feature, no bug fix\)

- **perf**: Performance optimization

- **test**: Test case addition and modification

- **chore**: Build tool, dependency and configuration update

- **ci**: CI/CD workflow configuration change

- **revert**: Revert historical commit

### 5\.3 Co\-author Collaboration Specification

For pair programming and multi\-person collaborative development, add co\-author information in the footer to record all contributors, which is officially recognized by GitHub/GitLab:

```Plain Text
Co-authored-by: Full Name <email@company.com>
```

Supports multiple co\-authors \(write line by line\)\.

## 6\. Merge \& Protection Rules

- Protected branches \(`main`, `dev`, `release`\) **forbid direct push**, only allow MR/PR merge

- All merges require code review and pass CI check

- Squash commit is recommended for temporary branch merging to keep clean commit history

- Prohibit long\-term retention of feature/bugfix branches to avoid massive code conflicts
