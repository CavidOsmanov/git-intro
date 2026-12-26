# Practical Git Guide

Git records changes to files so you can review work, create separate lines of development, and share changes with others. Commands below assume a terminal opened in your project folder. Text in angle brackets, such as `<your-name>`, is a placeholder; replace it with your own value.

## 0. Initial Setup

Install Git using the installer for your operating system:

- **Windows:** Download Git from [git-scm.com/downloads](https://git-scm.com/downloads) and run the installer. Git Bash is included.
- **macOS:** Install Xcode Command Line Tools with `xcode-select --install`, or install Git from [git-scm.com/downloads](https://git-scm.com/downloads).
- **Linux:** Use your distribution's package manager, for example `sudo apt install git` on Ubuntu/Debian or `sudo dnf install git` on Fedora.

Check that it is installed:

```console
$ git --version
git version 2.x.x
```

Set the name and email Git should record on your commits:

```console
$ git config --global user.name "Your Name"
$ git config --global user.email "you@example.com"
$ git config --global --list
user.name=Your Name
user.email=you@example.com
```

`--global` applies these settings to your account on this computer. To use a different identity in just the current repository, run the same commands there without `--global`.

💡 **Tip:** If you want GitHub to associate commits with your account, use an email address verified by your GitHub account (or the GitHub-provided noreply address).

⚠️ **If you skip this:** Git may let you work until your first commit, then report `Author identity unknown` and ask you to set `user.name` and `user.email`. Configure them as above, then retry the commit. If a commit was already made with the wrong identity, changing the config only affects future commits.

## 1. First Commits

Move into your project folder, then initialize Git if the folder is not already a repository:

```console
$ cd my-project
$ git init
Initialized empty Git repository in .../my-project/.git/
```

`git init` creates the hidden `.git` folder where this repository's history and settings are stored. It does not automatically add or commit your files.

Use a `.gitignore` file to tell Git which untracked files to leave alone. This is useful for sensitive or generated files such as `.env`, `node_modules/`, `__pycache__/`, and `.DS_Store`:

```console
$ cat > .gitignore <<'EOF'
.env
node_modules/
__pycache__/
.DS_Store
EOF
$ git status
```

⚠️ **If the file was already tracked:** Adding it to `.gitignore` does not stop Git tracking it. Remove it from the repository index while keeping your local copy, then commit that change:

```console
$ git rm --cached <file>
$ git add .gitignore
$ git commit -m "Stop tracking ignored file"
```

Check what Git sees:

```console
$ git status
On branch main
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```

Git changes move through three places:

1. **Working Directory:** your current files, including edits you have not selected for a commit.
2. **Staging Area:** the changes you have selected with `git add`.
3. **Repository:** committed snapshots recorded in history.

Select a file (or use `git add .` to stage all changes under the current folder), check the staged changes, and commit:

```console
$ git add README.md
$ git status
Changes to be committed:
        new file:   README.md
$ git commit -m "Add project readme"
[main (root-commit) a1b2c3d] Add project readme
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

`git add` stages the file's contents as they are at that moment. If you edit it again after adding it, stage it again to include the newer edits. `git commit` records the staged snapshot; the message should briefly describe the change.

⚠️ **If you try to commit without `git add`:** Git will not include untracked or unstaged changes. If there is nothing staged, it reports `nothing to commit` (or `no changes added to commit`). Run `git add <file>` and retry. A commit can succeed while leaving other unstaged edits in your working directory.

## 2. Push and Pull with Remote Repository

A **remote** is another copy of the repository, usually hosted on GitHub. Create an empty GitHub repository, copy its URL, and connect it to your local repository:

```console
$ git remote add origin https://github.com/your-name/my-project.git
$ git remote -v
origin  https://github.com/your-name/my-project.git (fetch)
origin  https://github.com/your-name/my-project.git (push)
```

Push the local `main` branch and remember the upstream relationship:

```console
$ git push -u origin main
```

The `-u` option links local `main` to `origin/main`. After that, `git push` and `git pull` can usually infer the remote and branch. If your branch is named `master` or something else, use that name instead of `main`.

- `git fetch` downloads remote commits and branch information, but does **not** change your current branch or files. Use `git log --oneline HEAD..origin/main` to inspect commits fetched from `main` but not in your current history.
- `git pull` fetches and then integrates the remote branch into your current branch (by merge by default, or by rebase if configured). Your current files and history may change as a result.

⚠️ **If push is rejected because the remote has newer commits:** You may see `! [rejected] main -> main (fetch first)` or `non-fast-forward`. Someone else pushed commits that your local branch does not have. First integrate those commits, resolve any conflicts, then push:

```console
$ git pull --rebase origin main
# If conflicts occur, fix the files, then:
$ git add <resolved-file>
$ git rebase --continue
$ git push origin main
```

If you prefer a merge commit instead of rebasing, use `git pull --no-rebase origin main`, resolve conflicts, then complete the merge as described in section 4 and push. Avoid `git push --force` as a routine fix: it can overwrite commits on the shared remote.

## 3. Branch Creation

A branch is a movable name for a line of commits. Create a separate branch for a task rather than making feature changes directly on `main`:

```console
$ git branch
* main
$ git checkout -b add-search
Switched to a new branch 'add-search'
```

`git checkout -b <name>` creates the branch and switches to it. The newer equivalent is:

```console
$ git switch -c add-search
Switched to a new branch 'add-search'
```

To list branches, use `git branch`; the `*` marks the current one. To switch to an existing branch, use `git switch main` (or the older `git checkout main`).

Working on a feature branch keeps unfinished changes and commits separate from `main`, making it easier to review or discard the feature without disturbing the stable line of work.

When you switch branches, Git updates tracked files to match the target branch. Uncommitted edits usually come along if they do not conflict with the target branch. If switching would overwrite your edits, Git refuses and tells you to commit, stage, or otherwise preserve them first. Commit your work or use `git stash` to set it aside before switching.

For example, stash your uncommitted work before switching branches, then bring it back later:

```console
$ git stash
Saved working directory and index state WIP on add-search: a1b2c3d ...
$ git switch main
$ git switch add-search
$ git stash pop
```

`git stash pop` reapplies the most recent stash and removes it from the stash list. If the changes conflict with the current branch, resolve the conflicts as in section 4.

## 4. Merge and Conflict Resolution

To bring a completed branch into `main`, switch to `main` and merge the feature branch:

```console
$ git switch main
$ git merge add-search
Updating a1b2c3d..d4e5f6a
Fast-forward
 search.txt | 2 ++
```

Git can merge automatically when it can combine changes without ambiguity. A **merge conflict** occurs when Git cannot decide how to combine overlapping changes—for example, two branches edit the same lines differently. Git pauses the merge and marks the affected files as conflicted.

1. Check which files need attention:

   ```console
   $ git status
   You have unmerged paths.
   ```

2. Open each conflicted file. The markers show the competing versions:

   ```text
   <<<<<<< HEAD
   Current branch (main) version
   =======
   Incoming branch (add-search) version
   >>>>>>> add-search
   ```

   `<<<<<<<` starts the current branch's text, `=======` separates the versions, and `>>>>>>>` ends the incoming branch's text. The label after `>>>>>>>` is usually the other branch name.

3. Edit the file to keep the desired text or combine both versions. Remove all conflict-marker lines, then save the file.
4. Stage the resolved file and complete the merge:

   ```console
   $ git add search.txt
   $ git status
   All conflicts fixed but you are still merging.
   $ git commit
   ```

   Git may open an editor with a default merge message. Save and close it to create the merge commit. If Git completed a fast-forward merge, there is no merge commit to create.

💡 **Tip:** Run `git diff` before staging to review your resolution. If you want to abandon an in-progress merge before completing it, run `git merge --abort`; this returns to the pre-merge state when possible.

## 5. Rollback to a Previous Version

Inspect recent commits and copy the short ID of the version you need:

```console
$ git log --oneline
d4e5f6a Add search
a1b2c3d Add project readme
```

These commands have different effects. Choose based on whether you want to discard a file edit, undo a local commit, or safely undo a commit that may already be shared.

| Command | What changes | What happens to history |
| --- | --- | --- |
| `git restore <file>` | Replaces unstaged edits in that file with the staged version (or last commit if it is not staged). The discarded edits are lost. | No commits are changed. |
| `git restore --staged <file>` | Removes the file from the Staging Area; keeps its edits in the Working Directory. | No commits are changed. |
| `git reset --soft HEAD~1` | Moves the current branch back one commit; the undone commit's changes remain staged. | Rewrites local history by removing the commit from the branch. |
| `git reset --hard HEAD~1` | Moves the current branch back one commit and resets staged and working files to match it. Uncommitted changes are discarded. | Rewrites local history by removing the commit from the branch. |
| `git revert <commit-id>` | Creates a new commit that applies the inverse of the selected commit. Resolve conflicts if prompted. | Keeps existing history and adds an undo commit. |

⚠️ **Warning:** `git reset --hard` can permanently discard uncommitted work. `git reset` also changes commit history; do not use it to remove commits already shared with others unless the team has coordinated. For a pushed/shared commit, `git revert` is generally the safer choice because it preserves the shared history.

## 6. Complete Workflow

This example starts with a GitHub project and makes a small feature on its own branch.

1. **Get the project.** To work from an existing GitHub repository, clone it. To start a new project locally, initialize it instead:

   ```console
   $ git clone https://github.com/your-name/my-project.git
   $ cd my-project
   ```

   Or, for a new local folder:

   ```console
   $ mkdir my-project
   $ cd my-project
   $ git init
   ```

   For a new local repository, create an empty GitHub repository and connect it with `git remote add origin <repository-url>` as shown in section 2.

2. **Start a feature branch:**

   ```console
   $ git switch -c add-contact-page
   ```

3. **Make and inspect the change.** Edit or create the relevant files, then check what changed:

   ```console
   $ git status
   $ git diff
   ```

4. **Stage and commit the feature:**

   ```console
   $ git add contact.html
   $ git status
   $ git commit -m "Add contact page"
   ```

5. **Publish the branch to GitHub:**

   ```console
   $ git push -u origin add-contact-page
   ```

   Open the repository on GitHub and create a pull request from `add-contact-page` into `main`. Review the changes and merge the pull request on GitHub. This is a common team workflow because it gives others a chance to review before merging.

6. **Update your local `main` after the pull request is merged:**

   ```console
   $ git switch main
   $ git pull origin main
   ```

   Now local `main` contains the merged feature. If you are working alone and do not use pull requests, you can instead merge locally with `git switch main` and `git merge add-contact-page`, then publish `main` with `git push origin main`.

   Once the feature branch has been merged, delete the finished local branch:

   ```console
   $ git branch -d add-contact-page
   Deleted branch add-contact-page (was d4e5f6a).
   ```

💡 **Tip:** Before starting your next feature, run `git switch main` followed by `git pull` so your new branch starts from the latest shared version.

## 7. Common Mistakes & Quick Fixes

**Started coding on `main` by mistake?** If your changes are still uncommitted, create and switch to a new branch; your working changes come with you:

```console
$ git switch -c <new-branch>
Switched to a new branch '<new-branch>'
```

**Typo in the last commit message?** If the commit is only local, replace its message with `git commit --amend`:

```console
$ git commit --amend -m "New message"
[add-search e5f6a7b] New message
```

⚠️ **Warning:** Amending replaces the commit and changes its ID. Do not amend a commit that has already been pushed and shared; coordinate with your team instead.

**GitHub authentication failed during `git push` over HTTPS?** GitHub no longer accepts account passwords for Git operations over HTTPS. Authenticate with a Personal Access Token (PAT) when prompted for a password, or configure an SSH key and use the repository's SSH URL.
