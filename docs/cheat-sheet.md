# Git Reference & Glossary

Keep this page bookmarked as a quick command cheat sheet and glossary while applying Git to your own research projects.

---

## Essential Command Cheat Sheet

### 1. One-Time Setup & SSH Authentication

| Command | Purpose |
|---|---|
| `git config --global user.name "Your Name"` | Set your commit author name |
| `git config --global user.email "you@unr.edu"` | Set your commit author email (match GitHub) |
| `git config --global init.defaultBranch main` | Use `main` as the default branch for new repos |
| `git config --global core.editor "vim"` | Set default terminal editor for commit messages |
| `git config --list` | View all active Git configuration settings |
| `ssh-keygen -t ed25519 -C "you@unr.edu"` | Generate a new Ed25519 SSH key pair |
| `eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519` | Start SSH agent and load private key |
| `cat ~/.ssh/id_ed25519.pub` | Print your **public** key to paste into GitHub |
| `ssh -T git@github.com` | Test SSH authentication with GitHub |

### 2. Initializing, Cloning & Remotes

| Command | Purpose |
|---|---|
| `git init` | Initialize a new Git repository in the current folder |
| `git clone git@github.com:user/repo.git` | Clone a repository over SSH (for pushing changes) |
| `git clone https://github.com/org/repo.git` | Clone a public repository over HTTPS (read-only) |
| `git remote add origin <SSH-URL>` | Link a local repository to a GitHub remote |
| `git remote -v` | Display configured remote URLs |

### 3. Daily Tracking & Syncing

| Command | Purpose |
|---|---|
| `git status` | Show current branch, modified files, and staged changes |
| `git diff` | Show unstaged line-by-line changes in tracked files |
| `git diff --staged` | Show line-by-line changes already added to the staging area |
| `git add <file>` | Stage a specific file for the next commit |
| `git add .` | Stage all modified and new (non-ignored) files in the directory |
| `git commit -m "Clear message"` | Record staged changes as a permanent local snapshot |
| `git push -u origin main` | Push a new branch for the first time and link upstream tracking |
| `git push` | Upload new local commits to GitHub |
| `git pull` | Fetch and merge new commits from GitHub into your local branch |

### 4. Branches, History & Safe Recovery

| Command | Purpose |
|---|---|
| `git log --oneline` | Compact one-line commit history |
| `git log --oneline --graph --decorate --all` | Visual branch and commit graph |
| `git show <hash>` | Inspect the metadata and diff of a specific commit |
| `git branch` | List local branches (`*` marks active branch) |
| `git switch -c <branch>` | Create a new branch and switch to it (`git checkout -b <branch>`) |
| `git switch <branch>` | Switch to an existing branch (`git checkout <branch>`) |
| `git merge <branch>` | Merge `<branch>` into your currently active branch |
| `git branch -d <branch>` | Safely delete a branch after it has been merged |
| `git restore <file>` | Discard unstaged edits in `<file>` |
| `git restore --staged <file>` | Unstage `<file>` while keeping your edits on disk |
| `git revert <hash>` | Create a new commit that safely reverses an earlier commit |

### 5. Vim Essentials

| Command / Key | Mode | Purpose |
|---|---|---|
| `i` / `o` | Normal → Insert | Insert text at cursor / open new line below |
| `Ctrl + n` / `Ctrl + p` | Insert | Autocomplete word or variable name from file |
| `Esc` | Any → Normal | Return to Normal Mode |
| `dd` / `x` | Normal | Delete (cut) entire line / delete single character |
| `yy` / `p` / `P` | Normal | Copy (yank) line / paste below / paste above |
| `u` / `Ctrl + r` | Normal | Undo / Redo last edit |
| `Ctrl + v` → `j` → `I` → `# ` → `Esc` | Visual Block | Comment out a block of lines |
| `:wq` | Command-Line | Save and quit |
| `:q!` | Command-Line | Quit immediately without saving |

---

## Glossary of Git & GitHub Terms

| Term | Definition |
|---|---|
| **Repository (Repo)** | A project directory tracked by Git, containing your project files and the hidden `.git/` history folder |
| **Working Directory** | The live files currently checked out on your hard drive that you view and edit |
| **Staging Area (Index)** | Intermediate holding area where you select specific changes via `git add` before committing |
| **Commit** | A permanent, timestamped snapshot of staged changes, identified by a unique SHA hash |
| **Commit Hash (SHA)** | Unique cryptographic ID (e.g., `a1b2c3d`) referencing a specific commit in history |
| **HEAD** | Pointer showing which branch and commit are currently active in your working directory |
| **Branch** | An independent line of development allowing you to test changes without affecting `main` |
| **Main** | The default primary branch representing the stable version of a research project |
| **Merge** | Combining commits from one branch into another |
| **Merge Conflict** | Occurs when two branches modify the same lines of a file differently and require manual resolution |
| **Remote (`origin`)** | A copy of your repository hosted on another server (typically GitHub); `origin` is the default nickname |
| **Clone** | Downloading a full copy of a remote repository, including all files and commit history, to your computer |
| **Push / Pull** | Uploading local commits to a remote (`push`) or downloading and merging remote commits locally (`pull`) |
| **`.gitignore`** | Text file listing filename patterns (like `*.fastq.gz` or `results/`) that Git should never track |
| **SSH Key Pair** | A mathematically linked private key (kept secret on your machine) and public key (`.pub`, uploaded to GitHub) used for passwordless authentication |
