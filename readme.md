this project demonstrate how to use git and github.


You are a Software Engineer at a startup called TaskFlow.

Your team has been assigned to build a Task Management CLI Application (Python, Java, C++, or JavaScript—your choice).

Your goal is not to build a complex application. The goal is to demonstrate a professional Git & GitHub workflow exactly as it happens in real companies.

Follow the instructions below. Do not skip any Git operation.

Phase 1 — Repository Setup
Create a new project
taskflow-cli

Initialize Git.

Create

README.md
.gitignore
LICENSE

Make your first commit.

Rename the default branch to

main

Create a GitHub repository.

Connect local repository with GitHub.

Push your project.

Phase 2 — Project Structure

Create folders

src/
docs/
tests/
assets/

Inside src create

main.py

(or index.js, main.cpp, etc.)

Commit.

Push.

Phase 3 — Feature Branch Workflow

Create

feature/add-task

Implement

Add Task

Commit multiple times instead of one large commit.

Example

Create Task class

Implement add task

Improve validation

Fix formatting

Merge into

main

Delete local branch.

Delete remote branch.

Phase 4 — More Features

Create

feature/delete-task

Implement Delete Task.

Commit multiple times.

Push.

Create Pull Request on GitHub.

Merge using Pull Request.

Delete branch.

Repeat for

feature/update-task

feature/search-task

feature/save-json

feature/load-json
Phase 5 — Bug Fix Workflow

Create

bugfix/input-validation

Fix invalid input handling.

Commit

Fix validation bug

Merge.

Delete branch.

Phase 6 — Hotfix

Imagine production has crashed.

Create

hotfix/app-crash

Fix the issue.

Merge immediately.

Tag

v1.0.1

Push tags.

Phase 7 — Documentation

Create

docs/setup.md

docs/features.md

docs/changelog.md

Commit documentation separately.

Phase 8 — Git Ignore

Ignore

venv/

node_modules/

__pycache__/

.env

*.log

dist/

build/

Verify ignored files are not tracked.

Phase 9 — Working Directory Practice

Create files.

Modify files.

Delete files.

Rename files.

Move files.

Use

git status

git diff

git restore

git restore --staged

git add

git rm

git mv
Phase 10 — Commit History

Make at least

25 commits

Use meaningful commit messages.

Examples

Initialize repository

Create task model

Implement delete feature

Fix input validation

Update README

Improve search

Refactor save module
Phase 11 — Merge Conflict

Create two branches.

Modify the same line.

Merge first branch.

Merge second branch.

Resolve conflict manually.

Commit resolution.

Push.

Phase 12 — Stashing

Create unfinished work.

Use

git stash

Switch branch.

Complete another task.

Return.

Apply stash.

Commit.

Phase 13 — Reset

Create dummy commits.

Practice

git reset --soft

git reset --mixed

git reset --hard

Understand differences.

Recover using reflog.

Phase 14 — Revert

Create a bad commit.

Undo it using

git revert

Push changes.

Phase 15 — Log Exploration

Practice

git log

git log --oneline

git log --graph

git log --decorate

git show
Phase 16 — Branch Management

Create

experiment/ui

experiment/storage

experiment/performance

List branches.

Rename branch.

Delete merged branches.

Delete unmerged branches.

Phase 17 — Remote Operations

Practice

git remote -v

git remote add

git remote remove

git fetch

git pull

git push

git push --set-upstream
Phase 18 — Tags

Create

v1.0

v1.1

v2.0

Annotated tags.

Push tags.

Delete local tag.

Delete remote tag.

Phase 19 — Releases

Create GitHub Releases for

v1.0

v1.1

v2.0

Add release notes.

Phase 20 — Collaboration Simulation

Create another GitHub account.

Clone repository.

Create feature.

Push.

Open Pull Request.

Review.

Approve.

Merge.

Sync repositories.

Phase 21 — Fork Workflow

Fork repository.

Clone fork.

Add upstream remote.

Fetch upstream.

Sync fork.

Push to fork.

Create Pull Request.

Phase 22 — GitHub Issues

Create

10 Issues

Assign labels.

Assign milestones.

Close issues through commits.

Example

Fixes #3

Closes #7
Phase 23 — GitHub Projects

Create Kanban board.

Columns

Todo

In Progress

Done

Move issues through workflow.

Phase 24 — GitHub Actions

Create

.github/workflows/ci.yml

Run

Build

Tests

Lint

Verify workflow succeeds.

Phase 25 — Semantic Versioning

Create releases

v1.0.0

v1.1.0

v1.2.0

v2.0.0

Understand

Major

Minor

Patch
Phase 26 — Markdown

Improve README using

Badges
Table of Contents
Installation
Features
Usage
Screenshots
License
Contributing
Phase 27 — Cherry Pick

Create commit on another branch.

Cherry-pick into main.

Resolve conflicts if necessary.

Phase 28 — Rebase

Create feature branch.

Commit several times.

Rebase onto main.

Resolve conflicts.

Force push safely.

Phase 29 — Squash

Squash multiple commits into one.

Compare history before and after.You are a Software Engineer at a startup called TaskFlow.

Your team has been assigned to build a Task Management CLI Application (Python, Java, C++, or JavaScript—your choice).

Your goal is not to build a complex application. The goal is to demonstrate a professional Git & GitHub workflow exactly as it happens in real companies.

Follow the instructions below. Do not skip any Git operation.

Phase 1 — Repository Setup
Create a new project
taskflow-cli

Initialize Git.

Create

README.md
.gitignore
LICENSE

Make your first commit.

Rename the default branch to

main

Create a GitHub repository.

Connect local repository with GitHub.

Push your project.

Phase 2 — Project Structure

Create folders

src/
docs/
tests/
assets/

Inside src create

main.py

(or index.js, main.cpp, etc.)

Commit.

Push.

Phase 3 — Feature Branch Workflow

Create

feature/add-task

Implement

Add Task

Commit multiple times instead of one large commit.

Example

Create Task class

Implement add task

Improve validation

Fix formatting

Merge into

main

Delete local branch.

Delete remote branch.

Phase 4 — More Features

Create

feature/delete-task

Implement Delete Task.

Commit multiple times.

Push.

Create Pull Request on GitHub.

Merge using Pull Request.

Delete branch.

Repeat for

feature/update-task

feature/search-task

feature/save-json

feature/load-json
Phase 5 — Bug Fix Workflow

Create

bugfix/input-validation

Fix invalid input handling.

Commit

Fix validation bug

Merge.

Delete branch.

Phase 6 — Hotfix

Imagine production has crashed.

Create

hotfix/app-crash

Fix the issue.

Merge immediately.

Tag

v1.0.1

Push tags.

Phase 7 — Documentation

Create

docs/setup.md

docs/features.md

docs/changelog.md

Commit documentation separately.

Phase 8 — Git Ignore

Ignore

venv/

node_modules/

__pycache__/

.env

*.log

dist/

build/

Verify ignored files are not tracked.

Phase 9 — Working Directory Practice

Create files.

Modify files.

Delete files.

Rename files.

Move files.

Use

git status

git diff

git restore

git restore --staged

git add

git rm

git mv
Phase 10 — Commit History

Make at least

25 commits

Use meaningful commit messages.

Examples

Initialize repository

Create task model

Implement delete feature

Fix input validation

Update README

Improve search

Refactor save module
Phase 11 — Merge Conflict

Create two branches.

Modify the same line.

Merge first branch.

Merge second branch.

Resolve conflict manually.

Commit resolution.

Push.

Phase 12 — Stashing

Create unfinished work.

Use

git stash

Switch branch.

Complete another task.

Return.

Apply stash.

Commit.

Phase 13 — Reset

Create dummy commits.

Practice

git reset --soft

git reset --mixed

git reset --hard

Understand differences.

Recover using reflog.

Phase 14 — Revert

Create a bad commit.

Undo it using

git revert

Push changes.

Phase 15 — Log Exploration

Practice

git log

git log --oneline

git log --graph

git log --decorate

git show
Phase 16 — Branch Management

Create

experiment/ui

experiment/storage

experiment/performance

List branches.

Rename branch.

Delete merged branches.

Delete unmerged branches.

Phase 17 — Remote Operations

Practice

git remote -v

git remote add

git remote remove

git fetch

git pull

git push

git push --set-upstream
Phase 18 — Tags

Create

v1.0

v1.1

v2.0

Annotated tags.

Push tags.

Delete local tag.

Delete remote tag.

Phase 19 — Releases

Create GitHub Releases for

v1.0

v1.1

v2.0

Add release notes.

Phase 20 — Collaboration Simulation

Create another GitHub account.

Clone repository.

Create feature.

Push.

Open Pull Request.

Review.

Approve.

Merge.

Sync repositories.

Phase 21 — Fork Workflow

Fork repository.

Clone fork.

Add upstream remote.

Fetch upstream.

Sync fork.

Push to fork.

Create Pull Request.

Phase 22 — GitHub Issues

Create

10 Issues

Assign labels.

Assign milestones.

Close issues through commits.

Example

Fixes #3

Closes #7
Phase 23 — GitHub Projects

Create Kanban board.

Columns

Todo

In Progress

Done

Move issues through workflow.

Phase 24 — GitHub Actions

Create

.github/workflows/ci.yml

Run

Build

Tests

Lint

Verify workflow succeeds.

Phase 25 — Semantic Versioning

Create releases

v1.0.0

v1.1.0

v1.2.0

v2.0.0

Understand

Major

Minor

Patch
Phase 26 — Markdown

Improve README using

Badges
Table of Contents
Installation
Features
Usage
Screenshots
License
Contributing
Phase 27 — Cherry Pick

Create commit on another branch.

Cherry-pick into main.

Resolve conflicts if necessary.

Phase 28 — Rebase

Create feature branch.

Commit several times.

Rebase onto main.

Resolve conflicts.

Force push safely.

Phase 29 — Squash

Squash multiple commits into one.

Compare history before and after.