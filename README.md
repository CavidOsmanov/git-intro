# Practical Git Guide

Learn the essential Git commands through practical examples, cause-and-effect explanations, and quick fixes for common mistakes.

## Table of Contents

| Section | Topic |
| --- | --- |
| [0. Initial Setup](#0-initial-setup) | Installation and author identity |
| [1. First Commits](#1-first-commits) | Repositories, staging, commits, and ignored files |
| [2. Push and Pull with Remote Repository](#2-push-and-pull-with-remote-repository) | GitHub remotes and synchronization |
| [3. Branch Creation](#3-branch-creation) | Feature branches and stashing work |
| [4. Merge and Conflict Resolution](#4-merge-and-conflict-resolution) | Merging and resolving conflicts |
| [5. Rollback to a Previous Version](#5-rollback-to-a-previous-version) | Restore, reset, and revert |
| [6. Complete Workflow](#6-complete-workflow) | End-to-end feature delivery |
| [7. Common Mistakes & Quick Fixes](#7-common-mistakes--quick-fixes) | Fast solutions to frequent problems |

---

## 0. Initial Setup

### Install Git

- **Windows:** Download Git from [git-scm.com/downloads](https://git-scm.com/downloads), run the installer, and use Git Bash.
- **macOS:** Run `xcode-select --install`, or install Git from [git-scm.com/downloads](https://git-scm.com/downloads).
- **Linux:** Run `sudo apt install git` on Ubuntu/Debian or `sudo dnf install git` on Fedora.

```console
$ git --version
git version 2.x.x
```

### Configure Your Identity

Set the name and email Git should record on your commits:

```console
$ git config --global user.name "Your Name"
$ git config --global user.email "you@example.com"

$ git config --global --list
user.name=Your Name
user.email=you@example.com
```

`--global` applies these settings to every repository under this account.

To use a different identity in only the current repository, run the same commands without `--global`.

> [!TIP]
> Use an email address verified by GitHub or GitHub's noreply address to associate commits with your account.

> [!WARNING]
> Without an identity, Git may report `Author identity unknown` on the first commit. Configure `user.name` and `user.email`, then retry the commit.

Changing the config does not change the identity recorded on commits that already exist.

---

## 1. First Commits

### Create a Repository

Move into a project folder, then initialize Git:

```console
$ cd my-project
$ git init
Initialized empty Git repository in .../my-project/.git/
```

Running `git init` creates the hidden `.git` directory that stores repository history and settings.

It does **not** automatically add or commit files.

### Check Git's View

```console
$ git status
On branch main
No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```

### Understand the Three Areas

1. **Working Directory:** Your current files and unsaved or unstaged edits.
2. **Staging Area:** Changes selected for the next commit by `git add`.
3. **Repository:** Commit snapshots permanently recorded in history.

### Create Your First Commit

```console
$ git add README.md       # Select one file
$ git status              # Review the staged change
Changes to be committed:
        new file:   README.md

$ git commit -m "Add project readme"
[main (root-commit) a1b2c3d] Add project readme
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

Use `git add .` to stage all changes under the current folder.

> [!NOTE]
> `git add` stages the file exactly as it exists at that moment. Edit a staged file again, then run `git add <file>` again to include the newer edits.

> [!WARNING]
> Without `git add`, Git cannot include untracked or unstaged changes. A commit reports `nothing to commit` if no changes are staged.

### Ignore Sensitive or Generated Files

Use `.gitignore` to prevent sensitive or generated files from appearing as untracked:

- `.env`
- `node_modules/`
- `__pycache__/`
- `.DS_Store`

```console
$ cat > .gitignore <<'EOF'
.env
node_modules/
__pycache__/
.DS_Store
EOF

$ git status
```

> [!WARNING]
> `.gitignore` does not stop Git from tracking a file that was already tracked.

Remove that file from the repository index but keep the local copy:

```console
$ git rm --cached <file>
$ git add .gitignore
$ git commit -m "Stop tracking ignored file"
```

---

## 2. Push and Pull with Remote Repository

### Connect to GitHub

A **remote** is another copy of the repository, usually hosted on GitHub.

Create an empty GitHub repository, copy its URL, and connect it:

```console
$ git remote add origin https://github.com/your-name/my-project.git

$ git remote -v
origin  https://github.com/your-name/my-project.git (fetch)
origin  https://github.com/your-name/my-project.git (push)
```

Push the local `main` branch and record the upstream relationship:

```console
$ git push -u origin main
```

After `-u`, future `git push` and `git pull` commands can usually infer the remote and branch.

### Fetch vs. Pull

| Command | Effect |
| --- | --- |
| `git fetch` | Downloads remote commits and branch information without changing your current files or branch. |
| `git pull` | Fetches remote commits and then integrates them into the current branch. |

Inspect commits downloaded by fetch:

```console
$ git log --oneline HEAD..origin/main
```

> [!NOTE]
> `git pull` may merge or rebase, depending on your Git configuration.

### Fix a Rejected Push

If the remote contains commits you do not have, push returns a `fetch first` or `non-fast-forward` error.

Integrate the remote branch before pushing again:

```console
$ git pull --rebase origin main  # Replay local commits over remote commits

# If conflicts occur:
$ git add <resolved-file>
$ git rebase --continue

$ git push origin main
```

Prefer `git pull --no-rebase origin main` if you want a merge commit instead.

> [!WARNING]
> Avoid `git push --force` as a routine fix. It can overwrite commits on a shared remote.

---

## 3. Branch Creation

### Create and Switch Branches

A branch is a movable name for a line of commits.

Work on feature branches instead of making feature changes directly on `main`.

```console
$ git branch
* main

$ git checkout -b add-search
Switched to a new branch 'add-search'
```

`git checkout -b <name>` creates a branch and switches to it.

The newer equivalent is:

```console
$ git switch -c add-search
Switched to a new branch 'add-search'
```

Use these commands to move around:

```console
$ git branch             # List branches
$ git switch main        # Switch to an existing branch
$ git checkout main      # Older equivalent
```

### What Happens When You Switch

Git updates tracked files to match the target branch.

Uncommitted edits usually come along if they do not conflict with the target branch.

If switching would overwrite edits, Git refuses and asks you to preserve or remove them first.

### Temporarily Save Work with Stash

```console
$ git stash
Saved working directory and index state WIP on add-search: a1b2c3d ...

$ git switch main        # Switch branches while work is stashed
$ git switch add-search  # Return to the feature branch
$ git stash pop          # Reapply and remove the stash
```

> [!TIP]
> Use `git stash pop` as soon as you return to a branch. If its changes conflict with the current branch, resolve the conflicts as described in Section 4.

---

## 4. Merge and Conflict Resolution

### Merge a Finished Branch

Switch to the branch that should receive the change:

```console
$ git switch main
$ git merge add-search

Updating a1b2c3d..d4e5f6a
Fast-forward
 search.txt | 2 ++
```

A **fast-forward merge** happens when Git can move `main` directly to the feature branch's latest commit.

### Understand Merge Conflicts

A merge conflict occurs when Git cannot safely decide how to combine overlapping changes.

Common example: Both branches edit the same lines differently.

Git pauses the merge and marks affected files as conflicted.

### Resolve a Conflict Step by Step

1. Check affected files:

   ```console
   $ git status
   You have unmerged paths.
   ```

2. Open the conflicted file and find the markers:

   ```text
   <<<<<<< HEAD
   Current branch (main) version
   =======
   Incoming branch (add-search) version
   >>>>>>> add-search
   ```

   **`<<<<<<< HEAD`** starts the current branch's text.

   **`=======`** separates the two versions.

   **`>>>>>>> add-search`** ends the incoming branch's text.

3. Edit the file to keep the desired text or combine both versions.
4. Remove every conflict-marker line.
5. Save the file.

### Finish the Merge

```console
$ git diff                 # Review the resolved text
$ git add search.txt       # Mark the file as resolved
$ git status
All conflicts fixed but you are still merging.

$ git commit               # Create the merge commit
```

Git may open an editor for the merge message.

Save and close it to complete the merge commit.

> [!NOTE]
> Fast-forward merges do not create an additional merge commit.

> [!WARNING]
> To abandon an in-progress merge before resolving it, run `git merge --abort`.

This returns to the pre-merge state when possible.

---

## 5. Rollback to a Previous Version

### Inspect Commit History

Copy the short ID of the commit you need:

```console
$ git log --oneline
d4e5f6a Add search
a1b2c3d Add project readme
```

Each rollback command affects code and history differently.

| Command | Effect on Code | Effect on Commit History |
| --- | --- | --- |
| `git restore <file>` | Restores one unstaged file to the staged version or last commit. Discarded edits are lost. | No commit history changes. |
| `git restore --staged <file>` | Moves the file out of the staging area while keeping working-directory edits. | No commit history changes. |
| `git reset --soft HEAD~1` | Moves back one commit and keeps that commit's changes staged. | Removes the commit from the branch history. |
| `git reset --hard HEAD~1` | Moves back one commit and discards staged and working-directory changes. | Removes the commit from the branch history. |
| `git revert <commit-id>` | Creates a new commit that applies the inverse of the selected commit. | Preserves history and adds an undo commit. |

> [!WARNING]
> `git reset --hard` can permanently discard uncommitted work.

Do not use reset to remove commits that have already been shared unless the team coordinates it.

For a pushed commit, prefer `git revert` because it preserves the shared history.

---

## 6. Complete Workflow

This scenario starts with a GitHub project and delivers a small feature on a separate branch.

### 1. Get or Create the Project

Clone an existing repository:

```console
$ git clone https://github.com/your-name/my-project.git
$ cd my-project
```

Or initialize a new local project:

```console
$ mkdir my-project
$ cd my-project
$ git init
```

For a new local repository, create an empty GitHub repository and connect it:

```console
$ git remote add origin <repository-url>
```

### 2. Create a Feature Branch

```console
$ git switch -c add-contact-page
```

### 3. Inspect the Change

Edit or create the relevant files, then review your work:

```console
$ git status
$ git diff
```

### 4. Stage and Commit

```console
$ git add contact.html
$ git status
$ git commit -m "Add contact page"
```

### 5. Push and Open a Pull Request

```console
$ git push -u origin add-contact-page
```

Open the repository on GitHub.

Create a pull request from `add-contact-page` into `main`.

Review the change, approve it, and merge the pull request on GitHub.

### 6. Update Main and Clean Up

```console
$ git switch main
$ git pull origin main
```

Now local `main` contains the merged feature.

Delete the finished local branch:

```console
$ git branch -d add-contact-page
Deleted branch add-contact-page (was d4e5f6a).
```

If working alone without pull requests, merge locally instead:

```console
$ git switch main
$ git merge add-contact-page
$ git push origin main
```

> [!TIP]
> Before starting the next feature, run `git switch main` and `git pull` so the new branch begins from the latest shared version.

---

## 7. Common Mistakes & Quick Fixes

### Started Coding on `main` by Mistake

**When:** You have uncommitted changes on `main`.

**Fix:** Create and switch to a new branch. The working changes move with you:

```console
$ git switch -c <new-branch>
Switched to a new branch '<new-branch>'
```

Now commit and push the work from the new branch.

### Fixed a Typo in the Last Commit Message

**When:** The commit exists only locally.

**Fix:** Replace it with an amended commit:

```console
$ git commit --amend -m "New message"
[add-search e5f6a7b] New message
```

> [!WARNING]
> Amending replaces the commit and changes its ID. Do not amend a commit that has already been pushed and shared.

### GitHub Authentication Failed on Push

**When:** `git push` fails over HTTPS.

**Cause:** GitHub no longer accepts account passwords for Git operations over HTTPS.

**Fix:** Authenticate with a Personal Access Token (PAT) when prompted for a password.

Alternatively, configure an SSH key and use the SSH repository URL.
