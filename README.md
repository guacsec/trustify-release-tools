# Release Tools

This project contains, or should contain, all of the configuration and automation to maintain, build, and release Trustification projects.

Check out the [config.yaml](./pkg/config/config.yaml) to see:

1. The repositories we are managing
1. The Labels we are configuring in repositories
1. The milestones we are configuring in repositories

This allows us to have a single source of truth to make sure that, as we create
enhancments, issues, and pull requests, they can be tracked properly.

You can find our reusable GitHub Workflows in [./.github/workflows](./.github/workflows).

## Reusable Actions

### [backport v2](./.github/workflows/backport-v2.yaml)

Backport merged PRs using `backport <branch>` labels, an unprivileged
`pull_request` receiver, and a trusted `workflow_run` continuation. Validation,
tests, and credential handling are centralized here; product repositories only
keep thin event shims.

See [installation, inputs, trust model, and migration](./docs/backport-v2.md),
including an adoption example for `trustify`.

### Legacy backport

The [original workflow](./.github/workflows/backport.yaml) remains unchanged
during migration. Existing callers must opt into v2 explicitly. Its old interface
is retained for compatibility, not recommended for new installations.

The legacy workflow expects the old PR/issue event context and matching
`backport <branch>` labels. Keeping it available does not fix event-policy blocks
in old callers; migrate those callers to the v2 shims described above.
