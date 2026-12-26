<p align="center">
  <img src="media/commitsource.png" width="92" alt="CommitSource logo">
</p>

<h1 align="center">CommitSource</h1>
<p align="center"><strong>A visual Git client for Windows</strong></p>

CommitSource helps you see how a project has changed, choose which edits to save together, and share your work with a team. You can follow the steps below using the buttons in the app.

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NCS2W06XWRT"><strong>Download CommitSource from Microsoft Store</strong></a> &nbsp; · &nbsp;
  <a href="#your-first-commit">Follow the tutorial</a> &nbsp; · &nbsp;
  <a href="https://github.com/jlgaines2006/CommitSource/issues/new/choose">Get help</a>
</p>

## Watch a first commit in 25 seconds

[![Five-step animated walkthrough of staging a file, writing a commit message, and finding the saved commit in CommitSource](media/first-commit.gif)](https://github.com/jlgaines2006/CommitSource/raw/refs/heads/main/media/first-commit.mp4)

[Watch or save the captioned MP4](https://github.com/jlgaines2006/CommitSource/raw/refs/heads/main/media/first-commit.mp4) · [Read the illustrated steps](#your-first-commit)

## Getting started

Install CommitSource and get updates through [Microsoft Store](https://apps.microsoft.com/detail/9NCS2W06XWRT). You’ll also need **Git for Windows** and the **.NET 10 Desktop Runtime (x64)**. If CommitSource asks you to set up Git, follow the prompts. For your Git profile, enter the name and email you want recorded on your commits.

## Your first commit

A **repository** is a project folder whose history Git tracks. A **commit** is a saved snapshot of the changes you choose. In this example, we’ll add iced coffee to a café menu and save that change locally.

### 1. Open your project

Choose **File → Open Repository…** and select a folder that already uses Git. If your project is online, choose **Clone**, paste the repository URL, and pick a local folder.

The left sidebar shows your branches. The **Visual Graph** in the middle shows your project history. **Working Changes** on the right shows the files you’re editing.

![CommitSource with the CafeGuide repository open on main, showing the branch sidebar, Visual Graph, and Working Changes](media/workspace.png)

### 2. Review and choose a change

Edit a file in your usual editor and save it. In our example, we added `- Iced coffee` to `menu.md`. Look for the file under **Unstaged**. Double-click its name to review the edit in **Code Changes**.

Check the box beside the file, then click **Stage Selected**. Staging puts the change on the list for your next commit.

![The checked menu.md file under Unstaged and the enabled Stage Selected button](media/select-file.png)

### 3. Check the Staged list

**Every file under Staged will go into the commit.** To leave a file out, check it under **Staged** and click **Unstage Selected**. This keeps your edits on disk.

![The Staged list contains menu.md and explains that the checkboxes are for unstaging](media/staged-file.png)

### 4. Save your commit

Click **Commit**. Check the author name and email, then type a short summary such as **Add iced coffee to the menu**. You can skip the description and AI options. Click **Commit** in the dialog to save the change on your computer.

![Commit Changes dialog with an example identity, a short summary, and the Commit button](media/commit-dialog.png)

### 5. Find your work and share it when ready

Open **Visual Graph**. Look for your summary on the current branch, shown here as `main`. Select the commit to inspect the files it changed.

![The Visual Graph shows Add iced coffee to the menu on the main branch](media/history.png)

If you want to share the commit, click **Push**. If CommitSource asks where to send a new branch, choose the remote (the online copy of your project), verify the destination branch, and choose **Set Upstream and Push**. This links your local branch to its remote destination for future pushes and pulls.

## What you can do

- **Explore your project’s history.** Follow the Visual Graph to see when branches split and merged. Select a commit to see which files changed.
- **Review your work.** Compare files side by side and choose which changes to include in your next commit.
- **Work on branches.** Create a branch to try an idea, switch between branches, and resolve conflicting edits in the three-way merge editor.
- **Sync with your team.** Fetch updates, pull changes, and push your commits.
- **Draft a commit message.** Optionally use AI to suggest a message, then review and edit it before committing.

## Get help or suggest a feature

1. [Search existing issues](https://github.com/jlgaines2006/CommitSource/issues) to see whether someone has already reported the same problem.
2. Choose **[Report a bug](https://github.com/jlgaines2006/CommitSource/issues/new?template=bug-report.yml)** if something went wrong, or **[Request a feature](https://github.com/jlgaines2006/CommitSource/issues/new?template=feature-request.yml)** if you have an idea.
3. Give your issue a short title and fill in the form. If you’re unsure of a technical detail, you can say “I’m not sure.”

**Issues are public.** Remove passwords, access tokens, private repository addresses, personal details, and confidential code from text and screenshots before posting. Please keep security vulnerabilities out of public issues.
