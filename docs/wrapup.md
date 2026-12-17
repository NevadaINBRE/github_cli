# Workshop Wrap-up

Congratulations! You have successfully completed the Nevada Bioinformatics Center Git & GitHub Workshop.

Moving from ad-hoc file copies (`analysis_v2_FINAL.R`) to structured version control with Git is one of the highest-impact habits you can build as a computational researcher. It can feel unfamiliar at first, but with just a handful of commands you now have a reliable computational lab notebook for every project you run.

## What You Have Achieved

Over the course of this workshop, you have learned how to:

* **Edit Files Confidently in Vim:** Navigate modes, edit text, delete lines, and save or discard changes cleanly in the terminal.
* **Configure Git & Authenticate Securely:** Set up your local Git identity and generate Ed25519 SSH keys to connect seamlessly with GitHub from the terminal without typing passwords.
* **Initialize & Clone Projects:** Turn a local research directory into a version-controlled repository (`git init`), protect raw data with `.gitignore`, link remotes, and clone existing repositories from GitHub (`git clone`).
* **Track & Sync Changes:** Use the core daily workflow (`git status`, `git diff`, `git add`, `git commit`, `git push`, and `git pull`) to record clear snapshots and keep your local and GitHub copies synchronized.
* **Manage Versions Safely:** Inspect project history with `git log` and `git show`, experiment safely using branches (`git switch`, `git merge`), resolve merge conflicts calmly, and undo mistakes without losing work.

## Why This Matters

Modern journals, funding agencies, and collaborators increasingly expect transparent, reproducible computational workflows. By tracking your analysis scripts, environment recipes, and documentation in Git, publishing your repositories on GitHub, and archiving release snapshots with a DOI via [Zenodo](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content), you ensure your exact computational methods can be verified, reproduced, and built upon years later.

## Next Steps & Resources

As you begin applying Git to your own research projects, here are a few excellent resources to keep bookmarked:

* [GitHub Official Documentation](https://docs.github.com/) - Comprehensive guides on SSH keys, Pull Requests, Issues, and GitHub Actions.
* [Pro Git Book (Free Online)](https://git-scm.com/book/en/v2) - The authoritative, clearly written reference on everything Git.
* [Software Carpentry: Version Control with Git](https://swcarpentry.github.io/git-novice/) - Researcher-focused tutorials covering collaboration and Pull Requests.
* [Nevada Bioinformatics Center: Docker Workshop](https://nevadainbre.github.io/docker_tutorial/) - Pair your version-controlled code with reproducible software containers!

Thank you for taking the time to modernize your computational workflows with us. We can't wait to see the incredible, reproducible science you publish next!

*- Hans and the Nevada Bioinformatics Center Team*

---

## Cleaning Up

Now that the workshop is complete, you are welcome to keep your practice repository for reference, or clean up the temporary directories and GitHub test repository we created during the exercises.

### Deleting Your Practice Repository on GitHub

Git does not allow deleting a remote repository from the command line. To remove `rnaseq_qc_project` from your GitHub account:

1. Log into [github.com](https://github.com/) in your web browser.
2. Open your **`rnaseq_qc_project`** repository.
3. Click the **Settings** tab in the top repository menu.
4. Scroll all the way to the bottom to the **Danger Zone** and click **Delete this repository**.
5. Follow the confirmation prompts and type `yourusername/rnaseq_qc_project` to confirm.

### Cleaning Up Local Practice Directories

!!! danger "Be careful with `rm -rf`!"
    Double-check these paths before hitting Enter to ensure you do not accidentally delete important files on your system.

```bash
cd ~
rm -f ~/vim_practice.txt ~/vim_practice.sh
rm -rf ~/rnaseq_qc_project
rm -rf ~/git_clone_practice
```

!!! info "Keep Your Git Config & SSH Keys!"
    Do **not** delete `~/.gitconfig` or `~/.ssh/id_ed25519`. Those are permanent one-time configurations that will keep working for all of your future research repositories!
