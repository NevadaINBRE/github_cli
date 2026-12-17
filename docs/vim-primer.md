# Vim Quick Primer

Before we configure Git and start editing scripts, commit messages, and merge conflicts, let's take 15 minutes to learn the essentials of **Vim**.

## Why Learn Vim?

* **Everywhere you go:** Vim is pre-installed on virtually every macOS laptop, Linux workstation, Docker container, and university HPC cluster.
* **Git's native editor:** Whenever Git opens an editor for a multi-line commit message or a merge commit, Vim is the universal default.
* **Fast over SSH:** Unlike graphical editors, Vim runs instantaneously inside any remote terminal connection.

Vim has a reputation for feeling strange for the first five minutes, mostly because people don't know about **modes**. Once you understand modes, you only need about ten commands to be completely comfortable!

---

## 1. The #1 Concept: Modes

Unlike Microsoft Word or Notepad, Vim does **not** immediately insert letters when you press keys. Instead, it operates in **modes**:

```
                        press  i  (or a, o)
   ┌──────────────────┐ ────────────────────▶ ┌──────────────────┐
   │   NORMAL MODE    │                       │   INSERT MODE    │
   │  (default mode)  │ ◀──────────────────── │ (type text here) │
   │  navigate, dd, u │      press  Esc       │                  │
   └──────────────────┘                       └──────────────────┘
            │  ▲
   type  :  │  │  press  Enter  (or Esc)
            ▼  │
   ┌──────────────────┐
   │ COMMAND-LINE MODE│
   │  :w  :q  :wq :q! │
   └──────────────────┘
```

1. **Normal Mode** *(where you always start)*: Keys act as **commands** (moving around, deleting lines, undoing). **Whenever you feel lost, press `Esc` twice**, as it always brings you safely back to Normal Mode.
2. **Insert Mode**: Behaves like a regular text editor. You will see `-- INSERT --` at the bottom-left corner of the terminal. Press `i` to enter Insert Mode, and `Esc` when you are done typing.
3. **Command-Line Mode**: Used to save, quit, or run commands. From Normal Mode, type `:` followed by a command and press **Enter** (for example, `:wq` to write and quit).

---

## 2. Hands-On: Create and Save Your First File

Let's practice on a throwaway file in your home directory so you can experiment freely.

Open a new file named `vim_practice.txt`:

```bash
vim ~/vim_practice.txt
```

Your screen will show empty lines marked with `~` down the left edge. Follow these steps carefully:

1. **Enter Insert Mode:** Press **`i`**. Confirm `-- INSERT --` appears at the bottom left.
2. **Type a few lines of text:**
   ```text
   RNA-seq Workshop Checklist:
   1. Check raw FASTQ quality
   2. Trim adapters
   3. Delete this accidental line
   4. Align reads to reference genome
   ```
3. **Return to Normal Mode:** Press **`Esc`**. Notice `-- INSERT --` disappears.
4. **Save and quit:** Type **`:wq`** and press **Enter** (`w` = write/save, `q` = quit).

Verify your file was saved back in your terminal:

```bash
cat ~/vim_practice.txt
```

Congratulations! You just defeated the oldest rite of passage in Linux: opening, editing, saving, and exiting Vim.

---

## 3. Essential Editing Commands

Now let's reopen the file to practice the handful of Normal Mode commands you will use constantly with Git:

```bash
vim ~/vim_practice.txt
```

Try each of these in **Normal Mode** (make sure `-- INSERT --` is *not* visible):

### Moving Around

* Use your **arrow keys** (or `h` left, `j` down, `k` up, `l` right) to move the cursor.
* Press **`gg`** to jump to the very **top** of the file.
* Press **`G`** *(Shift + g)* to jump to the very **bottom** of the file.

### Deleting, Copying, Pasting & Undoing

In Vim, copying is called **yanking** (`y`) and pasting is called **putting** (`p`).

1. **Delete (cut) a line:** Move your cursor down onto `3. Delete this accidental line` and press **`dd`** (press `d` twice quickly). The entire line vanishes! *(This is especially handy later when cleaning up Git merge conflict markers.)*
2. **Undo and redo:** Press **`u`** to undo that deletion and bring the line back, then press **`Ctrl + r`** to redo the deletion.
3. **Copy and paste a line:** Move your cursor onto `2. Trim adapters`, press **`yy`** to yank (copy) the entire line, then press **`p`** to paste it on the line directly below (`P` pastes above the cursor).
4. **Copy multiple lines:** Prefix `yy` with a number to copy several lines at once. For example, move to line 1 and press **`2yy`**, then jump to the bottom with **`G`** and press **`p`** to paste both lines!
5. **Move a line (cut & paste):** Remember that `dd` cuts the deleted line into Vim's clipboard register. Pressing `dd` on one line, moving elsewhere, and pressing `p` cleanly moves that line.

Clean up any extra test copies you pasted using **`dd`** or **`u`** so your checklist looks tidy again.

### Adding a New Line

1. Move your cursor to the bottom line (`4. Align reads to reference genome`).
2. Press **`o`** *(lowercase o)*. Vim automatically opens a brand-new blank line below your cursor and switches straight into **Insert Mode**!
3. Type `4. Summarize alignment statistics` (or fix the numbering on the line above by navigating to it, pressing `x` to delete a single character, then `i` to type).
4. Press **`Esc`** to return to Normal Mode.

### Searching Inside a File

1. From Normal Mode, type **`/FASTQ`** and press **Enter**. Vim jumps straight to the word `FASTQ`.
2. Press **`n`** to jump to the next match (if there are multiple).

### Saving vs. Abandoning Changes

* To **save and exit**, type **`:wq`** and press **Enter**.
* What if you accidentally deleted half a script and just want to escape without saving anything? Press **`Esc`**, type **`:q!`** (the `!` forces Vim to quit without saving), and press **Enter**.

Go ahead and save your edits now with **`:wq`**.

---

## 4. Power Tips for Writing Scripts in Vim

Now let's practice two Vim shortcuts that save researchers tons of time (and prevent frustrating typos) when editing Bash, Python, or R scripts.

Create a small practice script called `~/vim_practice.sh`:

```bash
cat << 'EOF' > ~/vim_practice.sh
#!/usr/bin/env bash
minimum_read_depth_threshold=20
sample_expression_matrix="data/counts.csv"

echo "Checking samples..."
echo "Running experimental normalization..."
echo "Generating temporary QC plot..."
echo "Cleaning up intermediate files..."
EOF
```

Open it in Vim:

```bash
vim ~/vim_practice.sh
```

### Autocompleting Long Words & Variable Names (`Ctrl + n`)

Typing long, descriptive variable names like `minimum_read_depth_threshold` or `sample_expression_matrix` over and over is tedious and error-prone. Vim has built-in word completion that scans your file automatically!

1. Press **`G`** to jump to the last line, then press **`o`** to open a new blank line below in **Insert Mode**.
2. Type `echo "Threshold: $min` and **stop there**.
3. Press **`Ctrl + n`** (next match). Vim immediately completes `$minimum_read_depth_threshold` for you!
4. Finish the line by typing `"` and pressing **Enter**.
5. Now type `echo "Matrix: $sam` and press **`Ctrl + n`** to autocomplete `$sample_expression_matrix`, then close the quote `"`.
6. Press **`Esc`** to return to Normal Mode.

!!! tip "Multiple Completion Matches"
    If several words in your file start with the same letters, Vim displays a small popup menu. Keep pressing **`Ctrl + n`** to cycle forward through matches or **`Ctrl + p`** to cycle backward, then simply keep typing once the right word is highlighted.

### Commenting Out a Block of Code (Visual Block Mode)

When debugging a pipeline, you often want to temporarily comment out 3 to 10 lines of code at once without typing `#` on every line manually. Vim's **Visual Block Mode (`Ctrl + v`)** lets you edit a vertical column across multiple lines simultaneously.

Let's comment out the three middle `echo` lines (`Running experimental normalization...`, `Generating temporary QC plot...`, and `Cleaning up intermediate files...`):

1. In **Normal Mode**, move your cursor onto the first letter `e` of `echo "Running experimental normalization..."`.
2. Press **`Ctrl + v`** to enter **Visual Block Mode** (`-- VISUAL BLOCK --` appears at the bottom left).
3. Press **`j`** twice (or the Down arrow twice) to highlight the `e` column across all three lines.
4. Press **`I`** *(uppercase Shift + i)* to insert at the start of every selected line.
5. Type **`# `** (a hash symbol followed by a space). Note that it appears on only the top line while you type, which is completely normal!
6. Press **`Esc`** (wait a split second or press `Esc` twice). Instantly, `# ` appears at the beginning of all three lines:

```bash
echo "Checking samples..."
# echo "Running experimental normalization..."
# echo "Generating temporary QC plot..."
# echo "Cleaning up intermediate files..."
```

??? tip "How to Uncomment a Block of Code"
    Removing comments from a block uses the exact same Visual Block trick in reverse:

    1. Move your cursor to the `#` on the first commented line.
    2. Press **`Ctrl + v`** to enter Visual Block Mode.
    3. Press **`j`** twice to highlight down all three `#` characters, then press **`l`** (or Right arrow) once to also highlight the space after `#`.
    4. Press **`x`** (or **`d`**) to delete `# ` from all three lines at once!

Save and quit with **`:wq`**, then inspect your finished script with `cat ~/vim_practice.sh`.

---

## 5. Vim Quick Reference

You only need these commands for the rest of this workshop:

| Mode | Key / Command | Action |
|---|---|---|
| Normal → Insert | `i` | Enter Insert Mode before cursor |
| Normal → Insert | `o` | Open a new line below and enter Insert Mode |
| Insert | `Ctrl + n` / `Ctrl + p` | Autocomplete word/variable name (next / previous match) |
| Insert → Normal | `Esc` | Exit Insert Mode and return to Normal Mode |
| Normal | Arrow keys or `h j k l` | Move cursor left, down, up, right |
| Normal | `gg` / `G` | Jump to top / bottom of file |
| Normal | `x` | Delete single character under cursor |
| Normal | `dd` | Delete (cut) entire current line |
| Normal | `yy` / `3yy` | Copy (yank) current line / copy 3 lines |
| Normal | `p` / `P` | Paste (put) copied or cut line(s) below / above cursor |
| Normal | `u` / `Ctrl + r` | Undo / Redo last change |
| Normal | `/pattern` + `Enter` | Search forward for `pattern` (`n` for next match) |
| Visual Block | `Ctrl + v` → `j` → `I` → `# ` → `Esc` | Comment out a selected block of lines |
| Visual Block | `Ctrl + v` → `j` → `l` → `x` | Uncomment a selected block of lines |
| Command-Line | `:w` | Save (write) file without quitting |
| Command-Line | `:q` | Quit (only works if no unsaved changes) |
| Command-Line | `:wq` | Save and quit |
| Command-Line | `:q!` | Quit immediately and **discard** unsaved changes |

!!! tip "Want More Practice Later?"
    Your terminal already includes an interactive 20-minute Vim training lesson built right in! Anytime after the workshop, just run `vimtutor` in your terminal to practice at your own pace.

Now that you can comfortably edit files in Vim, let's configure Git and set up SSH authentication in [Git Configuration & SSH Keys](config-and-ssh.md).
