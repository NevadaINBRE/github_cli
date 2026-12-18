# Branches & Commit History

Every time you run `git commit`, Git stores a complete, immutable snapshot of your project. This unlocks two superpowers for researchers:

1. **Time travel through your history:** Inspect exactly what changed between any two versions of an analysis, even months after a manuscript was submitted.
2. **Parallel experimentation with branches:** Test a new filtering threshold, refactor a script, or address a reviewer's comment in an isolated sandbox without risking your working `main` pipeline.

---

## 1. Inspecting Commit History (`git log` & `git show`)

Make sure you are in `~/rnaseq_qc_project`, and inspect your project's commit history:

```bash
cd ~/rnaseq_qc_project
git log
```

Git displays every commit in reverse chronological order (newest at the top), showing:

* **Commit hash:** A unique 40-character SHA-1 identifier (e.g., `a1b2c3d4...`). You only need the first 7 characters to refer to a commit.
* **`HEAD -> main`:** `HEAD` is Git's pointer showing *which branch and commit you are currently viewing*.
* **Author & Date:** Taken from your `git config` identity.
* **Commit message:** Your lab notebook description of what changed.

*(Press `q` if the output opens in a pager and you want to return to your prompt.)*

### Compact History Views

In busy projects, the full `git log` output can get long. Use these compact flags daily:

```bash
# One line per commit (short hash + message)
git log --oneline

# Visual branch graph showing all branches and remotes
git log --oneline --graph --decorate --all

# Only the last 3 commits
git log -n 3 --oneline
```

You can also create an alias to make long git log commands easier to use:

```bash
##save the decorate command as "git adog"
git config --global alias.adog "log --all --decorate --oneline --graph"

##now test using it
git adog

```

### Inspecting a Specific Commit

Want to see the exact lines changed in an earlier commit? Copy the 7-character hash of one of your commits from `git log --oneline` and run:

```bash
git show <commit-hash> # (1)!
```

1. Replace `<commit-hash>` with an actual short hash from your `git log --oneline` output (for example, `git show 9f3a1c2`).

You can also compare any two commits directly with `git diff`:

```bash
git diff <older-hash> <newer-hash>
```

---

## 2. Why Use Branches?

Suppose your RNA-seq pipeline on `main` works reliably and generated the figures in your manuscript draft. Now you want to add a new summary metric (or test a Reviewer #2 request), but you aren't sure it won't break existing code.

Instead of copying the whole folder (`rnaseq_qc_project_v2_test`), create a **branch**:

```
                     ┌── commit D ── commit E   (branch: add-depth-stats)
                     │
  commit A ── commit B ── commit C              (branch: main)
                                  ▲
                                 HEAD
```

A branch in Git is lightweight: it takes milliseconds to create and uses virtually zero extra disk space. While you work on `add-depth-stats`, your `main` branch remains untouched and reproducible. Once your new code is tested and verified, you **merge** it cleanly back into `main`.

---

## 3. Creating, Switching, and Working on a Branch

First, list your existing branches:

```bash
git branch
```

The asterisk (`*`) shows your active branch (`* main`).

### Create and Switch to a New Branch

Create a new branch named `add-depth-stats` and immediately switch to it:

```bash
git switch -c add-depth-stats # (1)!
```

1. `-c` stands for **create**. You will also frequently see the older equivalent command `git checkout -b add-depth-stats` in tutorials and documentation, and both do the exact same thing!

Confirm you are now on the new branch:

```bash
git branch
```

You should see `* add-depth-stats`.

### Make a Change on the New Branch

Let's enhance `scripts/qc_summary.sh` on this branch so it also calculates the **mean sequencing depth** across all samples:

```bash
cat << 'EOF' > scripts/qc_summary.sh
#!/usr/bin/env bash
# Summarize sample count, mean read depth, and low-depth samples (< 20M reads)

METADATA="data/sample_metadata.csv"
MIN_READS=20
TOTAL_SAMPLES=$(tail -n +2 "$METADATA" | wc -l)
MEAN_READS=$(awk -F',' 'NR>1 {sum+=$4; n++} END {printf "%.1f", sum/n}' "$METADATA")

echo "=== RNA-seq Sample QC Summary ==="
echo "Total samples: $TOTAL_SAMPLES"
echo "Mean depth: ${MEAN_READS}M reads"
echo "Flagged samples (< ${MIN_READS}M reads):"
awk -F',' -v min="$MIN_READS" 'NR>1 && $4 < min {print "  - " $1 " (" $2 ", " $4 "M reads)"}' "$METADATA"
EOF
```

Test the updated script:

```bash
./scripts/qc_summary.sh
```

It should now print `Mean depth: 26.4M reads` alongside the flagged sample!

Stage and commit this work on your `add-depth-stats` branch:

```bash
git add scripts/qc_summary.sh
git commit -m "Calculate mean sequencing depth in QC summary script"
```

### Watch Your Files Change Between Branches

Now switch back to `main` and inspect `scripts/qc_summary.sh`:

```bash
git switch main
cat scripts/qc_summary.sh
```

Look closely: the `MEAN_READS` calculation has disappeared! Your `main` branch stayed 100% untouched while your new code lives safely on `add-depth-stats`.

Visualize both branches side by side in the commit graph:

```bash
git log --oneline --graph --decorate --all
```

---

## 4. Merging a Branch & Cleaning Up

We tested `add-depth-stats` and verified it works. Let's merge it into `main`!

Make sure you are on the **receiving** branch (`main`), then run `git merge`:

```bash
git switch main
git merge add-depth-stats
```

Because `main` had no new commits since we branched off, Git performs a clean **Fast-forward** merge, moving `main` forward to include our new commit.

Verify that `main` now has the mean depth calculation, then push `main` to GitHub:

```bash
./scripts/qc_summary.sh
git push
```

Once a feature branch has been merged into `main`, it is good housekeeping to delete the local branch pointer (all of its commits remain permanently in `main`'s history):

```bash
git branch -d add-depth-stats # (1)!
```

1. `-d` is a safe delete: Git will refuse to delete the branch if it contains unmerged commits, preventing accidental data loss.

!!! tip "Pushing a Branch to GitHub"
    You can also back up an in-progress branch on GitHub (or open a Pull Request for lab code review) before merging by running `git push -u origin <branch-name>`.

---

## 5. Handling a Merge Conflict (Without Panicking!)

Most of the time, Git merges changes automatically. A **merge conflict** only happens when **two branches edit the exact same line(s) of the same file** in conflicting ways, and Git asks *you* (the scientist) to decide which version is right.

Let's deliberately create and resolve a tiny conflict right now so you know exactly what to do when it happens in real life.

### Step 1: Create a Branch That Lowers the Read Threshold

```bash
git switch -c adjust-threshold
```

Change `MIN_READS=20` to `MIN_READS=15` in `scripts/qc_summary.sh` and commit it:

```bash
sed -i.bak 's/MIN_READS=20/MIN_READS=15/' scripts/qc_summary.sh && rm -f scripts/qc_summary.sh.bak
git add scripts/qc_summary.sh
git commit -m "Lower QC minimum read threshold to 15M"
```

### Step 2: Edit the Exact Same Line Differently on `main`

Switch back to `main`, change `MIN_READS=20` to `MIN_READS=25`, and commit it:

```bash
git switch main
sed -i.bak 's/MIN_READS=20/MIN_READS=25/' scripts/qc_summary.sh && rm -f scripts/qc_summary.sh.bak
git add scripts/qc_summary.sh
git commit -m "Raise QC minimum read threshold to 25M for deep sequencing"
```

### Step 3: Attempt the Merge

```bash
git merge adjust-threshold
```

Git stops and reports a conflict:

```text
Auto-merging scripts/qc_summary.sh
CONFLICT (content): Merge conflict in scripts/qc_summary.sh
Automatic merge failed; fix conflicts and then commit the result.
```

Don't panic! Run `git status` to see which file needs attention (`both modified: scripts/qc_summary.sh`), then open `scripts/qc_summary.sh` in `vim`:

```bash
vim scripts/qc_summary.sh
```

Inside the file, Git has inserted clear conflict markers around the disputed line:

```bash
<<<<<<< HEAD
MIN_READS=25
=======
MIN_READS=15
>>>>>>> adjust-threshold
```

* Between `<<<<<<< HEAD` and `=======` is what is currently on `main`.
* Between `=======` and `>>>>>>> adjust-threshold` is what came from `adjust-threshold`.

### Step 4: Resolve, Stage, and Commit

Suppose after checking with your PI you decide `25M` is the right threshold. In `vim` (staying in **Normal Mode**!), navigate to each line you don't want (the three conflict marker lines `<<<<<<<`, `=======`, `>>>>>>>`, plus `MIN_READS=15`) and press **`dd`** to delete each one, leaving only:

```bash
MIN_READS=25
```

Save and exit `vim` by typing **`:wq`** and pressing **Enter**.

Now mark the conflict as resolved by staging the file and completing the merge commit:

```bash
git add scripts/qc_summary.sh
git commit -m "Resolve merge conflict: keep 25M read depth threshold"
```

Clean up the merged branch and push your updated history to GitHub:

```bash
git branch -d adjust-threshold
git push
git log --oneline --graph --decorate -n 6
```

Look at that clean branching and merging diamond in your `git log --graph` output. You just resolved a real Git merge conflict!

---

## 6. Safely Undoing Mistakes

One of the biggest benefits of Git is peace of mind. Here are three safe commands for undoing common mistakes without destroying your repository:

| Situation | Safe Command | What It Does |
|---|---|---|
| You edited a file and broke it, and haven't staged it yet | `git restore <file>` | Resets `<file>` back to your last committed version. |
| You ran `git add` on the wrong file before committing | `git restore --staged <file>` | Removes `<file>` from the staging area without deleting your edits. |
| You already committed (and maybe pushed) a bad change | `git revert <commit-hash>` | Creates a **new** commit that cleanly reverses the changes from `<commit-hash>`, keeping your history transparent and intact. |

??? tip "Try `git restore` on a Throwaway Edit!"
    Append a junk line to `README.md`, inspect `git diff`, and undo it cleanly:

    ```bash
    echo "ACCIDENTAL LINE" >> README.md
    git diff
    git restore README.md
    git status
    ```
    Your working tree is immediately back to clean!

> **Summary:** Use `git log --oneline --graph` and `git show` to trace your project's evolution, use `git switch -c <branch>` to isolate new analysis ideas safely, and resolve conflicts calmly by editing the markers and running `git add` + `git commit`. Check out the [Git Reference & Glossary](cheat-sheet.md) for a quick-lookup guide you can keep open while working.
