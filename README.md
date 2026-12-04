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

- **Branch cleanup** (Mondays, public repos only; `projection-ev-routing` and `projection-tbt` are
  left out, their owners tidy them):
  - turns on "delete a PR's branch when it merges";
  - deletes a branch whose commits are all on the default branch or a `release/*` branch, with no
    open PR and no change for 7 days;
  - deletes a **finished release branch**: its tip carries a `v*` release tag, all of it is on the
    default branch, and no PR is open into it. The tag stays, so the branch can be made again from
    it for a later patch. Only this bot may delete `release/*` branches (the "Finished release
    branches" ruleset in each repo that protects them);
  - never deletes unmerged work: a branch with commits that aren't merged anywhere, no open PR and
    no change for 30 days goes on the "Branches to look at" issue here, with its last committer
    tagged. The issue is rewritten each Monday and closed when the list is empty.

This repo and its Actions logs are public, so the bot never names a private repo: it shows
"(private repo)".

Run it by hand from the Actions tab (Run workflow), e.g. after creating a repo. `repo` limits a
run to one repo; `dry_run` says what it would do without changing anything; `cleanup` runs the
branch cleanup outside Mondays.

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
