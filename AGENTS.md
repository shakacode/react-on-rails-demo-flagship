# AGENTS.md

## Shaka configuration

Before acting on this repository's Shaka settings:

- Confirm the repository with `gh repo view --json owner,visibility,defaultBranchRef`. Where
  GitHub refuses GraphQL, use the trusted installed `shaka repo view OWNER/REPO` instead.
- Resolve the default branch to its current commit, `SHA`. Load and validate the
  settings with the trusted installed `shaka seam check --root . --ref SHA` command.
  Without `--ref`, the command grants no policy or merge authority.
- Run the fixed command paths it reports from the candidate checkout. Inspect any
  candidate change to those commands before running them, and never rebuild their
  behavior from prose.
- `shaka seam check --root . --local` checks the checkout's syntax only and grants
  no policy.

`AGENTS.md` keeps the boundaries only a person can set.

## React on Rails guidance

For React on Rails setup, rendering, RSC, or upgrade work, locate the installed,
version-matched guide with `bundle show react_on_rails` and read
`docs/agent/README.md` under that gem directory. Follow its pointers to the
relevant packaged skills; keep this repository's workflow seam and hosted
validation requirements in force. Repository and user instructions take
precedence over packaged guidance.

This demo uses React on Rails Pro. Evaluation and non-production use may run
without a license token; production use requires an appropriate paid or
Complimentary OSS license. See the licensing terms linked from `README.md`.

## Hosted upgrade validation

Before merging dependency or rendering upgrades, open the hosted PR review app
and exercise streaming, hydration, persisted mutations, validation feedback, and
CSRF rejection. Record its URL, exact deployed PR head, results, and screenshot on
the PR. Require `hosted-review / Hosted review app` on that head. Missing deployment
identity, unhealthy rollout, or failed browser behavior blocks Auto merge.
After merge, verify staging serves the merge revision at `/__deployment` and
passes the hosted checks before reporting the upgrade delivered.
