# Initializing & Cloning Repositories

A Git **repository** (often called a **repo**) is simply a normal project folder on your computer that contains a hidden `.git/` directory. That hidden `.git/` folder stores the complete history of every tracked file, commit, and branch in your project.

In day-to-day research, there are two ways you get a Git repository onto your computer:

1. **Initialize (`git init`)** a brand-new repository from an existing local project folder.
2. **Clone (`git clone`)** an existing repository that already lives on GitHub (such as a lab pipeline, a published paper's code, or your own project on a new machine like the HPC cluster).

Let's practice both!

---

## 1. Initializing a Local Repository (`git init`)

Imagine you are starting a new RNA-seq quality-control analysis. First, let's create a clean, organized project directory on your machine:

```bash
mkdir -p ~/rnaseq_qc_project/scripts ~/rnaseq_qc_project/data ~/rnaseq_qc_project/results
cd ~/rnaseq_qc_project
```

Right now, this is just an ordinary folder. Turn it into a Git repository with a single command:

```bash
git init
```

You should see output like:

```text
Initialized empty Git repository in /home/username/rnaseq_qc_project/.git/
```

Verify that Git created the hidden `.git/` directory by listing all files (including hidden ones):

```bash
ls -la
```

You will see `.git/` alongside your `data/`, `results/`, and `scripts/` directories.

!!! warning "Where NOT to Run `git init`"
    * **Never** run `git init` directly inside your home directory (`~`), Desktop, or Documents folder, because Git would try to track every file on your computer!
    * **Never** initialize a Git repository inside another Git repository. Always create one dedicated top-level folder per research project.

---

## 2. Adding a `README.md` and `.gitignore`

Every well-documented research repository should start with two foundational files:

### Create a `README.md`

A `README.md` explains what the project does, how it is organized, and how to reproduce the analysis. GitHub automatically displays this file on your repository's front page.

```bash
cat << 'EOF' > README.md
# RNA-seq QC Summary Project

Lightweight scripts and sample metadata for checking RNA-seq sample counts and sequencing depth before alignment.

## Directory Structure
- `data/` – Small sample metadata sheets (raw FASTQ files are ignored)
- `scripts/` – Analysis and QC scripts
- `results/` – Generated output tables and plots (ignored by Git)
EOF
```

### Create a `.gitignore` File

Git is designed for **text-based files** like scripts (`.R`, `.py`, `.sh`, `.nf`), documentation (`.md`), small configuration files (`.yml`, `.csv`), and Dockerfiles. Git is **not** designed for large binary or raw sequencing files, and GitHub blocks individual files larger than 100 MB.

A `.gitignore` file tells Git which files and folders to automatically ignore so you never accidentally commit gigabytes of sequencing data or cluttered temporary files.

```bash
cat << 'EOF' > .gitignore
# Raw and aligned sequencing data
*.fastq
*.fastq.gz
*.fq.gz
*.bam
*.sam
*.vcf.gz

# Generated outputs
results/

# OS and editor clutter
.DS_Store
Thumbs.db
*~

# R and Python temporary files
.Rhistory
.RData
__pycache__/
*.pyc
EOF
```

!!! tip "What Belongs in Git vs. What Doesn't?"
    | Track in Git | Ignore in `.gitignore` |
    |---|---|
    | Analysis scripts (`.R`, `.py`, `.sh`, `.nf`) | Raw data (`.fastq.gz`, `.bam`, `.raw`, `.tif`) |
    | `README.md`, documentation, lab notes | Large generated outputs (`results/`, intermediate files) |
    | Small metadata tables (`sample_metadata.csv`) | Sensitive data (PHI/HIPAA, passwords, API keys) |
    | Environment recipes (`Dockerfile`, `environment.yml`) | Software binaries, OS clutter (`.DS_Store`, `.RData`) |

---

## 3. Connecting Your Local Repository to GitHub

Right now, `~/rnaseq_qc_project` exists only on your local machine. Let's create a matching empty repository on GitHub and connect the two.

### Create an Empty Repository on GitHub

1. Log into [github.com](https://github.com/) in your web browser.
2. Click the **`+`** icon in the top-right corner and select **New repository**.
3. Set **Repository name** to `rnaseq_qc_project`.
4. Add a short **Description** (e.g., `Practice repository for NBC Git workshop`).
5. Choose **Public** or **Private** (either works for this workshop).
6. **Important:** Leave **Add a README file**, **Add .gitignore**, and **Choose a license** all **UNCHECKED** (set to None). We already created our own local files!
7. Click **Create repository**.

### Link the Remote Repository (`git remote add`)

On the Quick Setup page that appears, click the **SSH** button (not HTTPS!) so the URL begins with `git@github.com:`.

Back in your terminal (inside `~/rnaseq_qc_project`), connect your local repo to that GitHub URL.

!!! note "Replace `yourusername`!"
    Make sure to replace `yourusername` in the command below with your actual GitHub username!

```bash
git remote add origin git@github.com:yourusername/rnaseq_qc_project.git # (1)!
```

1. `origin` is simply the standard nickname Git uses for your primary remote repository on GitHub. You could technically name it anything, but nearly everyone uses `origin`.

Verify that the remote is registered properly:

```bash
git remote -v
```

You should see both a `fetch` (download) and `push` (upload) URL pointing to your SSH repository address:

```text
origin  git@github.com:yourusername/rnaseq_qc_project.git (fetch)
origin  git@github.com:yourusername/rnaseq_qc_project.git (push)
```

We haven't made our first commit or pushed anything yet. We'll do that in the very next section! First, let's see how cloning an existing repository works.

---

## 4. Cloning an Existing Repository (`git clone`)

When a repository already exists on GitHub (such as a collaborator's pipeline, a published paper's analysis code, or your own repo when you log into the university HPC cluster), you do **not** run `git init`. Instead, you use `git clone`.

`git clone` does three things automatically in a single step:

1. Creates a new directory with the repository's name.
2. Downloads all project files **and** the complete commit history (`.git/`).
3. Automatically configures the `origin` remote pointing back to GitHub.

### SSH vs. HTTPS Clone URLs

When you click the green **`<> Code`** button on any GitHub repository, you will see two main URL options:

| Protocol | Example URL | When to Use |
|---|---|---|
| **SSH** | `git@github.com:yourusername/repo.git` | **Your own repos and lab collaborations** where you will push changes back to GitHub using your SSH key. |
| **HTTPS** | `https://github.com/org/repo.git` | **Public third-party repos** you only want to download and read (no SSH key or GitHub login required). |

### Practice: Clone a Public Workshop Repository

Let's practice cloning a public Nevada Bioinformatics Center repository into a separate practice folder so we don't nest it inside `~/rnaseq_qc_project`:

```bash
mkdir -p ~/git_clone_practice
cd ~/git_clone_practice
git clone https://github.com/NevadaINBRE/docker_tutorial.git
```

Now step into the cloned directory and inspect what `git clone` set up for you:

```bash
cd docker_tutorial
ls -la
git remote -v
```

Notice that `.git/` is already present and `origin` is already configured, with no `git init` or `git remote add` required!

Now return to your own project directory so we are ready for the next lesson:

```bash
cd ~/rnaseq_qc_project
```

> **Summary:** Use `git init` + `git remote add origin <SSH-URL>` when starting a new local project from scratch, and use `git clone <URL>` when copying an existing project from GitHub. Next, let's learn how to record and sync our changes in [Tracking Changes & Syncing](tracking-changes.md).
