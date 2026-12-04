# Shared backport workflow v2

Validation, tests, bot-token handling, and backport creation belong here, not in
each product repository. The caller keeps only two event shims. This supports
`trustify-ui`, `trustify`, and other repositories using `backport <branch>` labels.

## Installation

1. Copy [the unprivileged receiver](../examples/backport/pr-closed.yaml) into the
   caller at `.github/workflows/pr-closed.yaml`.
2. Copy [the trusted consumer](../examples/backport/backport.yaml) into the caller
   at `.github/workflows/backport.yaml`.
3. Pin the consumer's reusable-workflow reference to the full reviewed commit SHA
   of `trustify-release-tools`, rather than the example's `main` ref.
4. Keep the caller's existing `TRUSTIFICATION_BOT_ID` Actions variable and
   `TRUSTIFICATION_BOT_KEY` secret. Pass only the named secret shown in the example;
   `secrets: inherit` is unnecessary. The installed app needs the existing
   permissions to push branches and create/comment on PRs. Workflow-file backports
   also require its workflow permission. This migration does not expand the app's
   installation privileges.
5. Add labels such as `backport release/0.7.z` to source PRs. Target branches must
   already exist and cannot be the source branch. Label changes do not themselves
   trigger backporting; a writer can comment `/backport` on an already-merged PR.

Merge the shared implementation first, then adopt its reviewed SHA in each caller.
Keep both draft changes under review until a controlled post-merge smoke-test plan
is agreed. The caller's new consumer must be on its default branch before GitHub
can deliver `workflow_run` events. Do not remove a project's old workflow until
both replacement shims are included, and do not leave both old and new automatic
backport paths active.

## Caller interface

All inputs are optional:

- `source_branch`: allowed source PR base branch; default `main`. Match the
  receiver's `pull_request.branches` filter to this value.
- `receiver_workflow_path`: exact caller-side receiver path; default
  `.github/workflows/pr-closed.yaml`. The consumer's `workflow_run.workflows` must
  separately match that receiver's `name`.
- `ignored_bot_user_id`: numeric ID whose `/backport` comments are ignored;
  default `0` disables this additional filter. Every other command still requires
  the author's current write/maintain/admin permission. For existing installations,
  `trustify-ui` uses `229904336` and `trustify` uses `199085543`.

For example, `trustify` can preserve its existing receiver name `backport` and
file `.github/workflows/backport.yaml`, with a separate consumer at
`.github/workflows/backport-dispatch.yaml`:

```yaml
name: Backport dispatch
on:
  workflow_run:
    workflows: [backport]
    types: [completed]
  issue_comment:
    types: [created]
permissions: {}
jobs:
  backport:
    permissions:
      actions: read
      contents: read
      pull-requests: read
    # Pin the full reviewed commit SHA before adopting.
    uses: guacsec/trustify-release-tools/.github/workflows/backport-v2.yaml@main
    with:
      source_branch: main
      receiver_workflow_path: .github/workflows/backport.yaml
      ignored_bot_user_id: 199085543
    secrets:
      TRUSTIFICATION_BOT_KEY: ${{ secrets.TRUSTIFICATION_BOT_KEY }}
```

This is an adoption example, not a rollout to `trustify`.

## Trust and versioning

The receiver has no checkout, secrets, artifacts, caches, or permissions. A
successful receiver is only a notification. The shared resolver fetches the run
and candidate PRs from GitHub, verifies merge/source/repository/SHA/time binding,
and checks current labels and target branches before the credential-bearing job.
It does not depend on fork PR association arrays or producer-supplied artifacts.

The shared request job must load its validator from the same commit as its own
workflow: it checks out `job.workflow_repository` at `job.workflow_sha`. In a
cross-repository reusable workflow, `github.*` still describes the **caller**.
The write job intentionally checks out that caller at `github.workflow_sha`.
Mixing these identities could load the wrong validator or try to use a caller
commit in the shared repository. These `job.workflow_*` properties are supported
on GitHub.com, not GitHub Enterprise Server. See [GitHub's job-context
documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#job-context).

No privileged step installs, builds, or runs cherry-picked code. Actions are
SHA-pinned; bot tokens are revoked at completion; per-PR concurrency serializes
automatic and manual attempts. The existing [legacy backport workflow](../.github/workflows/backport.yaml)
is unchanged so existing callers are not silently broken. It still depends on
the old event context and does not acquire the v2 security properties merely by
merging this addition. Projects must migrate their shims explicitly.

## Validation and rollout

Run the dependency-free regression tests with:

```sh
node --test .github/scripts/backport-request.test.cjs
```

The suite covers multiple caller repositories, configurable source branches and
receiver paths, project bot IDs, authorization, merge and run binding, target
validation, and the actual reusable-workflow glue. CI runs the same suite.
Validate workflow syntax with actionlint as well.

Actionlint v1.7.12's expression schema predates the documented GitHub.com
`job.workflow_repository` and `job.workflow_sha` properties. Until its schema
catches up, ignore only those two unknown-property diagnostics, not expression
checks generally:

```sh
actionlint -ignore '^property "workflow_(repository|sha)" is not defined in object type' \
  .github/workflows/backport-v2.yaml .github/workflows/_test-backport.yaml \
  examples/backport/pr-closed.yaml examples/backport/backport.yaml
```

Live validation still needs controlled same-repository/fork merges, supported
merge strategies, deleted-fork handling, authorized and unauthorized retries,
and bot-token push/PR creation checks. Fork approvals may delay the receiver.
If lookup is stale, missing, or ambiguous, use an authorized `/backport` retry
while investigating; do not weaken validation. See the [source research and
security assumptions](research/backport-workflow-triggers.md).
