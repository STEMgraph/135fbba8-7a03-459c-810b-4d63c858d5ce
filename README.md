<!---
{
  "id": "135fbba8-7a03-459c-810b-4d63c858d5ce",
  "teaches": "Git: Transferring a Repository with git bundle",
  "depends_on": ["e500eb07-846e-4250-aa0b-a2c9d2117af0", "301394c2-6efb-4677-aaff-47091fb8145d"],
  "author": "Stephan Bökelmann",
  "first_used": "2026-12-11",
  "keywords": ["git", "bundle", "offline", "scp", "transfer"]
}
--->

# Git: Transferring a Repository with git bundle

## 1) Introduction
`git clone`, `git fetch` and `git push` all assume that two repositories can talk to each other while the command runs. Sometimes they cannot: a lab computer without network access, a machine behind a firewall that only allows file copies, or a colleague to whom you can send a file but not grant SSH access.

For these cases Git offers **bundles**. A bundle is a **single file** that contains commits together with the branches and tags pointing to them. It is the same data Git would send over the network, written to disk instead. You can move this file in any way you like, for example with `scp`, on a USB stick or as an e-mail attachment, and the receiver can use it **like a read-only remote repository**: it can be cloned and fetched from.

Bundles can also be *incremental*. Once the other side has the full history, you only need to transfer the commits that were added since the last bundle.

You need two machines, **A** (where the project lives) and **B** (the receiver), and a way to copy a file from A to B. In this exercise we use `scp`.

### 1.1) Further Readings and Other Sources
- [Pro Git, Chapter 7.12: Bundling](https://git-scm.com/book/en/v2/Git-Tools-Bundling)
- [Git Documentation: git-bundle](https://git-scm.com/docs/git-bundle)

## 2) Tasks
1. **Prepare a Project on Machine A**: Create a repository with at least three commits and a second branch:

   ```bash
   mkdir ~/bundle-project && cd ~/bundle-project
   git init
   echo "Line 1" > notes.txt
   git add notes.txt
   git commit -m "First commit"
   echo "Line 2" >> notes.txt
   git commit -am "Second commit"
   git switch -c draft
   echo "A draft" > draft.txt
   git add draft.txt
   git commit -m "Add draft"
   git switch master
   ```

2. **Create a Full Bundle**: Pack all branches into one file:

   ```bash
   git bundle create ../project.bundle --all
   ls -lh ../project.bundle
   ```

3. **Inspect the Bundle**: Before you send a bundle, check what is inside:

   ```bash
   git bundle verify ../project.bundle
   git bundle list-heads ../project.bundle
   ```

4. **Transfer the File**: Copy the bundle to machine B as you learned in [SCP: Using SSH to transfer files](https://github.com/STEMgraph/301394c2-6efb-4677-aaff-47091fb8145d):

   ```bash
   scp ../project.bundle <your-user>@<machine-b>:
   ```

5. **Clone from the Bundle**: On machine B, use the file as if it were a repository:

   ```bash
   git clone project.bundle bundle-project
   cd bundle-project
   git log --oneline --all
   git branch -a
   git remote -v
   ```

   Look closely at the URL of `origin`.

6. **Continue Working on A**: Back on A, mark the state you have already shipped and then create new commits:

   ```bash
   git tag last-bundle
   echo "Line 3" >> notes.txt
   git commit -am "Third commit"
   echo "Line 4" >> notes.txt
   git commit -am "Fourth commit"
   ```

7. **Create an Incremental Bundle**: Pack only what B does not have yet:

   ```bash
   git bundle create ../update.bundle last-bundle..master
   ls -lh ../project.bundle ../update.bundle
   ```

   Transfer `update.bundle` to machine B with `scp`.

8. **Apply the Update on B**: In the clone on B:

   ```bash
   git bundle verify ../update.bundle
   git pull ../update.bundle master
   git log --oneline
   ```

   `git bundle verify` checks whether your repository contains the commits the bundle builds upon.

9. **Provoke a Missing Prerequisite**: On B, create a completely new, empty repository with `git init` in another directory and run `git bundle verify` on `update.bundle` from there. Read the error message.

<details>
  <summary>Keeping track of what you already sent</summary>
  The tag <code>last-bundle</code> is just a local bookmark on machine A. After creating an incremental bundle, move it forward with <code>git tag -f last-bundle master</code> so that the next bundle starts where this one ended.
</details>

10. **The Way Back (Optional)**: Create a commit on B, bundle it there with `git bundle create ../from-b.bundle origin/master..master`, copy the file to A and integrate it with `git pull ../from-b.bundle master`.

## 3) Questions
1. What does a bundle file contain, and what does it not contain (think of your working directory and of uncommitted changes)?
2. Why is `update.bundle` not usable on its own in an empty repository?
3. What does `git bundle verify` check?
4. What is the meaning of the range `last-bundle..master`?
5. To which location does `origin` point in a repository cloned from a bundle, and what happens to `git fetch` if you delete that file?
6. Compare a bundle to copying the whole project directory with `scp -r`. What are the advantages of each?
7. When would you prefer a bundle over a direct clone via SSH?

## 4) Advice
A bundle is a snapshot in transit, not a place to work. As soon as two machines can reach each other via SSH, a direct clone or a shared bare repository is more convenient, because nobody has to remember which commits were already shipped.

Bundles are nevertheless worth knowing beyond the offline case: a full bundle created with `--all` is a compact, single-file **backup** of a repository's complete history that can be verified and cloned from years later.
