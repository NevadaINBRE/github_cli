# Tracking Changes & Syncing

Now that our `~/rnaseq_qc_project` repository is initialized and linked to GitHub, let's master the five essential Git commands you will use every single day:

* **`git status`** – Check what has changed in your project.
* **`git add`** – Stage specific changes for your next snapshot.
* **`git commit`** – Permanently record that snapshot in your local history.
* **`git push`** – Upload your local commits to GitHub.
* **`git pull`** – Download and integrate new commits from GitHub.

---

## 1. The Git Mental Model: Four Areas

The most common point of confusion for new Git users is understanding *why* saving a change takes two commands (`git add` followed by `git commit`) instead of one.

Think of it like preparing figures and samples for a publication or packing a box to mail:

```
  Working Directory          Staging Area (Index)         Local Repository             Remote (GitHub)
  ┌──────────────────┐       ┌──────────────────┐        ┌──────────────────┐         ┌──────────────────┐
  │  Files you edit  │       │  Changes queued  │        │  Committed       │         │  Shared backup   │
  │  on disk         │──add─▶│  for the next    │─commit▶│  snapshots in    │──push──▶│  on github.com   │
  │                  │       │  commit          │        │  .git/ history   │◀──pull──│                  │
  └──────────────────┘       └──────────────────┘        └──────────────────┘         └──────────────────┘
          ▲                           ▲
          └─────── git status ────────┘
```

* **Working Directory:** Your normal files on disk. Edit freely here!
* **Staging Area:** A holding zone where you carefully pick *which* modified files belong together in the next commit. This lets you edit three different scripts but commit each logical change cleanly on its own.
* **Local Repository (`.git/`):** Your permanent, timestamped history of commits stored safely on your computer.
* **Remote Repository (GitHub):** Your cloud copy of the repository for backup, HPC syncing, and collaboration.

---

## 2. Checking Status & Testing `.gitignore`

Make sure you are inside your project directory:

```bash
cd ~/rnaseq_qc_project
```

First, let's verify that our `.gitignore` file works as expected. Create a dummy raw sequencing file inside `data/`:

```bash
echo "@read1_dummy_sequence" > data/sample_01.fastq.gz
```

Now run `git status`:

```bash
git status
```

You should see output like this:

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Notice two important things:

1. `README.md` and `.gitignore` appear under **Untracked files** (Git sees them, but hasn't recorded them yet).
2. `data/sample_01.fastq.gz` is **completely invisible** to Git because `.gitignore` matched `*.fastq.gz`! Your raw data stays safely on disk without ever polluting your repository.

---

## 3. Staging (`git add`) and Committing (`git commit`)

Let's stage both `.gitignore` and `README.md` so they are ready for our first snapshot:

```bash
git add .gitignore README.md
```

Check `git status` again:

```bash
git status
```

Now the files turn green under **Changes to be committed**:

```text
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   README.md
```

Now record your first snapshot with `git commit`:

```bash
git commit -m "Initialize RNA-seq QC project with README and .gitignore" # (1)!
```

1. The `-m` flag lets you pass a concise commit message inline. If you omit `-m`, Git opens your configured editor (`vim`) so you can write a longer multi-line message (press `i` to type, `Esc`, then `:wq` to save and commit).

Run `git status` once more:

```bash
git status
```

```text
On branch main
nothing to commit, working tree clean
```

"Working tree clean" means every tracked file matches your latest saved commit.

!!! tip "Writing Good Research Commit Messages"
    Six months from now, your commit log is your lab notebook. Write short, specific messages in the imperative tense describing *what* changed and *why*:

    | Avoid (Too Vague) | Prefer (Clear & Scientific) |
    |---|---|
    | `"update"` | `"Filter out samples with fewer than 10M reads"` |
    | `"fixed bug"` | `"Fix off-by-one header skip when counting samples"` |
    | `"stuff"` | `"Add biological replicate metadata for Cohort B"` |

---

## 4. Pushing Your First Commit to GitHub (`git push`)

Your first commit currently exists only on your local machine. Let's upload it to GitHub:

```bash
git push -u origin main # (1)!
```

1. **`-u`** (`--set-upstream`) links your local `main` branch to `origin/main` on GitHub. You only need `-u origin main` the **first time** you push a new branch. From now on, simply running `git push` or `git pull` will know where to sync!

Refresh your `rnaseq_qc_project` repository page in your web browser on GitHub. You will see your `README.md` nicely rendered and your `.gitignore` file live on GitHub!

---

## 5. A Real Research Edit Cycle (`diff`, `add`, `commit`, `push`)

Now let's add realistic research files to our project: a small sample metadata CSV and a bash QC script that checks sequencing depth across samples.

### Step 1: Create Sample Metadata and a QC Script

```bash
cat << 'EOF' > data/sample_metadata.csv
sample_id,condition,replicate,millions_of_reads
S1,control,1,32.4
S2,control,2,28.9
S3,treated,1,35.1
S4,treated,2,9.2
EOF
```

Now write a small script in `scripts/qc_summary.sh` to count samples and summarize read depth:

```bash
cat << 'EOF' > scripts/qc_summary.sh
#!/usr/bin/env bash
# Summarize sample count and total reads from sample_metadata.csv

METADATA="data/sample_metadata.csv"
TOTAL_SAMPLES=$(tail -n +2 "$METADATA" | wc -l)

echo "=== RNA-seq Sample QC Summary ==="
echo "Total samples: $TOTAL_SAMPLES"
EOF
chmod +x scripts/qc_summary.sh
```

Test your script to make sure it runs cleanly:

```bash
./scripts/qc_summary.sh
```

You should see `Total samples: 4`.

### Step 2: Stage, Commit, and Push

Check `git status`, stage the new files, commit them, and push to GitHub:

```bash
git status
git add data/sample_metadata.csv scripts/qc_summary.sh
git commit -m "Add sample metadata CSV and initial QC summary script"
git push
```

Notice we only had to type `git push` this time because we used `-u` earlier!

### Step 3: Modifying a Tracked File & Inspecting `git diff`

Look closely at `data/sample_metadata.csv`: sample `S4` only has `9.2` million reads, which is below a typical 20M read threshold for bulk RNA-seq. Let's update `scripts/qc_summary.sh` to flag low-depth samples:

```bash
cat << 'EOF' > scripts/qc_summary.sh
#!/usr/bin/env bash
# Summarize sample count and flag low-depth samples (< 20M reads)

METADATA="data/sample_metadata.csv"
MIN_READS=20
TOTAL_SAMPLES=$(tail -n +2 "$METADATA" | wc -l)

echo "=== RNA-seq Sample QC Summary ==="
echo "Total samples: $TOTAL_SAMPLES"
echo "Flagged samples (< ${MIN_READS}M reads):"
awk -F',' -v min="$MIN_READS" 'NR>1 && $4 < min {print "  - " $1 " (" $2 ", " $4 "M reads)"}' "$METADATA"
EOF
```

Test the updated script:

```bash
./scripts/qc_summary.sh
```

It should now flag `S4 (treated, 9.2M reads)`!

Before staging the change, inspect the exact line-by-line differences using **`git diff`**:

```bash
git diff
```

Git displays removed lines in red with a `-` prefix and added lines in green with a `+` prefix:

```diff
-# Summarize sample count and total reads from sample_metadata.csv
+# Summarize sample count and flag low-depth samples (< 20M reads)
 
 METADATA="data/sample_metadata.csv"
+MIN_READS=20
 TOTAL_SAMPLES=$(tail -n +2 "$METADATA" | wc -l)
 
 echo "=== RNA-seq Sample QC Summary ==="
 echo "Total samples: $TOTAL_SAMPLES"
+echo "Flagged samples (< ${MIN_READS}M reads):"
+awk -F',' -v min="$MIN_READS" 'NR>1 && $4 < min {print "  - " $1 " (" $2 ", " $4 "M reads)"}' "$METADATA"
```

??? tip "Try committing and pushing this change yourself!"
    Stage `scripts/qc_summary.sh`, commit it with a clear message, and push it to GitHub.

    **Solution:**
    ```bash
    git add scripts/qc_summary.sh
    git commit -m "Flag samples below 20M read depth in QC summary script"
    git push
    ```

!!! info "Viewing Staged Diffs"
    Once you run `git add`, `git diff` will appear empty because it compares your working directory to the staging area. To review changes you have already staged before committing, run `git diff --staged`.

---

## 6. Pulling Changes from GitHub (`git pull`)

In real research, changes don't only flow *up* to GitHub. You might edit a script on the university HPC cluster, accept a collaborator's fix, or update documentation directly on GitHub, and then need to bring those changes down to your laptop.

Let's simulate a remote edit right now!

1. Open your `rnaseq_qc_project` repository on [github.com](https://github.com/).
2. Click on **`README.md`**, then click the **pencil icon (Edit this file)** in the top right.
3. Add a new section at the bottom of the file:
   ```markdown

   ## Usage
   Run `./scripts/qc_summary.sh` from the repository root to inspect sample counts and low-depth flags.
   ```
4. Click **Commit changes...**, add the commit message `Document QC script usage in README`, and click **Commit changes**.

Now your GitHub repository is **one commit ahead** of your local computer. Back in your terminal, pull the remote update down:

```bash
git pull
```

You will see Git fetch the new commit and fast-forward your local `README.md`:

```text
Updating 1a2b3c4..5d6e7f8
Fast-forward
 README.md | 3 +++
 1 file changed, 3 insertions(+)
```

Verify that your local file now has the Usage section:

```bash
cat README.md
```

!!! tip "Best Practice: Always `git pull` Before You Start Working"
    Whenever you switch machines (for example, moving from your laptop to the HPC cluster) or collaborate with lab mates, run `git pull` *before* editing files. This keeps your local copy synchronized and prevents unnecessary merge conflicts.

!!! warning "Crucial Security Check"
    Never commit raw patient data (PHI/HIPAA), private SSH keys, database passwords, or API tokens into a Git repository. Even if you delete them in a later commit, they remain in Git's history! Always keep sensitive data outside your repository or listed in `.gitignore`.

> **Summary:** Your core Git loop is `git status` → edit → `git diff` → `git add` → `git commit` → `git push`, with `git pull` to bring in remote updates. Next, let's learn how to experiment safely with branches and inspect our full commit history in [Branches & Commit History](branches-and-history.md).
