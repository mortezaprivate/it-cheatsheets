# Git & GitHub Commands Cheat Sheet

A reference of everyday Git commands for working with GitHub, with explanations and examples.

> **Git vs GitHub:** **Git** is the version control tool that runs on your computer. **GitHub** is the website that hosts your repositories online. The commands below are Git commands. You use them to send work to GitHub and get it back.

> **PowerShell or Bash?** Every `git` command in this file works **exactly the same** in both. Only the shell commands *around* Git (creating files, listing folders, variables, quoting) differ, and those are covered in [Section 13](#13-powershell-vs-bash-differences).

---

## Table of Contents

1. [Setup (do once)](#1-setup-do-once)
2. [Starting a Repository](#2-starting-a-repository)
3. [The Basic Workflow](#3-the-basic-workflow)
4. [Checking Status & History](#4-checking-status--history)
5. [Working with GitHub (Remotes)](#5-working-with-github-remotes)
6. [Branches](#6-branches)
7. [Undoing Things](#7-undoing-things)
8. [Stashing Work](#8-stashing-work)
9. [Merge Conflicts](#9-merge-conflicts)
10. [Tags](#10-tags)
11. [Ignoring Files (.gitignore)](#11-ignoring-files-gitignore)
12. [SSH Keys for GitHub](#12-ssh-keys-for-github)
13. [PowerShell vs Bash Differences](#13-powershell-vs-bash-differences)
14. [GitHub CLI (gh)](#14-github-cli-gh)
15. [Typical Day-to-Day Workflow](#15-typical-day-to-day-workflow)
16. [Quick Reference Table](#16-quick-reference-table)

---

## 1. Setup (do once)

### Set your name and email
These are attached to every commit you make. Use the email linked to your GitHub account.
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Set the default branch name to `main`
```bash
git config --global init.defaultBranch main
```

### Line endings (important if you use both Windows and Linux/Mac)
Windows ends lines with CRLF, Linux and Mac with LF. This setting stops Git from showing every line as changed.
```bash
git config --global core.autocrlf true     # on Windows
git config --global core.autocrlf input    # on Linux / Mac
```

### Check your settings
```bash
git config --list
git config user.name
```

### Check Git is installed
```bash
git --version
```

---

## 2. Starting a Repository

### Clone an existing repo from GitHub
Downloads the repo into a new folder.
```bash
git clone https://github.com/your-username/it-cheatsheets.git
git clone git@github.com:your-username/it-cheatsheets.git      # using SSH
git clone https://github.com/your-username/it-cheatsheets.git my-folder   # custom folder name
```

### Turn an existing folder into a repo
```bash
cd my-project
git init
```
Then connect it to GitHub (see [Section 5](#5-working-with-github-remotes)).

---

## 3. The Basic Workflow

Git has three stages:

```
Working folder  --git add-->  Staging area  --git commit-->  Local history  --git push-->  GitHub
```

| Stage | Meaning |
|---|---|
| **Working folder** | Files you're editing |
| **Staging area** | Changes you've picked to go in the next commit |
| **Commit** | A saved snapshot in your local history |
| **Push** | Sends your commits to GitHub |

### `git add`: stage changes
```bash
git add README.md            # one file
git add splunk/              # a whole folder
git add .                    # everything in the current folder and below
git add -A                   # every change in the repo, including deletions
git add -p                   # choose piece by piece (interactive)
```

### `git commit`: save a snapshot
```bash
git commit -m "Add Splunk regex explanation"
git commit -m "Short title" -m "Longer description of the change"
git commit -am "Fix typo"    # add + commit, but only for files Git already tracks
```
> **Good commit messages** are short and say *what* changed: `Add top command explanation`, not `stuff` or `update`.

### `git push`: send commits to GitHub
```bash
git push
git push -u origin main      # first push of a branch: -u links it so future pushes just need "git push"
```

### `git pull`: get the latest from GitHub
```bash
git pull
```
> Do `git pull` **before** you start working, especially if you also edit on the GitHub website or another computer.

---

## 4. Checking Status & History

### `git status`: what's changed?
The command you'll use most. Shows changed, staged and untracked files.
```bash
git status
git status -s                # short version
```

Example output:
```
On branch main
Changes not staged for commit:
        modified:   splunk/README.md

Untracked files:
        splunk/explanations/top-command.md
```

### `git log`: commit history
```bash
git log
git log --oneline                    # one line per commit
git log --oneline --graph --all      # visual tree of all branches
git log -5                           # last 5 commits
git log -- splunk/README.md          # history of one file
git log --author="Your Name"
```
Press `q` to exit the log view.

### `git diff`: see exactly what changed
```bash
git diff                     # unstaged changes
git diff --staged            # staged changes (what will be committed)
git diff main..my-branch     # difference between two branches
```

### `git show`: look at one commit
```bash
git show                     # the latest commit
git show a1b2c3d             # a specific commit (use the hash from git log)
```

---

## 5. Working with GitHub (Remotes)

A **remote** is a link to a copy of the repo somewhere else, usually GitHub. The default name is `origin`.

```bash
git remote -v                                                    # list remotes
git remote add origin https://github.com/your-username/repo.git  # connect a local repo to GitHub
git remote set-url origin git@github.com:your-username/repo.git  # change the URL (e.g. HTTPS -> SSH)
git remote remove origin
```

### Push a brand-new local repo to GitHub
First create an **empty** repo on GitHub (no README), then:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/repo.git
git push -u origin main
```

### `git fetch` vs `git pull`
| Command | What it does |
|---|---|
| `git fetch` | Downloads new commits from GitHub but **doesn't change** your files |
| `git pull` | `fetch` + merges them into your current branch |

```bash
git fetch
git status          # now shows if you're behind GitHub
git pull
```

> **HTTPS sign-in:** GitHub no longer accepts your account password for Git. Use a **Personal Access Token** as the password, or sign in through the browser pop-up from Git Credential Manager (installed with Git for Windows), or use SSH keys ([Section 12](#12-ssh-keys-for-github)).

---

## 6. Branches

A branch is a separate line of work. You can experiment without touching `main`.

```bash
git branch                   # list local branches (* = current)
git branch -a                # include branches on GitHub
git branch new-topic         # create a branch
git switch new-topic         # move to it
git switch -c new-topic      # create AND move to it (most common)
git switch main              # go back to main
git branch -d new-topic      # delete (only if merged)
git branch -D new-topic      # force delete
git push -u origin new-topic # put the branch on GitHub
git push origin --delete new-topic   # delete it from GitHub
```
> Older guides use `git checkout`. `git checkout new-topic` = `git switch new-topic`, and `git checkout -b x` = `git switch -c x`. Both still work.

### Merge a branch into main
```bash
git switch main
git pull
git merge new-topic
git push
```

### Rebase (alternative to merge)
Replays your branch's commits on top of the latest `main`, giving a straight-line history.
```bash
git switch new-topic
git rebase main
```
> Only rebase branches that **only you** are using. Rebasing a shared branch rewrites history other people have.

---

## 7. Undoing Things

| Situation | Command |
|---|---|
| Throw away unsaved changes to a file | `git restore file.md` |
| Unstage a file (keep the changes) | `git restore --staged file.md` |
| Fix the last commit's message | `git commit --amend -m "New message"` |
| Add a forgotten file to the last commit | `git add file.md` then `git commit --amend --no-edit` |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo last commit, keep changes unstaged | `git reset HEAD~1` |
| Undo last commit and **delete** the changes | `git reset --hard HEAD~1` ⚠️ |
| Undo a commit already pushed to GitHub | `git revert a1b2c3d` |
| Stop tracking a file but keep it on disk | `git rm --cached file.md` |
| Delete a file and stage the deletion | `git rm file.md` |
| Rename / move a file | `git mv old.md new.md` |

`HEAD` = your current commit. `HEAD~1` = one commit before it.

> ⚠️ **`reset --hard` permanently deletes uncommitted work.**
> ⚠️ **Don't `reset` or `--amend` commits you've already pushed.** Use `git revert` instead. It creates a new commit that undoes the old one, which is safe for shared history.

### Recover "lost" commits
`reflog` records everywhere `HEAD` has been, including commits removed by `reset`.
```bash
git reflog
git reset --hard a1b2c3d     # go back to a hash from the reflog
```

---

## 8. Stashing Work

Temporarily put changes aside (for example, to switch branches or pull) without committing.

```bash
git stash                    # stash changes
git stash -u                 # also stash untracked (new) files
git stash push -m "WIP regex notes"
git stash list
git stash pop                # re-apply the latest stash and remove it
git stash apply              # re-apply but keep it in the list
git stash drop               # delete the latest stash
git stash clear              # delete all stashes
```

> **PowerShell note:** names like `stash@{1}` must be in quotes, because `{ }` means something special in PowerShell:
> ```powershell
> git stash apply 'stash@{1}'     # PowerShell
> ```
> ```bash
> git stash apply stash@{1}       # Bash (quotes are optional)
> ```

---

## 9. Merge Conflicts

A conflict happens when the same lines were changed in two places (for example, on GitHub and on your computer). Git marks them in the file:

```
<<<<<<< HEAD
Your version of the line
=======
The other version of the line
>>>>>>> main
```

**To fix:**
1. Open the file and edit it to what it should be. Delete the `<<<<<<<`, `=======` and `>>>>>>>` lines.
2. Stage and commit:
```bash
git add file.md
git commit -m "Resolve merge conflict"
```

**To give up and go back:**
```bash
git merge --abort
git rebase --abort           # if it happened during a rebase
```
> VS Code shows conflicts with "Accept Current / Accept Incoming / Accept Both" buttons, which makes this much easier.

---

## 10. Tags

Mark a specific commit, usually a version.
```bash
git tag                          # list tags
git tag v1.0                     # tag the current commit
git tag -a v1.0 -m "First release"
git push origin v1.0             # push one tag
git push --tags                  # push all tags
git tag -d v1.0                  # delete a local tag
```

---

## 11. Ignoring Files (.gitignore)

A `.gitignore` file in the repo root lists files Git should never track.

```gitignore
# OS junk
.DS_Store
Thumbs.db

# Editor folders
.vscode/
.idea/

# Secrets - never commit these
.env
*.key
credentials.json

# Logs and temp files
*.log
tmp/
```

> If a file was **already committed**, adding it to `.gitignore` won't remove it. Run `git rm --cached file` and commit.
>
> ⚠️ If you accidentally push a password or API key, **change it straight away**. Deleting it in a new commit doesn't remove it from history.

---

## 12. SSH Keys for GitHub

SSH keys let you push without typing a password or token. Both PowerShell (Windows 10/11 has OpenSSH built in) and Bash use the same `ssh` commands. Only a few steps differ.

### 1. Create a key (same in both)
```bash
ssh-keygen -t ed25519 -C "you@example.com"
```
Press Enter to accept the default location, and optionally set a passphrase.

### 2. Start the SSH agent and add the key

**Bash (Linux / Mac / Git Bash):**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**PowerShell (run as Administrator, once):**
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $HOME\.ssh\id_ed25519
```

### 3. Copy your public key

**Bash:**
```bash
cat ~/.ssh/id_ed25519.pub
```
**PowerShell:**
```powershell
Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard     # copies it to the clipboard
```

### 4. Add it to GitHub
GitHub → **Settings** → **SSH and GPG keys** → **New SSH key** → paste → save.

### 5. Test it (same in both)
```bash
ssh -T git@github.com
```
A success message includes your GitHub username.

> Only ever share the **`.pub`** file. The file without `.pub` is your private key.

---

## 13. PowerShell vs Bash Differences

**All `git` commands are identical.** These are the differences in everything around them.

### Everyday file and folder commands

| Task | Bash | PowerShell |
|---|---|---|
| Current folder | `pwd` | `pwd` or `Get-Location` |
| List files | `ls` / `ls -la` | `ls` / `Get-ChildItem -Force` |
| Change folder | `cd splunk` | `cd splunk` |
| Go up one folder | `cd ..` | `cd ..` |
| Home folder | `cd ~` | `cd ~` or `cd $HOME` |
| Make a folder | `mkdir -p splunk/explanations` | `mkdir splunk\explanations` (creates parents automatically) |
| Create empty file | `touch notes.md` | `New-Item notes.md` |
| Show file contents | `cat notes.md` | `cat notes.md` or `Get-Content notes.md` |
| Copy | `cp a.md b.md` | `cp a.md b.md` or `Copy-Item` |
| Move / rename | `mv a.md b.md` | `mv a.md b.md` or `Move-Item` |
| Delete file | `rm notes.md` | `rm notes.md` or `Remove-Item` |
| Delete folder | `rm -r folder` | `Remove-Item folder -Recurse` |
| Clear screen | `clear` | `clear` or `cls` |
| Search text in output | `git log \| grep "regex"` | `git log \| Select-String "regex"` |
| Open folder in file explorer | `xdg-open .` (Linux) / `open .` (Mac) | `explorer .` or `ii .` |
| Open in VS Code | `code .` | `code .` |

> PowerShell has aliases (`ls`, `cat`, `rm`, `cp`, `mv`), so many Bash commands *look* like they work. But the **flags are different**: `rm -rf folder` fails in PowerShell. Use `Remove-Item folder -Recurse -Force`.

### Writing text to a file

| Bash | PowerShell |
|---|---|
| `echo "# Notes" > notes.md` | `Set-Content notes.md "# Notes"` |
| `echo "more" >> notes.md` | `Add-Content notes.md "more"` |

> ⚠️ In **Windows PowerShell 5.1**, `echo "text" > file` saves the file as UTF-16, which GitHub may show as unreadable or binary. Use `Set-Content` / `Add-Content` instead. PowerShell 7+ uses UTF-8 by default, so it doesn't have this problem.

### Paths

| | Bash | PowerShell |
|---|---|---|
| Separator | `/` | `\` (but `/` also works) |
| Home | `~` or `$HOME` | `~` or `$HOME` |

Git itself always accepts `/`, so `git add splunk/explanations/regex-command.md` works in both.

### Variables

| Task | Bash | PowerShell |
|---|---|---|
| Set a variable | `msg="Add notes"` | `$msg = "Add notes"` |
| Use it | `git commit -m "$msg"` | `git commit -m $msg` |
| Environment variable | `echo $HOME` | `$env:USERPROFILE` |
| Set env var (this session) | `export EDITOR=code` | `$env:EDITOR = "code"` |

### Splitting long commands over multiple lines

| Bash | PowerShell |
|---|---|
| Backslash `\` at the end of the line | Backtick `` ` `` at the end of the line |

```bash
git log --oneline \
  --graph --all
```
```powershell
git log --oneline `
  --graph --all
```

### Running several commands in a row

| | Bash | PowerShell 7+ | Windows PowerShell 5.1 |
|---|---|---|---|
| Run next only if previous succeeded | `git add . && git commit -m "x"` | same `&&` | use `;` (runs regardless) |
| Run one after another | `cmd1; cmd2` | `cmd1; cmd2` | `cmd1; cmd2` |

### Characters that need quotes in PowerShell
`{ }`, `@`, `$`, `` ` `` and `#` can mean special things in PowerShell. Put the argument in **single quotes** to be safe:
```powershell
git stash apply 'stash@{0}'
git log --format='%h %s'
```

### Check which shell / PowerShell version you have
```powershell
$PSVersionTable.PSVersion     # PowerShell
```
```bash
echo $SHELL                   # Bash
```

> **Git Bash:** Git for Windows comes with *Git Bash*, a Bash terminal for Windows. If you prefer Bash commands on Windows, use that and everything in the Bash column works.

---

## 14. GitHub CLI (gh)

`gh` is GitHub's own command-line tool (install from [cli.github.com](https://cli.github.com)). It does GitHub-website things from the terminal. Same commands in PowerShell and Bash.

```bash
gh auth login                            # sign in (browser-based)
gh repo create it-cheatsheets --public --clone
gh repo clone your-username/it-cheatsheets
gh repo view --web                       # open the repo in your browser
gh issue list
gh issue create --title "Add tstats explanation"
gh pr create --fill                      # open a pull request from your branch
gh pr list
```

---

## 15. Typical Day-to-Day Workflow

For a personal notes repo like `it-cheatsheets`:

```bash
cd it-cheatsheets
git pull                                   # 1. get the latest
# ...edit or add files...
git status                                 # 2. see what changed
git add .                                  # 3. stage
git commit -m "Add regex explanation"      # 4. commit
git push                                   # 5. send to GitHub
```

Trying a bigger change on a branch:
```bash
git switch -c add-linux-notes
# ...work, add, commit...
git push -u origin add-linux-notes
git switch main
git merge add-linux-notes
git push
git branch -d add-linux-notes
```

---

## 16. Quick Reference Table

| Command | Purpose |
|---|---|
| `git config --global user.name "..."` | Set your name |
| `git clone <url>` | Download a repo |
| `git init` | Make a folder a repo |
| `git status` | See what's changed |
| `git add <file>` / `git add .` | Stage changes |
| `git commit -m "..."` | Save a snapshot |
| `git push` | Send commits to GitHub |
| `git pull` | Get latest from GitHub |
| `git fetch` | Download without merging |
| `git log --oneline` | Short history |
| `git diff` | Show changes |
| `git switch -c <branch>` | Create + switch branch |
| `git switch <branch>` | Switch branch |
| `git merge <branch>` | Merge into current branch |
| `git restore <file>` | Discard file changes |
| `git restore --staged <file>` | Unstage |
| `git commit --amend` | Edit last commit |
| `git reset --soft HEAD~1` | Undo last commit, keep changes |
| `git revert <hash>` | Safely undo a pushed commit |
| `git stash` / `git stash pop` | Shelve / restore changes |
| `git remote -v` | Show remotes |
| `git tag v1.0` | Tag a version |
| `git reflog` | Recover lost commits |

---

## Resources

- [Pro Git book (free, official)](https://git-scm.com/book/en/v2)
- [GitHub Docs: Git basics](https://docs.github.com/en/get-started/using-git)
- [Oh Shit, Git!?! (fixing common mistakes)](https://ohshitgit.com/)
