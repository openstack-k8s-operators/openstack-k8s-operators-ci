# Branching Procedures

This document describes how to use the "Create Feature Branches in Repos v1"
workflow for the different branching scenarios in the openstack-k8s-operators org.

Workflow location: `.github/workflows/create-release-branch-v1.yml`

## Branch model

```
main ──────────────────────────────────────────► (RHOSO 19)
  │
  ├── 19.0 (cut from main when ready)
  ├── 19.1 (cut from main when ready)
  │
  └── 18-stable ◄── features + bugs for RHOSO 18
        ├── 18.0-fr6 (bugs for MRs)
        ├── 18.0-fr7 (cut from 18-stable when ready)
        └── ...
```


## Scenarios

### Scenario 1: Create stable branch (one-time per major version)

Creates `18-stable` from `main` and bumps main to the next major version.
This is done once when development shifts to the next major version.

**Workflow inputs:**

| Input | Value | Notes |
|---|---|---|
| SOURCE_BRANCH | `main` | Default, branch from main |
| BRANCH_NAME | `18-stable` | The new stable branch name |
| NEW_VERSION | `19.0` | main becomes 19.0.0 (RHOSO 19) |
| FORCE_BUMP_BRANCHES | `["main", "18-stable", "18.0-fr6"]` | All active branches |
| DRY_RUN | `true` (first), then `false` | Always dry-run first |
| CREATE_RELEASE_BRANCHES | `true` | |
| UPDATE_OPENSTACK_OPERATOR | `true` | Bumps version on main |
| UPDATE_CI_WORKFLOWS | `true` | Updates force-bump matrix |
| UPDATE_S2I_CONTAINERS | `true` | Creates release branch in s2i-openstack-containers |
| RETAG_RABBITMQ_OPERATOR | `false` | Not needed for stable branch |

**What the workflow does:**
1. Creates `18-stable` branch from `main` in all repos listed in `feature_branch_repos.yaml`
2. Updates `BRANCH` variable in Makefile on `18-stable` to `18-stable`
3. Updates `default_images.yaml` on `18-stable` (openstack-operator only)
4. Updates `renovate.json` on `18-stable` to extend `18-stable.json5` instead of `default.json5`
5. Creates a PR on `main` in openstack-operator bumping `VERSION` to `19.0.0`
6. Creates a PR in openstack-k8s-operators-ci updating force-bump-branches matrix
7. Creates `18-stable` branch from `main` in [`s2i-openstack-containers`](https://github.com/openstack-k8s-operators/s2i-openstack-containers)
8. Creates a PR in s2i-openstack-containers extending update-sources workflow matrix with `18-stable`

**Manual prerequisite:**
- Create `18-stable.json5` in the `renovate-config` repo before running the workflow. Copy from `default.json5` and adjust dependency bounds for the RHOSO 18 OCP target.

**Post-workflow step:**
- Run the "Update Renovate baseBranchPatterns" workflow to add the new stable
  branch to `baseBranchPatterns` in `renovate.json` on `main` across all repos.
  Example input: `main,18-stable`. This ensures Renovate discovers and creates
  PRs for the new branch.

See [Checklist](#checklist) and [Post-branching tasks](#post-branching-tasks-fr-branches).

### Scenario 2: Create feature branch for RHOSO 19 (from main)

Creates a new RHOSO 19 feature release branch from `main`. This is the
current model — same as what we did for FR6 and earlier.

**Workflow inputs:**

| Input | Value | Notes |
|---|---|---|
| SOURCE_BRANCH | `main` | Default, branch from main |
| BRANCH_NAME | `19.0` | The new FR branch name |
| NEW_VERSION | `19.1` | main becomes 19.1.0 |
| FORCE_BUMP_BRANCHES | `["main", "19.0", "18-stable", "18.0-fr6"]` | Add new branch, keep all active |
| DRY_RUN | `true` (first), then `false` | |
| CREATE_RELEASE_BRANCHES | `true` | |
| UPDATE_OPENSTACK_OPERATOR | `true` | |
| UPDATE_CI_WORKFLOWS | `true` | |
| UPDATE_S2I_CONTAINERS | `false` | |
| RETAG_RABBITMQ_OPERATOR | `true` | |

**What the workflow does:**
1. Creates `19.0` branch from `main` in all repos
2. Updates `BRANCH` variable on `19.0`
3. Creates PR bumping main to `19.1.0`
4. Updates force-bump-branches matrix
5. Retags rabbitmq-cluster-operator index

See [Checklist](#checklist) and [Post-branching tasks](#post-branching-tasks-fr-branches).

### Scenario 3: Create feature branch for RHOSO 18 (from 18-stable)

Creates a new RHOSO 18 feature release branch from `18-stable`.

**Workflow inputs:**

| Input | Value | Notes |
|---|---|---|
| SOURCE_BRANCH | `18-stable` | Branch to create from |
| BRANCH_NAME | `18.0-fr7` | The new FR branch name |
| NEW_VERSION | `0.8` | 18-stable becomes 0.8.0 |
| FORCE_BUMP_BRANCHES | `["main", "18-stable", "18.0-fr7"]` | All active branches — replaces the previous list (drop fr6 if no longer active, include active 19.x branches if any) |
| DRY_RUN | `true` (first), then `false` | |
| CREATE_RELEASE_BRANCHES | `true` | |
| UPDATE_OPENSTACK_OPERATOR | `true` | Version bump PR targets 18-stable |
| UPDATE_CI_WORKFLOWS | `true` | |
| UPDATE_S2I_CONTAINERS | `false` | |
| RETAG_RABBITMQ_OPERATOR | `true` | |

**What the workflow does:**
1. Creates `18.0-fr7` branch from `18-stable` in all repos
2. Updates `BRANCH` variable in Makefile on `18.0-fr7`
3. Creates a PR on `18-stable` in openstack-operator bumping `VERSION` to `0.8.0`
4. Updates force-bump-branches matrix

**Manual follow-up steps:**
- Verify CRD gate is active on the new FR branch

See [Checklist](#checklist) and [Post-branching tasks](#post-branching-tasks-fr-branches).

## Version numbering

Starting with RHOSO 19, the version aligns with the branch name.
RHOSO 18 keeps the legacy 0.x.0 numbering.

| Branch | VERSION | Example |
|---|---|---|
| main (RHOSO 19) | 19.x.0 | 19.0.0, 19.1.0, 19.2.0 |
| 19.N | inherited from main at branch time | 19.0.0, 19.1.0 |
| 18-stable | 0.x.0 (legacy) | 0.7.0, 0.8.0, 0.9.0 |
| 18.0-frN | inherited from 18-stable at branch time | |

## Removing old FR branches from force-bump

When an FR branch is no longer active (no more MRs planned), remove it from
the `FORCE_BUMP_BRANCHES` list in the next workflow run. The branch itself
stays in the repos for history.

## Checklist

Before running the workflow:
- [ ] Dry-run first (`DRY_RUN: true`)
- [ ] Verify `feature_branch_repos.yaml` is up to date
- [ ] Confirm version numbering with the team
- [ ] Check that `FORCE_BUMP_BRANCHES` includes all active branches
- [ ] For stable branches: create `<branch-name>.json5` in the `renovate-config` repo (copy from `default.json5`, adjust dependency bounds)

After running the workflow:
- [ ] Merge the openstack-operator version bump PR
- [ ] Merge the openstack-k8s-operators-ci force-bump PR
- [ ] Run a test force-bump to verify the new branch is included

## Post-branching tasks (feature branches)

These branch-specific tasks also apply to beta feature branches unless the
release team explicitly excludes a task. For repos that have a `19.0-beta`
branch, use the same Prow job subset configured for `18-stable`.

### Prow CI jobs (openshift/release)

Prow job configs need to be updated for the new feature branch — jobs expect the
branch to be part of the job config file name.

Use the copy helper to create the openshift/release PR. Its template-branch
argument selects only the Prow job definitions to copy; it does not describe
branch ancestry or an upgrade path. Exclude repos that do not have the target
branch. For `19.0-beta`, `architecture` and `repo-setup` have no such branch,
so exclude them while preserving the `18-stable` configs:
```bash
./add_prow_jobs_feature_branch.sh --template-branch 18-stable --target-branch 19.0-beta \
  --exclude-repo architecture --exclude-repo repo-setup
```
The existing `switch_prow_jobs_fr_branch.sh` helper is for replacing one FR
branch with another and should not be used when both branches remain active.

### Zuul

Add the new branch to the Zuul default branches config.
Example: https://gitlab.com/softwarefactory-project/config/-/merge_requests/118

Also if the branch was created in s2i-opentack-containers as well, enable CI for such branch.
Example: https://review.rdoproject.org/r/c/config/+/59111/4/zuul.d/projects.yaml

Ping eod-pcinfra in #rhos-prodchain-discuss on slack for a review and get it merged.

### Validate container images

Verify that the following images exist in quay with the new branch tag
(e.g. `19.0-beta-latest`):
- https://quay.io/repository/openstack-k8s-operators/openstack-baremetal-operator-agent?tab=tags
- https://quay.io/repository/openstack-k8s-operators/openstack-ansibleee-runner?tab=tags
- https://quay.io/repository/openstack-k8s-operators/openstack-must-gather?tab=tags
- https://quay.io/repository/openstack-k8s-operators/mysqld_exporter?tab=tags
- https://quay.io/repository/openstack-k8s-operators/sg-core?tab=tags
- https://quay.io/repository/openstack-k8s-operators/prometheus-podman-exporter?tab=tags

If images are missing, trigger the build workflow on the new branch.

Verify that `config/operator/default_images.yaml` in openstack-operator on the
new branch references all of the above images with the new branch tag:

```bash
BRANCH=18.0-fr7
gh api "repos/openstack-k8s-operators/openstack-operator/contents/config/operator/default_images.yaml?ref=${BRANCH}" \
  --jq .content | base64 -d | grep -o 'quay.io/openstack-k8s-operators/[^ ]*'
```

All of the images listed above must end in `:${BRANCH}-latest`
(`openstack-network-exporter` stays on `:current-podified`). If not, open a PR
on the new branch to fix it.

### Integrity pipeline

For upgradeable feature-release branches, update the integrity pipeline to pull
data-plane-adoption repo content from the new branch (ci-framework-jobs repo on
internal GitLab). Skip this task for beta branches that users cannot upgrade
to or from, such as `19.0-beta`.

### Image build status page

Run the `Update image build status page` workflow in openstack-k8s-operators-ci
with a comma-separated list of all active branches.
The workflow regenerates `docs/image-build-status.md` with per-branch build
badges for all operators and creates a PR if changes are detected. For the
current branch set, use `main,18-stable,18.0-fr7,19.0-beta`.

### Dependency PR dashboard

Update the per-branch tables in `docs/dependency-pr-dashboard.md` to add the new
FR branch and remove FR branches that are no longer active. This keeps the
force-bump and Renovate PR links aligned with the active branches. Example:
[PR #223](https://github.com/openstack-k8s-operators/openstack-k8s-operators-ci/pull/223).
