# Git Configuration & SSH Keys

Before you record your first snapshot of code or connect to GitHub, you need to tell Git **who you are** and establish a **secure, passwordless connection** between your computer and your GitHub account.

You only need to do this setup **once per machine** (for example, once on your laptop and once on the university HPC cluster).

## 1. Configuring Your Local Git Identity

Every time you save a change (a **commit**) in Git, Git permanently stamps your name and email address onto that record, just like signing and dating an entry in a physical lab notebook.

Run the following commands in your terminal, replacing the placeholder name and email with your own:

```bash
git config --global user.name "Your Full Name" # (1)!
git config --global user.email "your.email@unr.edu" # (2)!
```

1. Use the name you want associated with your research commits (e.g., `"Jane Doe"`).
2. **Important:** Use the exact email address linked to your GitHub account so GitHub automatically credits commits to your profile. (If you prefer to keep your email private, GitHub provides a `noreply` address under **Settings → Emails**.)

Next, let's set two helpful defaults so Git behaves cleanly and predictably:

```bash
git config --global init.defaultBranch main # (1)!
git config --global core.editor "vim" # (2)!
```

1. Sets the default starting branch name for new repositories to `main`, matching GitHub's modern convention.
2. Tells Git to open `vim` whenever it needs you to write a multi-line commit or merge message, which is the same editor you just practiced in the [Vim Quick Primer](vim-primer.md) and the standard editor available on HPC clusters.

### Verify Your Configuration

Check your settings at any time with:

```bash
git config --list
```

You should see output similar to:

```text
user.name=Jane Doe
user.email=jdoe@unr.edu
init.defaultbranch=main
core.editor=vim
```

!!! info "Where Are These Settings Stored?"
    The `--global` flag saves these settings to a plain text file in your home directory called `~/.gitconfig`. You can inspect it anytime with `cat ~/.gitconfig`. They apply to every Git repository on your machine unless overridden inside a specific project.

---

## 2. Why Use SSH Keys with GitHub?

GitHub no longer accepts your account password when pushing or pulling code from the command line. Instead, you authenticate using either a **Personal Access Token (over HTTPS)** or an **SSH Key (over SSH)**.

For researchers, **SSH keys** are the gold standard:

* **Set it once, use it everywhere:** No expiring tokens to copy-paste every few months.
* **HPC-ready:** SSH keys work seamlessly on headless Linux servers and university HPC clusters.
* **Cryptographically secure:** Much stronger than a typed password.

### How SSH Keys Work

SSH uses **asymmetric cryptography**, which relies on a mathematically linked pair of files generated on your computer:

```
  Your Computer (~/.ssh/)                     GitHub Account
  ┌──────────────────────────────┐            ┌──────────────────────────────┐
  │  id_ed25519      (PRIVATE)   │            │                              │
  │  🔒 NEVER share this file!   │            │                              │
  │                              │   verify   │                              │
  │  id_ed25519.pub  (PUBLIC)  ──┼──upload───▶│  id_ed25519.pub  (PUBLIC)    │
  │  🔑 Safe to upload to GitHub │            │  Matches only your private   │
  └──────────────────────────────┘            └──────────────────────────────┘
```

* **Public key (`id_ed25519.pub`)**: Like an open padlock. You copy its contents onto GitHub (or an HPC cluster). Anyone can see it safely.
* **Private key (`id_ed25519`)**: The only physical key that unlocks that padlock. It stays strictly on your machine.

!!! danger "Never Share Your Private Key!"
    Never email, upload, screenshot, or commit your private key (`~/.ssh/id_ed25519`) to any repository. Only ever copy the file ending in **`.pub`**.

---

## 3. Generating an SSH Key Pair

First, check if you already have an SSH key on this machine:

```bash
ls -la ~/.ssh
```

If you see `id_ed25519` and `id_ed25519.pub`, you already have an Ed25519 key pair (you can reuse it and skip straight to Step 4). If the directory does not exist or you don't see an `id_ed25519` key, generate a new one:

```bash
ssh-keygen -t ed25519 -C "your.email@unr.edu" # (1)!
```

1. `-t ed25519` selects the modern, fast, and highly secure Ed25519 algorithm. `-C` attaches a human-readable label (usually your email or machine name) to the end of the public key so you can identify it later.

The tool will ask you two interactive prompts:

1. **File location:**
   ```text
   Enter file in which to save the key (/home/username/.ssh/id_ed25519):
   ```
   Press **Enter** to accept the default location.

2. **Passphrase:**
   ```text
   Enter passphrase (empty for no passphrase):
   Enter same passphrase again:
   ```
   Entering a passphrase adds an extra layer of security (just in case someone gains access to your laptop). Note that nothing will appear on screen while you type. If you prefer passwordless convenience on a personal, disk-encrypted laptop, you may press **Enter** twice to leave it empty.

When finished, you will see a randomart fingerprint confirming both files were created inside `~/.ssh/`.

---

## 4. Adding Your Key to the SSH Agent

The **SSH agent** runs in the background and holds your unlocked private key in memory so you don't have to re-type your passphrase on every `git push` or `git pull`.

=== "Windows (WSL) / Linux"
    Start the SSH agent in your terminal and register your private key:

    ```bash
    eval "$(ssh-agent -s)" # (1)!
    ssh-add ~/.ssh/id_ed25519 # (2)!
    ```

    1. Launches the background `ssh-agent` process and prints its process ID (e.g., `Agent pid 1234`).
    2. Loads your private key into the agent (enter your passphrase if you set one).

=== "macOS"
    Start the SSH agent and add your key to the macOS Keychain so it persists across reboots:

    ```bash
    eval "$(ssh-agent -s)"
    ssh-add --apple-use-keychain ~/.ssh/id_ed25519
    ```

    *(Optional)* To automatically reload your key from the macOS Keychain whenever you open a new terminal, add these lines to `~/.ssh/config`:

    ```text
    Host github.com
      AddKeysToAgent yes
      UseKeychain yes
      IdentityFile ~/.ssh/id_ed25519
    ```

---

## 5. Adding Your Public Key to GitHub

Now we need to print the contents of your **public** key (the `.pub` file!) and paste it into your GitHub account.

Display your public key in the terminal:

```bash
cat ~/.ssh/id_ed25519.pub
```

You will see a single line starting with `ssh-ed25519` and ending with your email address, similar to:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleKeyDataHere... your.email@unr.edu
```

Select and copy the **entire** line (from `ssh-ed25519` all the way through your email address).

Now register it on GitHub:

1. Open [github.com](https://github.com/) in your web browser and make sure you are signed in.
2. Click your **profile photo** in the top-right corner and select **Settings**.
3. In the left sidebar, click **SSH and GPG keys**.
4. Click the green **New SSH key** button.
5. Give the key a descriptive **Title** identifying the computer (for example, `UNR Lab Laptop` or `MacBook Pro WSL`).
6. Keep **Key type** set to `Authentication Key`.
7. Paste your copied `ssh-ed25519 ...` line into the **Key** text box.
8. Click **Add SSH key** (GitHub may ask you to confirm your password or 2FA code).

---

## 6. Testing Your GitHub Connection

Return to your terminal and test the SSH handshake with GitHub:

```bash
ssh -T git@github.com
```

The very first time you connect, SSH will ask you to verify GitHub's server fingerprint:

```text
The authenticity of host 'github.com (140.82.112.4)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type **`yes`** and press **Enter**.

If everything is configured properly, you will see:

```text
Hi yourusername! You've successfully authenticated, but GitHub does not provide shell access.
```

*(Don't worry about the "does not provide shell access" message, as that's expected! You don't log into GitHub as a Linux server; Git uses SSH strictly to transfer repository data.)*

??? tip "Troubleshooting: `Permission denied (publickey)`?"
    If your connection fails, check these three common culprits:

    1. **Did you copy the `.pub` file?** Double-check that you pasted `id_ed25519.pub` (starting with `ssh-ed25519`) into GitHub, with no extra line breaks.
    2. **Is your key loaded in the agent?** Run `ssh-add -l` to confirm your key is listed. If not, re-run `eval "$(ssh-agent -s)"` and `ssh-add ~/.ssh/id_ed25519`.
    3. **Debug the handshake:** Run `ssh -vT git@github.com` to see exactly which key file SSH is trying to offer to GitHub.

> **Summary:** Your identity is now saved in `~/.gitconfig`, and your computer can securely authenticate with GitHub over SSH. Next, let's create our first local repository and learn how to clone existing projects in [Initializing & Cloning Repositories](init-and-clone.md).
