---
type: Reference
title: Adopting vercel-preview-ci in a consuming repo
description: The caller workflow, the secrets and permissions it needs, the inputs and outputs, the optional per-PR preview hostname, keeping the pin current with Dependabot, and the checklist for migrating a repo off its own preview-deploy.yml and Ignored Build Step script.
tags: [vercel, preview, consuming, migration, dependabot]
---

# Adopting vercel-preview-ci in a consuming repo

## The caller

Add `.github/workflows/preview-deploy.yml`:

```yaml
name: Preview Deploy

on:
  pull_request:
    types: [opened, synchronize, reopened, edited, labeled, unlabeled]

permissions:
  contents: read
  packages: read
  pull-requests: write

jobs:
  preview:
    uses: rmartz/vercel-preview-ci/.github/workflows/vercel-preview.yml@<sha> # vX.Y.Z
    secrets: inherit
```

Replace `<sha>` with the commit of the latest
[release](https://github.com/rmartz/vercel-preview-ci/releases), and keep the
full `# vX.Y.Z` comment so Dependabot can bump it.

- **Triggers:** subscribe to all six activity types. The workflow's gate decides
  which events deploy (see [The deploy gate](gating.md)). `edited` is needed so
  retitling a PR to a functional type deploys it. Leave out
  `ready_for_review`: the gate ignores it. Use `pull_request`, not
  `pull_request_target`. The gate rejects anything else.
- **Labels:** create `preview` (forces a deploy) and `no preview` (always
  skips) in the repo.
- **Permissions:** a called workflow can only narrow the caller's grant, so the
  caller must grant all three. `pull-requests: write` posts the comment.
  `packages: read` lets the build install a GitHub Packages dependency if the
  repo's `.npmrc` scopes one; it is harmless otherwise.
- **No `concurrency:` block.** Concurrency is set per PR inside the workflow. A
  workflow-level group in the caller would let a skipped event cancel a real
  deploy.

## Secrets

`secrets: inherit` passes three repository Actions secrets:

| Secret              | Value                                                            |
| ------------------- | ---------------------------------------------------------------- |
| `VERCEL_TOKEN`      | A Vercel access token with access to the project's team.         |
| `VERCEL_ORG_ID`     | `orgId` from `.vercel/project.json` (run `vercel link` locally). |
| `VERCEL_PROJECT_ID` | `projectId` from `.vercel/project.json`.                         |

The job fails with a clear error if any of them is missing. Repos that already
ran a per-repo `preview-deploy.yml` have them set.

A run that **Dependabot** triggers (for example, its rebase of a PR labelled
`preview`) receives only Dependabot secrets and a read-only token. Such a run
fails at the secrets check unless the three secrets are also set with
`gh secret set <name> --app dependabot`. If they are set, the preview deploys,
but the comment step is skipped because the token cannot write. The URL is still
in the job summary and the `url` output. A run started by a person labelling a
Dependabot PR is an ordinary run and comments as usual. The gate skips
Dependabot PRs unless they carry `preview`, so most repos can leave the
Dependabot secrets unset.

## Inputs and output

| Input             | Default | Meaning                                                                                 |
| ----------------- | ------- | --------------------------------------------------------------------------------------- |
| `node-version`    | `26.x`  | Node.js for the build. Match the Vercel project's Node.js setting.                      |
| `vercel-version`  | `''`    | Exact Vercel CLI version. Empty uses the version pinned in this repo's `package.json`.  |
| `timeout-minutes` | `10`    | Job timeout. Raise it only after measuring the build, never just to get past a timeout. |
| `alias-domain`    | `''`    | A per-PR host to point at each new preview. See [below](#a-per-pr-preview-hostname).    |

The `node-version` default moved from `24.x` to `26.x` in a major release. A
caller whose Vercel project still runs Node.js 24 passes `node-version: 24.x`
in its `with:` block, or moves the project setting to 26.x, before moving the
pin. `vercel-staging.yml` has the same input and default.

The workflow output `url` is the preview URL (empty when the gate skipped), and
`alias-url` is `https://<alias-domain>` (empty when no alias was set). A
downstream job in the caller can use them, for example for end-to-end tests:

```yaml
e2e:
  needs: preview
  if: needs.preview.outputs.url != ''
  # ... run tests against ${{ needs.preview.outputs.url }}
```

## A per-PR preview hostname

`alias-domain` gives each PR's preview its own host under a domain you
control, built from the PR number:

```yaml
jobs:
  preview:
    uses: rmartz/vercel-preview-ci/.github/workflows/vercel-preview.yml@<sha> # vX.Y.Z
    with:
      alias-domain: pr-${{ github.event.pull_request.number }}.preview.example.com
    secrets: inherit
```

A service with a domain allowlist (OAuth redirect URIs, Firebase authorized
domains, Sentry allowed domains) can then list hosts you own instead of the
`vercel.app` parent domain, which would trust every Vercel deployment. Several
PRs can be under test at once, each on its own host. It needs no paid Preview
Deployment Suffix and works on the Hobby plan.

A stable staging host, one URL for the default branch's code, is not the
preview workflow's job. Use [`vercel-staging.yml`](staging.md) for that.

**Setup.** Add the wildcard domain `*.preview.example.com` to the Vercel project
and assign it to a placeholder branch, as the
[golden pattern checklist](golden-pattern.md#setup-checklist) describes,
including the DNS records the wildcard certificate needs. A project domain left
unassigned is a production domain: every production deploy takes it back, and
it skips preview deployment protection.

After each successful deploy the workflow runs
`vercel alias set <preview-url> <alias-domain>` with the same `--token` as the
deploy. The alias URL appears in the job summary, the `alias-url` output, and
the sticky comment. The comment leads with the alias URL and lists the raw
`*.vercel.app` URL below it as `Deployment:`. Each new push to the PR moves the
PR's host to the new preview. When the PR stops qualifying (for example, it
gets `no preview`), the host keeps pointing at that PR's last preview, the same
as the preview itself (see [The deploy gate](gating.md#which-events-deploy)).
Hosts are not cleaned up when the PR closes
([rmartz/vercel-preview-ci#4](https://github.com/rmartz/vercel-preview-ci/issues/4)).

The value must be a bare hostname once the expression is expanded, without a
scheme or path. Otherwise the job fails at its first steps, before the build.

## How the build runs

The job checks out the PR head, sets up Node.js, and sets up pnpm when the repo
has a `pnpm-lock.yaml` (the version comes from the repo's `packageManager`
field). npm repos need nothing extra. It then runs:

1. `vercel pull --environment=preview --git-branch=<head branch>`, which fetches
   the project settings and the preview environment variables, including
   branch-scoped ones.
2. `vercel build`, which runs the project's own install and build commands from
   its Vercel settings or `vercel.json`.
3. `vercel deploy --prebuilt --archive=tgz`, which uploads the build output as a
   compressed archive
   ([why](decisions.md#the-build-output-is-uploaded-as-an-archive)).

The repo's `.github/actions/setup` is **not** used. The build is whatever Vercel
would run, so the preview matches a real Vercel build.

## Keeping the pin current

The repo's `.github/dependabot.yml` needs a `github-actions` entry. That entry
bumps this workflow's `@<sha>` pin with each release. Each Vercel CLI bump in
this repo is a release, so consumers receive CLI updates through the same pin.

## Upgrading from v2

v3 replaced the `UAT ready` label gate with the title-type gate (see
[The deploy gate](gating.md)). Dependabot bumps the pin on its own, but a
caller that keeps its v2 trigger misses `opened` and `edited`: a new `feat:` PR
then deploys only on its next push, and a retitle never deploys. Nothing fails,
so make these changes with the pin bump:

1. Change the caller's trigger to
   `types: [opened, synchronize, reopened, edited, labeled, unlabeled]`,
   dropping `ready_for_review`.
2. Create the `preview` and `no preview` labels.
3. Retire `UAT ready` and `ready for UAT` from any preview tooling; they no
   longer deploy anything.

## Migrating a repo that has its own preview-deploy.yml

1. Replace the body of `.github/workflows/preview-deploy.yml` with the caller
   above, and create the `preview` and `no preview` labels.
2. Turn off Git-integration previews in `vercel.json` and delete the
   `ignoreCommand` key and the `scripts/vercel-ignore-build.*` script (plus any
   `lib/` helpers and tests used only by it). See
   [Disabling Git-integration previews](disabling-git-previews.md).
3. Remove docs and `AGENTS.md` notes that describe the old guard, such as
   "Vercel preview deploys are gated by branch prefix."
4. Leave the existing sticky comment alone. The workflow uses the same
   `<!-- vercel-preview-bot -->` marker, so it edits that comment in place.
5. Verify the change with the steps in
   [Disabling Git-integration previews](disabling-git-previews.md#verifying-it).

The three Vercel secrets need no change; a repo that ran its own
`preview-deploy.yml` already has them. Check that `.github/dependabot.yml` has a
`github-actions` entry. Without one, the new `@<sha>` pin is never bumped (see
[Keeping the pin current](#keeping-the-pin-current)).
