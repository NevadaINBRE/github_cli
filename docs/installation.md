# Software Installation

Before we begin tracking our research workflows with Git, you will need to set up your local environment. Please complete these steps **before** the workshop starts. You will need the following:

* For Windows users: [WSL installed](https://learn.microsoft.com/en-us/windows/wsl/install)
* Git installed and accessible from your terminal
* OpenSSH client installed (included by default on macOS, Linux, and Ubuntu WSL)
* A free [GitHub](https://github.com/) account

If you run into any issues during installation, please arrive 15 minutes early to the workshop so we can help troubleshoot your setup.

## 0. WINDOWS users only: Install WSL

To ensure everyone uses the same Linux command-line tools (including `git`, `ssh`, and `vim`), Windows users should install the Windows Subsystem for Linux (WSL) following the instructions [here](https://learn.microsoft.com/en-us/windows/wsl/install).

Open **PowerShell** (as Administrator) and run the following command:

```powershell
wsl --install
```

This will download and install the default Linux distribution, **Ubuntu**, and may ask you to restart your computer. After restarting, Ubuntu will finish setting up and prompt you to create a Linux username (your usual username is fine) and a Linux password (it can be the same as your Windows password; note that nothing will appear on screen while you type your password, which is normal in Linux).

Once done, you should be inside your Ubuntu Linux terminal. To test this, close the window, open the Windows Start menu search bar, and type **Ubuntu**. Launch the **Ubuntu** app to open your WSL Linux terminal.

!!! tip "Use Ubuntu WSL for the Entire Workshop"
    Windows users should run **all** commands in this workshop inside the **Ubuntu** terminal window, not in PowerShell or Command Prompt.

## 1. Install Git

Depending on your operating system, Git may already be installed. Follow the tab for your system below to check or install it.

=== "Windows"
    Open your **Ubuntu** WSL terminal. Ubuntu ships with Git pre-installed, or you can install/update it with `apt`:

    ```bash
    git --version
    ```

    If you see a version number (for example, `git version 2.43.0`), you are already set! If you see `Command 'git' not found`, install it with:

    ```bash
    sudo apt update && sudo apt install -y git vim
    ```

    Enter your Linux password when prompted.

=== "macOS"
    Open the **Terminal** app (press `Cmd + Space`, type `Terminal`, and press Enter) and run:

    ```bash
    git --version
    ```

    * If Git is already installed, you will see a version number (for example, `git version 2.39.3 (Apple Git-146)`). You are ready to go!
    * If Git is not yet installed, macOS will pop up a dialog prompting you to install the **Xcode Command Line Tools**. Click **Install** and wait a few minutes for it to finish.
    * Alternatively, if you already use [Homebrew](https://brew.sh/), you can install the latest Git with `brew install git`.

=== "Linux"
    Open your terminal and check whether Git is installed:

    ```bash
    git --version
    ```

    If it is not installed, install it using your distribution's package manager:

    ```bash
    # Ubuntu / Debian
    sudo apt update && sudo apt install -y git vim

    # Fedora / RHEL / Rocky Linux
    sudo dnf install -y git vim
    ```

## 2. Create a GitHub Account

[GitHub](https://github.com/) is the most widely used platform for hosting Git repositories in academic research and bioinformatics.

1. Navigate to [https://github.com/](https://github.com/).
2. Click **Sign up** and create a free personal account.
3. Verify your email address and make sure you can log in.

!!! tip "Free GitHub Copilot & Student/Academic Perks"
    * Choose a professional username you are comfortable putting on a CV or in a published paper (for example, `jsmith-bio` or `hvasquezgross`).
    * Register with a personal email so your account stays with you if you change institutions, and add your `.edu` email (e.g., `@unr.edu`) as a secondary address in GitHub Settings.
    * **GitHub Copilot is free with an educational account!** Students (and verified academic researchers/educators) can apply for the [GitHub Education](https://github.com/education/students) Student Developer Pack using their `.edu` email to unlock free access to **GitHub Copilot**, GitHub Pro, and many other developer tools.

## 3. Verify Your Setup

Open your terminal (**Ubuntu** on Windows, **Terminal** on macOS/Linux) and run both commands below to confirm that Git, SSH, and a basic text editor are all working:

```bash
git --version
ssh -V
vim --version | head -n 1
```

You should see version numbers printed for each tool (exact version numbers will vary by system):

```text
git version 2.43.0
OpenSSH_9.6p1 Ubuntu-3ubuntu13, OpenSSL 3.0.13 ...
VIM - Vi IMproved 9.1 ...
```

!!! info "Ready to Go!"
    If all three commands print a version number and you can sign into [github.com](https://github.com/) in your web browser, your computer is completely ready for the workshop. Proceed to the [Vim Quick Primer](vim-primer.md).
