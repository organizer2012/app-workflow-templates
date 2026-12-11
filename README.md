# Reusable application workflows

This repository provides reusable GitHub Actions workflows for maintaining app documentation and validating GitHub Pages builds.

## Calling the workflows

Call the reusable workflows from a workflow in the consumer repository. The caller owns event triggers; these workflows run only through `workflow_call`.

```yaml
jobs:
  update-docs:
    permissions:
      actions: write
      contents: write
      pull-requests: write
    uses: organizer2012/app-workflow-templates/.github/workflows/update-app-docs.yml@main
    with:
      doc_base: ${{ github.event.before }}
      doc_head: ${{ github.sha }}
      base_branch: main
      validation_workflow: validate-generated-pages.yml
    secrets:
      COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}

  validate-pages:
    permissions:
      actions: write
      contents: write
      pull-requests: write
    uses: organizer2012/app-workflow-templates/.github/workflows/validate-pages-pr.yml@main
    with:
      pr_branch: ${{ github.event.pull_request.head.ref }}
      pr_sha: ${{ github.event.pull_request.head.sha }}
      base_branch: main
```

Pin `@main` to a reviewed release tag or commit SHA when your release process provides one. The caller should pass the exact source commit range to the documentation workflow and the exact PR head branch and SHA to the Pages workflow.

### Workflow interfaces

**`.github/workflows/update-app-docs.yml`**

| Kind | Name | Required | Default | Purpose |
|---|---|---:|---|---|
| Input | `doc_base` | Yes | — | Commit before the source change |
| Input | `doc_head` | Yes | — | Commit containing the source change |
| Input | `base_branch` | No | `main` | Target branch for the documentation pull request |
| Input | `validation_workflow` | Yes | — | Consumer `workflow_dispatch` adapter that forwards the generated PR branch and SHA to validation |
| Secret | `COPILOT_GITHUB_TOKEN` | Yes | — | Token used by Copilot CLI |

This workflow compares `index.html`, updates only `README.md` and `CHANGELOG.md`, then opens a documentation pull request if there are changes.
It dispatches the named consumer workflow after opening the PR so that the caller can validate the generated PR even though `GITHUB_TOKEN`-created PRs do not trigger another workflow run.

**`.github/workflows/validate-pages-pr.yml`**

| Kind | Name | Required | Default | Purpose |
|---|---|---:|---|---|
| Input | `pr_branch` | Yes | — | Branch of the pull request |
| Input | `pr_sha` | Yes | — | Exact commit to build |
| Input | `base_branch` | No | `main` | Target branch |
| Input | `merge_rules` | No | Empty | Newline-separated `branch-prefix|allowed-file` rules; matching PRs are merged only when every changed file is allowed |
| Input | `post_merge_branch_prefix` | No | Empty | Branch prefix that should dispatch a follow-up after merging |
| Input | `post_merge_workflow` | No | Empty | Workflow file to dispatch after a matching merge |
| Input | `post_merge_base_input` | No | `base_sha` | Follow-up input name for the parent commit SHA |
| Input | `post_merge_head_input` | No | `head_sha` | Follow-up input name for the merge commit SHA |
| Secret | — | — | — | No caller secret is required; the workflow uses the caller's `GITHUB_TOKEN` |

For example, set `merge_rules` to a YAML block scalar:

```yaml
      merge_rules: |
        docs/auto-update-|README.md
        docs/auto-update-|CHANGELOG.md
        drive-import-|index.html
      post_merge_branch_prefix: drive-import-
      post_merge_workflow: update-app-docs.yml
      post_merge_base_input: doc_base
      post_merge_head_input: doc_head
```

The caller also needs a small `workflow_dispatch` adapter so the documentation workflow can start validation for its generated PR:

```yaml
on:
  workflow_dispatch:
    inputs:
      pr_branch:
        required: true
        type: string
      pr_sha:
        required: true
        type: string

jobs:
  validate-pages:
    uses: organizer2012/app-workflow-templates/.github/workflows/validate-pages-pr.yml@main
    with:
      pr_branch: ${{ inputs.pr_branch }}
      pr_sha: ${{ inputs.pr_sha }}
      base_branch: main
      merge_rules: |
        docs/auto-update-|README.md
        docs/auto-update-|CHANGELOG.md
        drive-import-|index.html
      post_merge_branch_prefix: drive-import-
      post_merge_workflow: update-documentation.yml
      post_merge_base_input: doc_base
      post_merge_head_input: doc_head
    permissions:
      actions: write
      contents: write
      pull-requests: write
```

Separately, a `pull_request_target` caller should invoke the same validation workflow for ordinary PRs, passing `${{ github.event.pull_request.head.ref }}` and `${{ github.event.pull_request.head.sha }}`. Keep the workflow-call job's permissions no higher than its needs; the reusable workflow validates/builds read-only and uses write access only for an allowed merge.

## Consumer repository configuration

- Add the `COPILOT_GITHUB_TOKEN` repository secret to the consumer repository and ensure the token can authenticate Copilot CLI.
- Grant the caller workflow the permissions needed by the requested operations: `contents: write` and `pull-requests: write` for documentation PRs; additionally `actions: write` when merging or dispatching a follow-up workflow. The reusable workflow scopes write permissions to its merge job where possible.
- For private consumer repositories, grant the consumer repository read access to this private template repository. In the template repository, use **Settings → Actions → General → Access** to allow reusable workflows to be accessed from the appropriate organization or enterprise repositories. Organization policy may also need to permit sharing private reusable workflows.
- GitHub Actions must be allowed to create and approve pull requests in the consumer repository for the documentation workflow to open PRs and for the validation workflow to merge them.

## License / Lizenz

See [LICENSE.MD](LICENSE.MD) for the license terms.
