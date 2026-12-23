# How to contribute to this repo, step by step

This guide is for someone who has never used git or GitHub before. You do not need to install anything: everything happens on the GitHub website, in your browser.

## Five words first

- **Repository (repo):** the main folder that holds the whole project on GitHub.
- **Branch:** your own copy of the repo. Changes you make there do not reach the original until someone approves them.
- **Commit:** saving the change you made, with a short message saying what you did.
- **main:** the original branch, where the official work lives.
- **Pull request:** a request for the changes in your branch to be merged into `main`; this is what gets reviewed and accepted.
- **Issue:** a place to report a problem or ask a question.

## Step 1: Accept the invitation

You will find an email from GitHub saying you were invited to the repo. Open the link and click **Accept invitation**.

No email? Open <https://github.com/notifications> and the invitation will be there.

If you cannot find it at all, message Mohamed Essam and he will send it again.

## Step 2: Find your folder

Every member has a folder in `docs/` named after their part:

| Part | Owner | Folder |
|-------|-------|--------|
| 1 | Basant Saleh | `docs/part-1/` |
| 2 | Abdullah Hamada | `docs/part-2/` |
| 3 | Mariam Mohamed | `docs/part-3/` |
| 4 | Mohamed Essam | `docs/part-4/` |
| 5 | Abdelaziz Ahmed | `docs/part-5/` |
| 6 | Mohamed Hussein | `docs/part-6/` |

Open your folder: the `README.md` inside it has your name and exactly what your part has to contain.

## Step 3: Upload your work

1. Open your folder (for example `docs/part-3`).
2. Click **Add file** at the top right, then **Upload files**.
3. Drag in your figures and files, or click **choose your files** and pick them from your machine.
4. At the bottom, in the **Commit changes** box, write a short name for the change in the first field, for example: `part-3: models and tuning`.
5. Important: below that field, choose **Create a new branch for this commit and start a pull request**, and name the branch `part-3-mariam-mohamed` (swap in your own part number and name).
6. Click **Propose changes**. That creates the branch and the pull request in one step.

If you want to write text instead of uploading a file: **Add file**, then **Create new file**, name the file, write it, then follow the same steps from 4.

## Step 4: Check the pull request

- The title must be `Part N — <part name>` (for example `Part 3 — Feature Engineering + DBSCAN`).
- In the description, write one line saying what you added.
- Do not change any file outside your own folder.
- If the page did not open on its own, open the **Pull requests** tab, click **New pull request**, and choose your branch.

## Step 5: If something goes wrong

- **No Add file button:** check that you are signed in with the account that was invited, and that you accepted the invitation in Step 1.
- **Propose changes does nothing:** that means there is no change yet; make sure you actually selected the files.
- **A message about a conflict:** someone else edited the same file. Do not try to fix it yourself; message Mohamed Essam.
- **Anything else:** message Mohamed Essam on WhatsApp, or open an **Issue** in the repo describing the problem.

## Simple rules

- Only edit the files inside your own folder.
- Never put passwords or real data in any file.
- Do not commit the dataset itself (`online_retail.csv`) or the model outputs (`*.pkl`, `*.joblib`, `*.xlsx`); they are ignored on purpose.
- If your notebook has a lot of outputs that make it hard to compare, clear them before uploading.
