# renovate-config

Org-level Renovate configuration inherited by every repository in the
`konflux-ci` GitHub organization.

MintMaker (Konflux's hosted Renovate) enables Renovate's `inheritConfig`
option, so it reads `org-inherited-config.json` from this repository before
processing each repository in the org. The file is applied as the
"inherited config" layer: after MintMaker's default config and before a
repository's own `renovate.json`.

## fullsend-managed workflows

The `packageRules` entry in `org-inherited-config.json` disables updates for
the workflows rendered by `fullsend repos install`. Those files are outputs
of the fleet manifest (`konflux-ci-dotfullsend`), not sources; MintMaker
ref and runner-label bumps are reverted by the next install, so they create
hybrid files and churn rather than useful updates.

Do not add a repository-wide `ignorePaths` here: `ignorePaths` is not
mergeable, so it would replace the `config:recommended` ignore list
(`vendor/`, `tests/`, `examples/`, ...) for every repository in the org.

Validation: `npx --yes --package renovate -- renovate-config-validator
org-inherited-config.json`.
