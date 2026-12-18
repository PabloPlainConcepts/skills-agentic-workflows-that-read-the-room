# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates

### Pull request artifacts are in public preview (December 15, 2026)

Pull requests now have an Artifacts tab for Markdown or HTML evidence, such as
screenshots, performance reports, and code tours, tied to a specific commit.
Publish with the REST API, the `gh pr-artifact` extension, or the GitHub MCP
server (v2.3.0+).

Source: [Pull request artifacts are now in public preview](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)

### Rerun failed checks from the pull request Overview (December 17, 2026)

On the new pull request Overview page (public preview), you can re-run a failed
GitHub Actions job from the Checks list without opening its details page. You
need write access to the repository. You can also dismiss a review from its card
and give thumbs up or down on a Copilot review summary.

Source: [Rerun checks and manage reviews from pull request Overview](https://blog.github.com/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/)

### Customize GitHub Copilot in the cloud with dotfiles (December 17, 2026)

Put your personal skills, custom agents, and custom instructions in a `.copilot`
folder in your dotfiles repository, then enable **Sync your customizations to
the cloud** in your Copilot in the cloud settings. Your customizations then apply
to cloud sessions started from github.com and GitHub Mobile.

Source: [Customize GitHub Copilot in the cloud with dotfiles](https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/)

## Awesome Copilot workflows to try

The [awesome-copilot workflows folder](https://github.com/github/awesome-copilot/tree/main/workflows)
has ready-to-adapt agentic workflow examples. Two good starting points:

- **Daily Issues Report** creates a daily summary of new, closed, and stale
  issues as a GitHub issue. [Source](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md)
- **Weekly Comment Sync** finds stale code comments and README snippets, makes
  text-only fixes, and opens a draft pull request when changes are needed.
  [Source](https://github.com/github/awesome-copilot/blob/main/workflows/weekly-comment-sync.md)
