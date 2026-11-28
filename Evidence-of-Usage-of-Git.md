# 10. Evidence of Usage of Git

All source code and documents are kept in one Git repository on GitHub: [naziha50/apartment-management](https://github.com/naziha50/apartment-management).

## 10.1 How we used Git

- **One branch per team member.** `naziha` (maintenance and notifications), `sarwar` (billing, dashboard, reliability, tooling) and `tammi` (residents, apartments, occupancy and announcements). Nobody commits straight to `main`.
- **Pull requests into `main`.** Finished work is merged through a pull request, so the changes are reviewed on GitHub before they reach `main` (for example PR #30 for maintenance, PRs #31 to #35, #37 and #38 for billing, the dashboard, tooling, tests and login, and PR #36 for residents, apartments and announcements).
- **Keeping branches up to date.** Before opening a pull request, the member merges the latest `main` into their branch and fixes any conflicts locally.
- **Clear commit messages** that say what changed and which requirements it covers, for example "Bill all apartments (FR-09), edit charges (FR-10), hide empty form errors".
- **Database changes as numbered migrations** (`db/migrations/001_...` to `021_...`), so `git pull` and `npm run db:migrate` bring every database to the same state.
- **Secrets stay out of Git.** `.env` (database password), `node_modules/`, backups and the generated `docs/` folder are listed in `.gitignore`.

## 10.2 Branches

![Branches on GitHub](images/git-02-github-branches.png)

## 10.3 Commit history and version graph

![Local branches and commit graph](images/git-01-branches-log.png)

The graph shows each member's branch, the merges of `main` into the branches, and the pull request merges back into `main`.

![Commits on GitHub](images/git-03-github-commits.png)

## 10.4 Pull requests

![Closed pull requests](images/git-04-github-pull-requests.png)

![Changes in pull request #34](images/git-05-github-pr-34.png)

The "Files changed" view of a pull request shows every added and removed line, which is where changes are reviewed before merging.
