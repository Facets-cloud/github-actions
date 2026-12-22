# Facets Module CI GitHub Action

CI for a **Facets modules repository** — a repo whose Terraform IaC modules follow
the Facets layout and are managed through the [`raptor`](https://github.com/Facets-cloud/raptor-releases)
CLI (not `ftf`, not Python).

The action runs in one of three **modes**, normally derived automatically from the
triggering event:

| Event | Mode | What it does |
|-------|------|--------------|
| `pull_request` opened / synchronize / reopened | **preview** | Creates each changed output type the Control Plane does not have yet, then validates each changed module against the publish rules (a non-empty root `README.md` and the compatibility declaration, see below) and registers a **feature-branch preview** pinned to the PR head commit. Optionally upserts a PR comment. |
| `push` (to your default branch) | **publish** | Applies each changed output type, then uploads each changed module and **publishes** it (PREVIEW → PUBLISHED), declaring compatibility from the registry state — see **Compatibility declarations** below. |
| `pull_request` **closed without merge** | **cleanup** | Deletes the preview each changed module owns — **only if** the preview belongs to a commit from this PR. |
| `pull_request` **closed by merge** | **no-op** | Skipped: the concurrent `push` (publish) run re-uploads and publishes the module at the merge commit, so it owns the slot. Running cleanup here would be redundant and could race the publish. |

> This action supersedes the **deprecated** `ftf`-based
> [`module-preview-action`](../module-preview-action), which is kept only for
> existing workflows.

## Modules-repo layout

A modules repository holds two trees: the modules, and the **output types** they
exchange.

```
modules/
  <intent>/
    <flavor>/
      <version>/
        facets.yaml         # intent:, flavor:, version: (+ inputs/outputs/spec)
        main.tf
        variables.tf
        outputs.tf
outputs/
  <namespace>/
    <name>.yaml             # name: "@namespace/name", properties:, providers:
```

The action discovers a module as **any directory under `modules/` that contains a
`facets.yaml`**. `intent`, `flavor`, and `version` are read from that `facets.yaml`
and form the module reference `intent/flavor/version` used by `raptor`.

It discovers an output type as **any `.yaml`, `.yml` or `.json` file under
`outputs/`**. Each file names itself through its `name` field; the directory layout is
a convention, not a lookup key. `raptor get output-type @namespace/name -o yaml`
prints exactly this shape, so an existing type can be saved to a file, edited, and
committed.

If your trees are not at the repo root, set `path-prefix` (e.g. `infra/` when they
live at `infra/modules/...` and `infra/outputs/...`).

## Compatibility declarations

`raptor publish` refuses to publish over an already-published version without an
explicit `--backward-compatible yes`, and refuses a new contract version without
`--versionupgrade` (raptor ≥ v0.1.106). A bare publish therefore fails for every
module a repository has already shipped.

In a repo-first flow the author has already declared, in git:

| What the author did | What CI passes |
|---|---|
| Edited `modules/{intent}/{flavor}/0.2` in place | `--backward-compatible yes` |
| Added a new `modules/{intent}/{flavor}/0.3` directory | `--versionupgrade` |
| Added the first module of a type/flavor | nothing |

The action reads the published versions of that `intent/flavor` back off the
Control Plane and passes the matching flag. Version **ordering** stays raptor's
job: a "bump" that is not actually greater than every published version is
rejected there, and should be.

A pull request runs the same check before the merge: it passes the same flag to
`raptor create iac-module --dry-run --publish`. That dry run also requires a
non-empty `README.md` at the module root. So a PR fails on each rule that would
fail its publish on merge.

If the listing cannot be read, the module fails rather than publishing with a
guessed declaration — reading a failed count as "nothing is published" would send
a first-publication for a module that already has one.

## Output types

A module names its output type by reference (`@namespace/name`). The Control Plane
**refuses a module upload whose output type it does not already hold**
(`Output @ns/name not found`), so the action always applies the output types first,
in both preview and publish mode.

An output type is different from a module in one way that drives everything here: it
is **global and unversioned**. The Control Plane keys it on `name` + `namespace`
alone — there is no preview stage, no version, and a write replaces it for every
module and every environment at once. There is no slot to hold a proposed change and
nothing to roll back to.

So the two modes are not the same operation at different strengths:

| Mode | What happens to an output type |
|------|-------------------------------|
| **preview** (pull request) | `raptor create output-type -f <file> --if-absent`. A type the Control Plane has never seen is **created** — it has no consumers, so the write cannot break anything, and it is the only way a PR that adds a module *and* its new type can validate its own module. A type that already exists is **only reported**. The PR comment gives raptor's own per-file outcome (`created` vs `skipped (already exists)`) plus any compatibility findings, so a reviewer can see which definitions this PR creates and which already exist and will therefore change on merge. |
| **publish** (push) | The full apply. raptor still refuses a change that removes or retypes a field while some module produces or consumes the type, and names those modules. Run `raptor create output-type -f <file> --allow-breaking` yourself when you really mean it. |
| **cleanup** (PR closed) | Nothing. See below. |

**The action never deletes an output type.** Removing a file from `outputs/` leaves
the type in place; delete it deliberately with
`raptor module delete-output-type @namespace/name --yes`. Two reasons: a type deleted
on a PR-close would break every module that reads it with no preview slot to restore
it from, and a type has no provenance fields, so there is no ownership check like the
one the module cleanup relies on.

Set `apply-output-types: 'false'` when the output types are managed outside this
repository.

## Requirements

- **Runner:** Ubuntu (the action installs Linux amd64 `raptor`, and — for preview/publish
  — `terraform` and `trivy`, which raptor's module validation and security scan require;
  ubuntu-latest ships none of them). Versions are pinnable via the inputs below.
- **raptor version:** preview and cleanup depend on newer `raptor` capabilities:
  - **preview** uses `raptor create iac-module --feature-branch --git-ref <sha>` — the
    `--feature-branch` flag marks the preview **unpublishable**, and `--git-ref` pins it
    to the PR head commit (required, since the PR checkout is a merge commit). Both must
    be present in the `raptor` release you install.
  - **cleanup** reads module git provenance (`gitRef` / `previewGitRef`) from
    `raptor get iac-module -o json` for its ownership check, and deletes with
    `raptor delete iac-module --stage PREVIEW`, which targets **only** the preview doc
    (so a module that has both a published and a preview version never loses its live
    published doc).

  These require a `raptor` release that ships all of them (`--feature-branch`, `--git-ref`,
  row-level provenance in the list JSON, and `delete --stage`). The action installs the
  raptor release pinned in `module-ci-core.sh`; set `raptor_version` to override it. Publish works on any recent `raptor`; cleanup safely no-ops when the
  provenance fields are absent.
- **Trigger:** use `pull_request` (not `pull_request_target`). `pull_request_target`
  checks out the base ref, which would produce an empty changed-file diff and incorrect
  git provenance; the action rejects it with an explicit error.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `control_plane_url` | yes | — | Facets Control Plane URL. Pass the `CONTROL_PLANE_URL` secret. |
| `username` | yes | — | Facets username. Pass the `FACETS_USERNAME` secret. |
| `token` | yes | — | Facets API token. Pass the `FACETS_TOKEN` secret. |
| `github_token` | no | `""` | GitHub token. Enables the PR **preview comment** and, in **cleanup**, reading the PR's commit SHAs for the ownership check. When absent, those are skipped (cleanup does nothing, safely). |
| `raptor_version` | no | `""` | An exact release tag such as `v1.2.3`, or `latest`. Empty uses the pinned version (`RAPTOR_VERSION` default in `module-ci-core.sh`), so a new raptor release cannot change CI until the pin is bumped. Ignored when `raptor-download-url` is set. |
| `raptor-download-url` | no | `""` | Exact URL to download the raptor `linux-amd64` binary from, bypassing the default `Facets-cloud/raptor-releases` location. When set, `raptor_version` is ignored. An escape hatch for testing / pre-release raptor builds and enterprise mirrors. |
| `terraform-version` | no | `1.5.7` | Terraform version installed (from `releases.hashicorp.com`) for raptor's module validation. Not installed in **cleanup** mode. |
| `trivy-version` | no | `0.72.0` | Trivy version installed (from `aquasecurity/trivy` releases, no `v` prefix) for raptor's module security scan. Not installed in **cleanup** mode. |
| `all-modules` | no | `false` | When `true`, operate on **every** module under `<path-prefix>modules/` and **every** output type under `<path-prefix>outputs/`, instead of only the ones the event changed. |
| `apply-output-types` | no | `true` | Apply the output type definitions under `<path-prefix>outputs/` before touching any module. See **Output types** above. Set to `false` when they are managed outside this repository. |
| `mode` | no | `auto` | `auto` \| `preview` \| `publish` \| `cleanup`. `auto` derives the mode from the event (see the table above). Set explicitly to override. |
| `path-prefix` | no | `""` | Sub-path to the `modules/` and `outputs/` trees relative to the repo root (e.g. `infra/`). Empty means both are at the root. |
| `auto-create-intents` | no | `true` | Pass `--auto-create` to raptor, so a module whose **intent** the Control Plane has never seen registers it. Without this the upload fails `404 Intent <kind> not found`. See **Intents** below before turning it off. |

### Secrets

These three secrets are exactly what the Control Plane bootstrap provisions for a
modules repo. They are exported as the environment variables `raptor` reads directly
(its highest-priority auth — there is no non-interactive `raptor login`):

| Secret | Env var | Purpose |
|--------|---------|---------|
| `CONTROL_PLANE_URL` | `CONTROL_PLANE_URL` | Control Plane base URL |
| `FACETS_USERNAME` | `FACETS_USERNAME` | Username |
| `FACETS_TOKEN` | `FACETS_TOKEN` | API token |


## Intents

A module's `intent` (its `kind`) is a **shared** object on the Control Plane: one
intent, many flavors. `postgres` is an intent; `gcp-cloudsql` and `aws-rds` are
flavors of it. Nothing in a modules repo creates an intent implicitly, and
`raptor create resource-type-mapping` rejects one it does not know — so the first
module of a new intent fails the upload outright:

```
Error: upload failed with status 404: {"message":"Intent gcs not found","code":"404"}
```

`auto-create-intents` (default `true`) passes raptor's `--auto-create` on the two
steps that upload — preview registration and publish. It is deliberately **not**
passed to the `--dry-run` validation, which never touches the intent.

**The flag does two things, and the second one is shared state.** Besides creating
a missing intent, `--auto-create` rewrites an existing intent's metadata from the
uploading module's `intentDetails`. Because every flavor of an intent writes the
same object, two flavors that disagree will fight, and the last module published
wins:

```yaml
# modules/cloud_account/gcp_provider/1.0/facets.yaml
intentDetails: { displayName: Cloud Account, ... }

# modules/cloud_account/gcp_org_provider/1.0/facets.yaml
intentDetails: { displayName: GCP Org Cloud Account, ... }   # same intent!
```

Keep `intentDetails` identical across the flavors of one intent, and treat a
difference as a repo bug. Set `auto-create-intents: 'false'` to freeze intent
metadata instead — at the cost of failing on any intent the Control Plane has not
seen before.

## Example workflow

A single workflow wiring up all three triggers:

```yaml
name: Facets Module CI

on:
  pull_request:
    paths:
      - 'modules/**'
    types: [opened, synchronize, reopened, closed]   # closed drives cleanup
  push:
    branches: [main]
    paths:
      - 'modules/**'

permissions:
  contents: read
  pull-requests: write   # for the preview comment

jobs:
  module-ci:
    runs-on: ubuntu-latest
    steps:
      - name: Facets Module CI
        uses: Facets-cloud/github-actions/module-ci-action@v1
        with:
          control_plane_url: ${{ secrets.CONTROL_PLANE_URL }}
          username: ${{ secrets.FACETS_USERNAME }}
          token: ${{ secrets.FACETS_TOKEN }}
          github_token: ${{ secrets.GITHUB_TOKEN }}
          # raptor_version: v1.2.3   # override the pinned raptor release
          # path-prefix: infra/      # if modules live at infra/modules/...
```

If you prefer separate workflow files, split the three triggers apart and let `mode`
stay `auto`; the action derives `preview` / `publish` / `cleanup` from each event.

## Versioning

Reference this action by version, not by branch:

- **`@v1`** — the moving major alias; always points at the latest `v1.x.y` release.
  This is what the control plane's bootstrapped workflow uses and the right default.
- **`@v1.2.3`** — an exact release, if you need to pin harder.

Releases are cut by pushing a semver tag (`git tag v1.2.0 && git push origin v1.2.0`);
the repo's `release.yml` workflow then moves the major alias and publishes the GitHub
release. Breaking changes to the action's inputs or behavior get a new major
(`v2`, with a `v2` alias) — the `v1` alias never picks them up.

## Single-preview-slot semantics

Each module (`intent/flavor/version`) has exactly **one preview slot** on the Control
Plane. When a PR previews a module, the action registers the preview against the PR's
**head commit** (`--git-ref`), so the slot records which commit owns it.

- **Concurrent PRs on the same module:** last write wins. Whichever PR most recently
  ran preview owns the slot; an earlier PR's preview is overwritten.
- **Merged PRs skip cleanup.** When a PR is closed **by merging**, the concurrent `push`
  run publishes the module at the merge commit and owns the slot, so cleanup is skipped
  entirely (it would be redundant and could race the publish). Cleanup runs only for PRs
  **closed without merging** (abandoned PRs), where the preview would otherwise be orphaned.
- **Cleanup is ownership-checked.** On such a close, the action reads each module's owning
  commit from `raptor get iac-module -o json` and deletes the preview **only if** that
  commit is one of this PR's commit SHAs. If the slot was taken over by another branch,
  this PR leaves it untouched — it never deletes a preview owned by someone else.
  (Cleanup needs `github_token` to read the PR's commits; without it, cleanup is skipped.)
  Immediately before deleting, the action re-fetches the module and re-verifies the owning
  commit still matches, so a slot overwritten between the initial check and the delete is
  skipped. This narrows but does not fully eliminate the window: a **residual race**
  remains between that final re-verify and the delete call itself, so in a rare
  interleaving a preview another branch published in that instant could still be removed.

  The owning-commit field depends on the module's stage, because the Control Plane
  stores preview provenance in two different places:

  - a **brand-new, never-published** module *is* its own preview (stage `PREVIEW`) —
    its owning commit is the row's plain `gitRef`. This is the common PR case.
  - a **published** module that also has a live preview sibling (its `previewModuleId`
    is set) exposes the preview's commit as `previewGitRef` on the `PUBLISHED` row.
  - anything else has no preview slot, so cleanup skips it.

  Reading only `previewGitRef` would miss every brand-new-module preview (where it is
  null), so the ownership check consults `gitRef` or `previewGitRef` by stage.

## Behavior details

- **Which modules:** by default only the modules changed by the event (PR: `base..HEAD`;
  push: `before..after`, with an all-zeros `before` falling back to the pushed commit).
  Set `all-modules: true` to process the whole tree.
- **Validation gate (preview):** each module is first run through
  `raptor create iac-module -f <dir> --dry-run` (schema + Terraform + security checks)
  before the feature-branch registration.
- **Security scan scope:** the Trivy scan (run by raptor) covers only the module's own
  source. Raptor's validation runs `terraform init` first, which downloads remote module
  dependencies into `.terraform/`; the action sets `TRIVY_SKIP_DIRS` so findings inside
  those downloaded dependencies — code the module author never wrote — cannot fail CI.
- **Provenance:** preview passes the PR head SHA explicitly because the PR checkout is a
  merge commit; publish relies on auto-detected provenance (on a push the checked-out
  `HEAD` *is* the pushed commit). The git remote URL is auto-detected from the work tree.
- **Failure handling:** the action keeps going across modules and prints a summary of
  which passed and which failed, then **exits non-zero** if any module's validate /
  upload / publish / delete failed.
