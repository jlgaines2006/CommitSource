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

## Why CommitSource?

**CommitSource** is a lightweight, native visual Git client for Windows built directly on top of the Git for Windows CLI you already trust. It is designed to stay out of your way: opening quickly, switching between repositories and branches smoothly, and leaving behind the heavy browser runtimes, account lock-ins, and cluttered menus that often slow down desktop Git tools.

Whether you are making your first commit or balancing work and personal codebases every day, CommitSource brings the essentials together in one calm, responsive workspace:

- **Lightweight & genuinely fast.** Built as a native Windows desktop app with minimal overhead, so history browsing, diffs, and branch switches feel immediate, even with several projects open at once.
- **Native Git, zero surprises.** Runs your installed Git directly rather than a custom reimplementation. Your existing `.git/config`, hooks, and credential helpers keep working the way you expect, and a live **Commands** console lets you inspect what ran whenever you want full transparency.
- **Built for real multi-project days.** Assign separate **Git profiles** per repository so work and side projects stay neatly separated automatically. Open multiple repositories in **tabs**, let **Fetch**, **Pull**, and **Push** finish in the background while you keep working, and pick up right where you left off with automatic session restore and **Bookmarks**.
- **Complete visual workflow in one place.** Explore commits in the **Visual Graph**, compare changes side by side, manage **Branches**, **Stashes**, and **Worktrees**, and resolve conflicts with checkboxes in the interactive **3-way Merge Conflict Editor**, all without jumping between tools or memorizing flags.
- **Optional AI, strictly on your terms.** Draft commit messages with **BYOK** (your own OpenAI, Claude, or Gemini key stored in Windows Credential Manager) or run completely locally with **Ollama**. You always see the exact sanitized staged diff before anything is sent, and you can skip AI entirely whenever you prefer.
- **Portable & yours to keep.** Move your profiles, repository pairings, bookmarks, theme, and non-secret AI settings to a new PC with a single **Workspace** `.json` file, with no passwords, tokens, or API keys ever exported.

Simple enough to learn in five minutes and capable enough to grow with your projects, CommitSource is made to be the one Git app you actually enjoy keeping open all day.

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

### Work on personal and work projects at the same time

- **Multiple Git Profiles, assigned per repository.** Create separate profiles for work, freelance, or side projects, and assign each repository its own profile. CommitSource automatically switches your commit author name and email as you move between repository tabs. *(See the [step-by-step guide](#use-separate-profiles-for-work-and-side-projects) below.)*
- **Multi-repository tabs & session restoration.** Open multiple projects side by side in tabs. Reopening CommitSource restores your exact tab order and active tab, and background **Fetch**, **Pull**, and **Push** let you keep working in other tabs while a sync finishes.
- **Bookmarks & Frequently Opened.** Star any project with one click (`★` / `☆`) and reopen it anytime from the **Bookmarks** tab. *(See the [step-by-step guide](#organize-projects-with-tabs-and-bookmarks) below.)*
- **Portable Workspaces.** Export your profiles, repository pairings, bookmarks, frequently opened repositories, and non-secret AI settings to a single `.json` file with **File → Save Workspace…** and restore them on another PC with **File → Open Workspace…**.

### Optional AI commit assistant (BYOK & local models)

- **Bring Your Own Key (BYOK) or run locally.** Use your own developer API key for **OpenAI**, **Anthropic Claude**, or **Google Gemini** (stored safely in **Windows Credential Manager**), or connect to **Ollama** locally on your PC with no cloud account. *(CommitSource also supports native Codex CLI connections and manual copy/paste handoff for Antigravity and Claude subscriptions.)*
- **You stay in control.** AI only sees **staged changes**, skips sensitive files, redacts detected secrets with `[REDACTED]`, and shows you an exact preview before sending. *(See the [step-by-step guide](#draft-a-commit-message-with-ai-optional) below.)*

### Visual Git workflow, built for clarity

- **Visual Graph & history explorer.** See when branches split and merged, check ahead/behind (`↑` / `↓`) counts at a glance, and click any commit to inspect the files it changed. Switching to a tracked branch runs a quick non-blocking check so you know whether you’re up to date with the remote.
- **Side-by-side Code Changes.** Compare unstaged and staged edits in a clean editor-style diff view with **Previous Change** / **Next Change** navigation and choose exactly which files go into your next commit.
- **Branches, Stashes & Worktrees.** Create, rename, switch, merge, and delete branches (including batch deletion in the **Branches** tab). Save unfinished work with **Stashes**, and use **Worktrees** to work on multiple branches simultaneously in separate folders.
- **Interactive 3-way Merge Conflict Editor.** Resolve conflicting edits visually with block and per-line checkboxes, a live result preview, and an optional collapsible **Base** pane.
- **Light & Dark themes, Focus Mode & Live Commands.** Switch between Light and Dark themes, double-click any top workspace tab (**Visual Graph**, **Code Changes**, **Stashes**, **Branches**, **Worktrees**, or **Bookmarks**) to hide the side panels for a wider view, and inspect live Git and AI activity in the **Commands** console (with **Save As** export).
- **Safe remote syncing.** Fetch, pull, and push with clear confirmation dialogs and a guided **Configure Upstream Branch** preview when pushing a new branch.

---

## Use separate profiles for work and side projects

If you use one email for your job and a different email for personal projects, you never have to worry about committing with the wrong name again.

### Step 1: Create your profiles

1. Open the profile menu in the top-right corner of CommitSource (or click **Profile** in the bottom status bar) and choose **Manage Profiles…**.
2. Click **Add Profile** and create your first profile (for example, **Work** with your work name and email).
3. Click **Add Profile** again and create a second profile (for example, **Personal** with your personal name and email).

### Step 2: Assign a profile to each repository

1. Choose **Tools → Repository Profiles…**.
2. For each repository, pick the profile you want under **Assigned Profile** (for example, assign **Work** to `Storefront` and **Personal** to `PhotoLab`).
3. Click **Save**.

![Repository Profiles window assigning the Work profile to Storefront, DesignSystem, and Sandbox, and the Personal profile to PhotoLab](media/repository-profiles.png)

> **Tip:** You can also switch profiles directly from the top-right selector while a repository tab is open. CommitSource automatically remembers that choice for that project.

### Step 3: Commit with confidence

Whenever you switch between repository tabs and click **Commit**, CommitSource automatically selects the right **Commit Identity** for you.

<table>
  <tr>
    <td align="center"><strong>Personal project</strong></td>
    <td align="center"><strong>Work project</strong></td>
  </tr>
  <tr>
    <td><img src="media/commit-personal-profile.png" alt="Commit Changes dialog automatically using the Personal profile" width="420"></td>
    <td><img src="media/commit-work-profile.png" alt="Commit Changes dialog automatically using the Work profile" width="420"></td>
  </tr>
</table>

> **Good to know:** A Git profile only controls the author name and email saved on **new** commits. It does not rewrite old commits or edit `.git/config`. Signing in to GitHub or another remote host stays handled by Git Credential Manager or SSH.

---

## Draft a commit message with AI (optional)

AI in CommitSource is completely optional, and you can always write commit messages yourself. When you want a quick starting draft, you can connect your own API key (**BYOK**) or a local model via **Ollama**.

### Step 1: Add an AI connection

1. Open **Tools → Settings → AI** (or click **Manage AI connections…** inside the **Commit** dialog).
2. Click **Add connection**.
3. Give it a friendly name (for example, `Local Assistant` or `OpenAI Key`).
4. Choose your provider:
   - **OpenAI**, **Anthropic Claude**, or **Google Gemini**: paste your own developer API key (**BYOK**). Your key is stored securely in **Windows Credential Manager**, never in plain text.
   - **Ollama (Local AI on your PC)**: runs completely on your computer with no API key needed.
5. Pick a model, click **Test Connection** to verify it works without sending any code, then click **Save connection**.

![Edit AI Provider dialog configured with local Ollama and the llama3.2 model](media/ai-setup.png)

### Step 2: Review staged changes before anything is sent

1. Stage the files you want to commit.
2. Click **Commit**.
3. Under **AI COMMIT ASSISTANT (OPTIONAL)**, pick your saved connection and click **Review staged changes…**.
4. Read the exact diff shown in the window. CommitSource only includes **staged changes**, skips sensitive files (such as `.env`, `.pem`, `.key`, and SSH keys), and replaces detected secrets with `[REDACTED]`.
5. When you’re comfortable with what’s shown, click **Confirm Generate**.

![Review Staged Changes Before Sending to AI dialog showing the security check and staged diff preview](media/ai-review-diff.png)

### Step 3: Edit the draft and commit

Once the AI suggests a message, review it, tweak the wording if you like, and click **Commit** to save your snapshot.

![Commit Changes dialog with an AI-drafted summary filled in and ready to edit or commit](media/ai-commit-draft.png)

> **Privacy reminder:** Automated secret detection helps catch common tokens and passwords, but it cannot guarantee every sensitive value is recognized. Always skim the preview before clicking **Confirm Generate**.

---

## Organize projects with tabs and bookmarks

Working across several projects at once is easy with repository tabs and bookmarks.

### Step 1: Open multiple repositories in tabs

Click the **`+`** button in the top tab bar (or choose **File → Open Repository…**) to open another project. Each repository gets its own tab so you can jump between them in one click.

- **Background syncing:** When you **Fetch**, **Pull**, or **Push**, the sync runs in the background for that tab, so you can switch to another project and keep working right away.
- **Automatic restore:** When you close and reopen CommitSource, your open tabs come back in the exact same order.
- **Focus mode:** Double-click any workspace tab (**Visual Graph**, **Code Changes**, **Stashes**, **Branches**, **Worktrees**, or **Bookmarks**) to hide both side panels and give yourself more room. Double-click it again to bring them back.

### Step 2: Bookmark your favorite repositories

Click the star (**`☆`**) right on any open repository tab to save it as a bookmark. The star turns filled (**`★`**) so you can see it’s saved.

### Step 3: Jump back in from the Bookmarks tab

Open the **Bookmarks** tab to see all your saved and most-used projects in one place:

- **Search** at the top to filter your list quickly.
- Check whether each project is **Open in Tab** (click **Switch to Tab**) or **Closed** (click **Open Tab**).
- Browse **Frequently Opened Repositories** to star projects you keep coming back to.

![Bookmarks tab showing Bookmarked Repositories with Open in Tab and Closed status pills and Frequently Opened Repositories](media/bookmarks.png)

---

## Move your setup to another PC (Portable Workspaces)

Got a new laptop or setting up a second Windows PC? You can carry your CommitSource setup over in one file:

1. On your current PC, choose **File → Save Workspace…** (`Ctrl+Shift+S`).
2. Pick where to save the `.json` file and click **Save Workspace**.
3. On your new PC, choose **File → Open Workspace…** (`Ctrl+Shift+O`) and select that file.

CommitSource restores your **Git profiles**, **repository-to-profile pairings**, **bookmarks**, **frequently opened repositories**, **theme**, and **non-secret AI connection settings**. Passwords, access tokens, API keys, and local `git.exe` paths are **never** exported. You’ll simply re-enter any API key locally on the new PC.

## Get help or suggest a feature

1. [Search existing issues](https://github.com/jlgaines2006/CommitSource/issues) to see whether someone has already reported the same problem.
2. Choose **[Report a bug](https://github.com/jlgaines2006/CommitSource/issues/new?template=bug-report.yml)** if something went wrong, or **[Request a feature](https://github.com/jlgaines2006/CommitSource/issues/new?template=feature-request.yml)** if you have an idea.
3. Give your issue a short title and fill in the form. If you’re unsure of a technical detail, you can say “I’m not sure.”

**Issues are public.** Remove passwords, access tokens, private repository addresses, personal details, and confidential code from text and screenshots before posting. Please keep security vulnerabilities out of public issues.
