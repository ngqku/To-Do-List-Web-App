# To-Do-List-Web-App
A collaborative to-do web app built as a warmup for the ATF Challenge. Users can securely create accounts, manage personal tasks, and track daily productivity. This project also tests our team's workflow—from local development and collaboration to live deployment

**Team Name:**\
**Live site:**

# Members
|Name | Github Username|
| --- | --- |
|Ian Ngaku|ngqku|
|Farid mutyaba|faridmutyaba2020-hash|
|Khamisi Hassan |Khamis613|


# Contribution Workflow

Follow these steps to contribute to this repository and safely deploy changes to the live site.

1. **Clone the repository:** Run `git clone <repository-url>` to download the project to your local machine.
2. **Create a feature branch:** Always work on a new branch named after your task (e.g., `git checkout -b task-c-taskname`).
3. **Develop locally:** Make your code changes and commit them clearly as you go.
4. **Test thoroughly before pushing:**click through the application. If your task requires it, test the page with JavaScript both enabled and disabled.
5. **Push your feature branch:** Once your work is tested and committed, push your branch to GitHub (`git push -u origin <branch-name>`). *Do not push directly to `main`.*
6. **Open a Pull Request (PR):** Create a PR on GitHub targeting the `main` branch and summarize the changes you made.
7. **Get a code review:** Wait for at least one teammate to review and approve your PR.
8. **Automatic deployment:** Every merge into `main` automatically deploys the site to InfinityFree via GitHub Actions—provided the PR has an approving review on its final commit from someone other than the author.

---

# Repository Rules

1. **No review, no merge:** Every pr must receive at least one review and approval before it can be merged into `main`.
2. **Never push directly to `main`:** All changes must go through a feature branch and a Pull Request.
3. **Designated reviewers:** Anyone on the team can review a PR, though the repository admin will handle the majority of reviews.
4. **No self-reviews:** You cannot approve your own Pull Request.`@faridmutyaba2020-hash` and `@Khamis613` are assigned to handle reviews and approvals from the repo admin `@ngqku`.
5. **Leave review comments:** After reviewing a PR, always leave a brief comment confirming your feedback or approval.
6. **No secrets in the repository:** FTP credentials and sensitive keys are stored securely in GitHub Repository Secrets. Never hardcode passwords in files or share them in chat.
7. **No manual uploads:** Do not upload files to the server manually. Only the automated GitHub Actions pipeline is permitted to update the live site.
8. **Review within 24 hours:** If you are assigned a review, prioritize completing it quickly—a pending review blocks your teammate's progress.
9. **Communicate blockers early:** If you get stuck or fall behind schedule, reach out in the group chat right away so the team can help.





