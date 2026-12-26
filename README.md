# Git: Complete Beginner-Friendly Guide

A practical introduction to Git, from the basics to everyday team
workflows.

## 1. What is Git?

**Git** is a free, open-source, distributed version-control system. It
tracks changes in files over time so developers can review earlier
versions, work on separate features, and collaborate safely.

### Why use Git?

-   Track who changed files and when.
-   Restore earlier versions.
-   Work on features without disturbing the main code.
-   Collaborate with other developers.
-   Review and combine changes.

**Git vs. GitHub**

-   **Git** is the version-control tool that runs on your computer.
-   **GitHub** is an online platform for hosting Git repositories and
    collaborating. Git also works with services such as GitLab and
    Bitbucket.

## 2. Important Git terminology

  Term                Meaning
  ------------------- -----------------------------------------------------
  Repository (repo)   A project tracked by Git
  Working directory   Your current project files
  Staging area        The changes selected for the next commit
  Commit              A saved snapshot of staged changes
  Branch              An independent line of development
  Merge               Combines changes from branches
  Rebase              Replays commits on a new base
  Remote              A version of the repository hosted elsewhere
  Clone               Copies a remote repository to your computer
  Fetch               Downloads remote updates without integrating them
  Pull                Fetches and integrates remote updates
  Push                Uploads local commits to a remote
  HEAD                Usually identifies the commit currently checked out
  Conflict            A change Git cannot combine automatically

## 3. Install Git and check it

Install Git from <https://git-scm.com/downloads>.

Check the installed version:

``` bash
git --version
```

## 4. Configure Git

Set the name and email that appear on your commits:

``` bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

View configuration:

``` bash
git config --list
git config user.name
git config user.email
```

Configuration levels:

-   `--system`: applies to all users on the computer.
-   `--global`: applies to your user account across repositories.
-   `--local`: applies only to the current repository (the default when
    inside a repository).

A local setting can override a global setting.

## 5. Create or copy a repository

### Start a new repository

``` bash
mkdir my-project
cd my-project
git init
```

`git init` creates a Git repository in the current folder.

### Clone an existing repository

``` bash
git clone https://github.com/username/repository.git
cd repository
```

Cloning downloads the repository and its history.

## 6. The basic Git workflow

Git commonly uses three local areas:

1.  **Working directory** -- where you edit files.
2.  **Staging area** -- where you select changes for a commit.
3.  **Repository history** -- where commits are stored.

Typical workflow:

``` bash
git status
git add README.md
git add .
git commit -m "Add project documentation"
git push
```

-   `git status`: shows changed, staged, and untracked files.
-   `git add`: stages changes.
-   `git commit`: saves staged changes in local history.
-   `git push`: sends commits to a remote repository.

`git add .` stages changes under the current directory. Review
`git status` before committing.

## 7. Essential everyday commands

### Check status and changes

``` bash
git status
git diff                 # Unstaged changes
git diff --staged        # Staged changes
```

### Stage and commit

``` bash
git add file.txt
git add .
git commit -m "Describe the change"
```

### View history

``` bash
git log
git log --oneline
git log --oneline --graph --decorate --all
```

### Remove or rename tracked files

``` bash
git rm old-file.txt
git mv old-name.txt new-name.txt
```

These commands stage the removal or rename.

## 8. Working with branches

A branch lets you develop independently from another line of work.

``` bash
git branch                  # List local branches
git branch feature-login    # Create a branch
git switch feature-login    # Switch to it
git switch -c feature-cart  # Create and switch
```

Older equivalent for switching:

``` bash
git checkout feature-login
```

Delete a branch after its work has been integrated:

``` bash
git branch -d feature-login
```

Force-delete a local branch (only when you are sure its work is no
longer needed):

``` bash
git branch -D feature-login
```

## 9. Merge, rebase, and squash

These are related but different ways of managing branch history.

### Merge

Merge integrates changes from one branch into another and preserves the
existing commits.

``` bash
git switch main
git merge feature-login
```

-   Preserves branch history.
-   May create a merge commit.
-   Useful when you want to show how work was integrated.

### Rebase

Rebase replays commits from your branch on top of a new base commit.

``` bash
git switch feature-login
git rebase main
```

-   Often produces a linear history.
-   Rewrites the commit IDs of the commits being replayed.
-   Avoid rebasing commits that other people already depend on, unless
    your team has agreed on that workflow.

If conflicts occur, resolve the files, then run:

``` bash
git add <resolved-file>
git rebase --continue
```

To cancel the rebase:

``` bash
git rebase --abort
```

### Squash

Squashing combines multiple commits into one commit. It can be done with
interactive rebase:

``` bash
git rebase -i HEAD~3
```

In the editor, keep the first commit as `pick` and mark later commits as
`squash` (or `s`) to combine them. Save and follow the prompts to create
one commit.

A squash merge on GitHub or another hosting platform is a separate
option that combines a pull request's changes into one commit on the
target branch.

### Quick comparison

  -----------------------------------------------------------------------
  Method                  What it does            Typical result
  ----------------------- ----------------------- -----------------------
  Merge                   Integrates branches     Keeps original commits;
                                                  may add a merge commit

  Rebase                  Replays commits on a    Usually linear history;
                          new base                commit IDs change

  Squash                  Combines several        One consolidated commit
                          commits                 
  -----------------------------------------------------------------------

## 10. Working with remote repositories

A remote is a named reference to another repository, often hosted on
GitHub.

``` bash
git remote -v
git remote add origin https://github.com/username/repository.git
git remote set-url origin https://github.com/username/repository.git
```

### Push

``` bash
git push
git push -u origin main
```

`-u` sets the upstream tracking branch, so later pushes and pulls can
often omit the remote and branch names.

### Fetch

``` bash
git fetch origin
```

Downloads remote branches and commits but does not merge them into your
current branch.

### Pull

``` bash
git pull
```

Fetches and integrates updates from the configured upstream branch.
Depending on configuration, integration may use merge or rebase.

### Upstream tracking

A local branch can track a remote branch. For example:

``` bash
git push -u origin feature-login
```

After tracking is set, `git push` and `git pull` usually know which
remote branch to use.

## 11. Handling merge conflicts

A conflict happens when Git cannot automatically combine changes, often
because the same part of a file was changed differently.

A typical process:

1.  Run the merge or pull that reports the conflict.
2.  Run `git status` to find conflicted files.
3.  Open each file and decide what the final content should be.
4.  Remove conflict markers such as `<<<<<<<`, `=======`, and `>>>>>>>`.
5.  Stage the resolved files.
6.  Complete the operation.

For a merge:

``` bash
git add <resolved-file>
git commit
```

For a rebase:

``` bash
git add <resolved-file>
git rebase --continue
```

To cancel a merge that is in progress:

``` bash
git merge --abort
```

## 12. Undoing changes safely

Choose the command based on what you want to undo.

### Discard unstaged changes in a file

``` bash
git restore file.txt
```

This discards local edits to that file. The changes cannot normally be
recovered through Git, so check first.

### Unstage a file but keep its edits

``` bash
git restore --staged file.txt
```

### Create a new commit that reverses an earlier commit

``` bash
git revert <commit-id>
```

This is usually the safer option for changes already shared with others.

### Move the current branch back to an earlier commit

``` bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

-   `--soft`: moves the branch pointer; changes remain staged.
-   `--mixed` (default): moves the pointer; changes remain in the
    working directory but are unstaged.
-   `--hard`: resets the working directory and staging area too. It can
    permanently discard uncommitted work.

Use reset carefully, especially on shared branches.

## 13. .gitignore

A `.gitignore` file tells Git which untracked files or paths to ignore.

Example `.gitignore`:

``` gitignore
# Dependencies
node_modules/

# Environment secrets
.env
.env.*

# Build output
dist/
build/

# Logs
*.log

# Operating system files
.DS_Store
Thumbs.db
```

Important: `.gitignore` does not automatically stop tracking a file that
Git already tracks. To stop tracking it while keeping the local file:

``` bash
git rm --cached .env
```

Never commit passwords, API keys, or other secrets.

## 14. Tags

Tags mark particular points in history, commonly releases.

``` bash
git tag                     # List tags
git tag v1.0.0              # Create a lightweight tag
git tag -a v1.0.0 -m "Version 1.0.0"
git push origin v1.0.0
git push origin --tags
```

## 15. Stashing changes

Stash temporarily stores local changes so you can work on something else
without making a commit.

``` bash
git stash
git stash list
git stash pop
git stash apply
git stash drop
```

-   `pop` reapplies the latest stash and removes it if successful.
-   `apply` reapplies it but keeps the stash entry.
-   `drop` removes a stash entry.

To include untracked files:

``` bash
git stash -u
```

## 16. Forks and pull requests

-   **Fork:** your own hosted copy of another person's repository.
-   **Pull request (PR):** a request to review and integrate your
    changes into another branch or repository.

A common contribution workflow:

1.  Fork the project on the hosting platform.
2.  Clone your fork.
3.  Create a feature branch.
4.  Make and commit changes.
5.  Push the branch to your fork.
6.  Open a pull request.
7.  Respond to review feedback and update the branch.

## 17. A common team workflow

``` bash
# Get the latest main branch
git switch main
git pull origin main

# Create a feature branch
git switch -c feature-login

# Make changes, then stage and commit
git add .
git commit -m "Add login feature"

# Publish the branch
git push -u origin feature-login
```

Then open a pull request for review. After approval, the team can merge
or squash-merge it according to its project policy.

## 18. Useful advanced commands

``` bash
git show <commit-id>           # Inspect a commit
git blame file.txt              # See who last changed each line
git cherry-pick <commit-id>     # Apply a specific commit to current branch
git reflog                      # See recent movements of HEAD and branch refs
git clean -n                    # Preview removal of untracked files
git clean -f                    # Remove untracked files (use carefully)
```

`git reflog` can help find commits after some reset or branch movement.
It is not a substitute for backups.

## 19. Common Git mistakes to avoid

-   Do not use `git reset --hard` unless you understand what will be
    discarded.
-   Do not force-push to shared branches without team agreement.
-   Do not rebase shared commits casually.
-   Do not commit secrets or generated dependency folders.
-   Check `git status` and review your diff before committing.
-   Write clear commit messages that explain the change.
-   Pull or fetch regularly to reduce integration surprises.

## 20. Quick command cheat sheet

  Task                              Command
  --------------------------------- ---------------------------
  Initialize repository             `git init`
  Copy remote repository            `git clone <url>`
  Check status                      `git status`
  Stage a file                      `git add <file>`
  Commit changes                    `git commit -m "message"`
  View commits                      `git log --oneline`
  Create branch                     `git switch -c <branch>`
  Switch branch                     `git switch <branch>`
  Merge branch                      `git merge <branch>`
  Rebase branch                     `git rebase <branch>`
  Download remote updates           `git fetch`
  Download and integrate updates    `git pull`
  Upload commits                    `git push`
  Show remotes                      `git remote -v`
  Temporarily save changes          `git stash`
  Undo a commit with a new commit   `git revert <commit>`
  Ignore files                      Edit `.gitignore`

## Final recap

-   **Git** tracks changes to your project.
-   **Repository** stores project history.
-   **Commit** saves a snapshot.
-   **Branch** gives you an independent line of work.
-   **Merge** integrates branches while preserving their commits.
-   **Rebase** replays commits on a new base.
-   **Squash** combines multiple commits into one.
-   **Remote** is another copy of the repository, often hosted online.
-   **Fetch** downloads remote information; **pull** downloads and
    integrates it; **push** uploads your commits.
-   **Global configuration** applies Git settings across your
    repositories for your user account.
-   **Upstream** is the remote branch a local branch tracks.

**Best habit:** check `git status`, review your changes, commit small
logical updates, and coordinate before rewriting shared history.
