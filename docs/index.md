# Welcome to Nevada Bioinformatics Center - Git & GitHub Workshop

<img src="https://git-scm.com/images/logos/downloads/Git-Icon-1788C.svg" alt="Git Logo" width="120" style="margin-bottom: 20px;">

Welcome! This interactive workshop is designed specifically for research scientists who want to bring version control and reproducibility into their computational workflows.

As modern research relies more heavily on custom scripts, bioinformatics pipelines, and collaborative analysis across laptops and High-Performance Computing (HPC) clusters, tracking how your code evolves is no longer just a "nice-to-have" skill, *it is essential*.

## Why Git for Researchers?

Have you ever looked inside an analysis folder and seen something like this?

```
rnaseq_analysis.R
rnaseq_analysis_v2.R
rnaseq_analysis_FINAL.R
rnaseq_analysis_FINAL_reviewer2.R
rnaseq_analysis_FINAL_reviewer2_ACTUALLY_FINAL.R
```

Six months later, when a peer reviewer asks which filtering threshold produced Figure 3, trying to figure out which script you actually ran can take days.

**Git** solves this problem permanently. Think of Git as a **computational lab notebook** that records every change you make to your scripts, documentation, and configuration files, along with *who* made the change, *when*, and *why*. Paired with **GitHub**, you get a secure remote backup, effortless syncing between your laptop and the university HPC cluster, and a transparent way to share reproducible code alongside your published papers.

```
  Your Laptop / HPC                   GitHub (Remote)
  ┌─────────────────────────┐         ┌─────────────────────────┐
  │  Local Git Repository   │ ──push─▶│   Remote Repository     │
  │  (full version history) │ ◀─pull──│   (backup + sharing)    │
  └─────────────────────────┘         └─────────────────────────┘
```

## What You Will Learn

In this workshop, you will follow along in your own terminal to master:

1. **Terminal Editing with Vim:** Learn the essential Vim modes and commands to comfortably edit scripts, commit messages, and merge conflicts anywhere.
2. **Configuration & Authentication:** Configure Git locally and generate SSH keys to securely authenticate with your GitHub account without typing passwords.
3. **Starting & Acquiring Projects:** Initialize local repositories from scratch and clone existing projects from GitHub using the command line.
4. **Core Daily Workflow:** Track changes and synchronize work using essential Git commands (`status`, `add`, `commit`, `push`, and `pull`).
5. **Safe Experimentation & History:** Work with branches, resolve merge conflicts, and inspect commit history to manage project versions safely.

> **Git vs. GitHub:** **Git** is the version control tool installed on your computer that tracks file history locally. **GitHub** is an online hosting platform where you store, back up, and share Git repositories. You can use Git entirely offline, and push to GitHub whenever you are ready to sync or collaborate.

Let's get started by ensuring your system meets the [Prerequisites](prerequisites.md).
