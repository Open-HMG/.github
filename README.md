# Open-HMG/.github

Org-wide automation for Open-HMG. The project itself is [HMG-API](https://github.com/Open-HMG/HMG-API).

## Org bot

[`org-bot.yml`](.github/workflows/org-bot.yml) runs every hour as the org's own GitHub App,
`open-hmg-bot`, over every Open-HMG repo (archived ones skipped):

- **Team access:** gives the `core` team admin on any repo where it doesn't have it yet, so a new
  repo needs no manual step.
- **CODEOWNERS on release branches:** a `release/*` branch keeps the CODEOWNERS it was cut with,
  and GitHub reads code owners from a PR's base branch. When a release branch's
  `.github/CODEOWNERS` differs from the default branch's, the bot opens a PR into it (from
  `codeowners/<branch>`) that copies the default branch's file. It skips a branch that already has
  an open PR changing CODEOWNERS. A code owner of `.github/` on that branch approves it.

Run it by hand from the Actions tab (Run workflow), e.g. after creating a repo. `repo` limits a
run to one repo; `dry_run` lists the CODEOWNERS PRs it would open without opening them.

### The app

`open-hmg-bot`, owned by Open-HMG, installed on all repositories, with these permissions:

- Repository: Administration (read and write), Contents (read and write), Pull requests (read and
  write), Metadata (read)
- Organization: Members (read and write)

No webhook. This repo has its client ID as the `ORG_BOT_CLIENT_ID` variable and a private key as
the `ORG_BOT_PRIVATE_KEY` secret. The app can change access and push branches on every repo, so
this repo's `main` is protected and `core` reviews every change. It is not a bypass actor on any
ruleset: its PRs go through review like anyone's.

## Note on this repo's name

GitHub uses files at the top of an org's `.github` repo (`CONTRIBUTING.md`, `SECURITY.md`,
`profile/README.md` and the like) as defaults for every repo that has none. Don't add any here
unless that's what you want.
