# workflow-scorecard

A reusable GitHub Actions workflow that runs [OpenSSF Scorecard][scorecard] for
flakeyard repositories and for projects generated from flakeyard templates. It
publishes the results of the calling repository and uploads them to its code
scanning.

## Usage

Call it from the repository's only Scorecard workflow, `scorecard.yaml`, on
pushes to the default branch, on a schedule and on dispatch:

<!-- markdownlint-disable MD013 -->

```yaml
# .github/workflows/scorecard.yaml
name: scorecard

on:
  push:
    branches: [main] # the default branch
  schedule:
    - cron: "41 3 * * 1"
  workflow_dispatch:

permissions: {}

jobs:
  scorecard:
    uses: flakeyard/workflow-scorecard/.github/workflows/scorecard.yaml@<commit> # v0.1.0
    permissions:
      actions: read # workflow runs, needed in private repositories
      contents: read # checkout and the repository through the API
      id-token: write # signs the published results
      security-events: write # uploads the results to code scanning
```

<!-- markdownlint-enable MD013 -->

Reference the workflow by full commit SHA with the version in a comment, as
above, and let Renovate update both. A tag also works, but Scorecard counts a
reusable workflow referenced by tag as an unpinned dependency, and the
repository loses points of the Pinned-Dependencies check. The calling job must
grant exactly these four permissions, and the workflow none at the top level.

The published results are shown by the badge
`https://api.scorecard.dev/projects/github.com/<owner>/<repo>/badge`, for
example in the README:

```markdown
[![OpenSSF Scorecard][scorecard-badge]][scorecard-viewer]

[scorecard-badge]:
  https://api.scorecard.dev/projects/github.com/<owner>/<repo>/badge
[scorecard-viewer]: https://scorecard.dev/viewer/?uri=github.com/<owner>/<repo>
```

## Behaviour

- **Default branch only.** The job runs when the ref of the run is the default
  branch of the repository, and for every scheduled run, which always runs on
  it; on any other ref it is skipped. The Scorecard server accepts results only
  for the default branch.
- **Steps.** The job checks out the repository without keeping credentials, runs
  [scorecard-action][scorecard-action] with `publish_results: true` and uploads
  its SARIF results to the code scanning of the repository.
- **Verification.** The results are signed with the identity of this workflow
  file. Before it accepts them, the Scorecard server fetches this file at the
  ref of the call and checks its content, not the caller's file; this file
  therefore holds only the Scorecard job and changes only within the rules of
  the server.
- **One run at a time.** A newer run of the calling workflow on the same ref
  cancels an older one. The concurrency group starts with `workflow-scorecard-`,
  so it differs from a group the caller sets.

The workflow takes no inputs and no secrets and has no outputs.

## Requirements

GitHub-hosted Ubuntu runners. Scorecard runs on public repositories; private
ones need GitHub Advanced Security and read permissions this workflow does not
grant.

## Development

Open the repository in its dev container,
[`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json), with
"Reopen in Container" in VS Code or `devcontainer up --workspace-folder .`.
`direnv` loads the development shell of [`flake.nix`](flake.nix) through
[`.envrc`](.envrc) ([FY-0012][fy-0012]): [atom-workspace][atom-workspace] joins
the tools of the atoms and `jq` and mikefarah `yq` for `tests/run.sh`, and
installs the git hooks each time the shell starts. The container runs
`devcontainer-setup` when it is created ([FY-0042][fy-0042]): it allows the
shell, fails when the shell or its git hooks are broken, and makes git record
worktrees by relative paths. Create worktrees inside the workspace with
`git worktree add .worktrees/<name>` and work in them from the same container;
git on the host must be 2.48 or newer to use them. Run `direnv allow` once in
every worktree, and run `direnv block` before you check out a branch you do not
trust, since entering the directory runs that branch's shell hook. Commit inside
the container, whose Nix store has the tools of the hooks. The checks below,
such as `nix flake check`, run in it as in CI; tools that the shell does not
have come from nixpkgs, such as `nix run nixpkgs#reuse`. Nix on the host works
as well: `direnv allow` or `nix develop` gives the same shell.

The product workflow,
[`.github/workflows/scorecard.yaml`](.github/workflows/scorecard.yaml), is also
this repository's own Scorecard workflow: its triggers `push`, `schedule` and
`workflow_dispatch` run it here, and callers reach it through `workflow_call`. A
repository runs Scorecard from exactly one workflow, so this one does not call
itself by commit.

The repository checks itself with [`test.yaml`](.github/workflows/test.yaml),
which calls [workflow-check][workflow-check] after a job that pins
[lib-actions][lib-actions]. workflow-check builds the checks of the repository's
flake: `tests/run.sh`, the static tests of the workflows (`checks.unit`), and
the checks of the atoms: [atom-nix][atom-nix] lints the Nix files with statix,
deadnix and its relative paths hook (`checks.nix`), [atom-shell][atom-shell]
lints the scripts with shellcheck (`checks.shell`),
[atom-markdown][atom-markdown] lints the Markdown files with markdownlint and
checks their links inside the repository with lychee (`checks.markdown`),
[atom-text][atom-text] checks the spelling of every file with typos and its line
endings, final newline and trailing whitespace with editorconfig-checker
(`checks.text`), [atom-data-formats][atom-data-formats] lints the YAML, JSON and
TOML files with yamllint, biome and taplo and the metadata of Renovate with
check-jsonschema (`checks.data-formats`), nixfmt, shfmt, prettier and taplo
check the formatting through treefmt (`checks.treefmt`),
[atom-workflows][atom-workflows] lints the workflows with actionlint and zizmor
(`checks.workflows`), and [atom-workspace][atom-workspace] checks that no
forbidden tool configuration files are committed
(`checks.workspace-tool-configs`, [FY-0044][fy-0044]). The tests use the harness
of `internal/testing` of lib-actions at the commit that `test.yaml` pins:
`checks.unit` fetches it, and a local run of `tests/run.sh` fetches it once into
`~/.cache/flakeyard/lib-actions`. The suites in `tests/unit/workflows` have one
file per workflow, run on `workflow.sh` of `internal/testing` and share the
helpers in `tests/lib`; `tests/unit/workflows/scorecard.sh` checks that the
product workflow meets the rules below, its triggers, its condition and its
steps.

`tests/lib/scorecard.jq` holds the rules a Scorecard workflow must meet, as
named `def`s: the rules the Scorecard server verifies before it accepts results
([`verify_workflow.go`][verify-workflow]), and those of [FY-0034][fy-0034]:
`permissions: {}` at the top level, only the Scorecard job, exactly its four
permissions and every action pinned by full commit SHA. The server also checks
that each pinned commit belongs to its action's repository; that needs the API
and is not tested here. `tests/unit/lib/scorecard.sh` runs the rules on the
workflows in `tests/fixtures/scorecard`: the valid ones break none, and each of
the others breaks exactly the rules its first line names.

The suites read the workflows with mikefarah `yq` v4, which the development
shell has, and fail without it. Before a pull request, run `nix flake check` and
`reuse lint`.

The repository releases itself with [workflow-release][workflow-release] through
[`release.yaml`](.github/workflows/release.yaml), whose release pull requests
are checked by a dispatched run of `test.yaml`. The weekly run of `test.yaml`
also checks the end of life of the nixpkgs branch that `flake.lock` follows,
through workflow-check, as [FY-0036][fy-0036] decides, checks every link of the
Markdown files and runs the audits of zizmor that need the network, with the
apps `markdown-links` and `workflows-online`. The design follows
[FY-0034][fy-0034] and [FY-0030][fy-0030].

## Bootstrap

Following [FY-0022][fy-0022], some checks of this repository are not released
yet. Until they are:

- REUSE runs locally before every pull request; an atom will provide it.

## License

[MIT](LICENSE).

[scorecard]: https://github.com/ossf/scorecard
[scorecard-action]: https://github.com/ossf/scorecard-action
[verify-workflow]:
  https://github.com/ossf/scorecard-infra/blob/main/api/app/server/verify_workflow.go
[lib-actions]: https://github.com/flakeyard/lib-actions
[atom-data-formats]: https://github.com/flakeyard/atom-data-formats
[atom-markdown]: https://github.com/flakeyard/atom-markdown
[atom-nix]: https://github.com/flakeyard/atom-nix
[atom-shell]: https://github.com/flakeyard/atom-shell
[atom-text]: https://github.com/flakeyard/atom-text
[atom-workflows]: https://github.com/flakeyard/atom-workflows
[workflow-check]: https://github.com/flakeyard/workflow-check
[workflow-release]: https://github.com/flakeyard/workflow-release
[fy-0022]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0022-bootstrap.md
[fy-0030]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0030-actions-workflows-and-release-bot.md
[fy-0034]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0034-check-every-repository-with-workflow-check.md
[fy-0036]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0036-check-the-end-of-life-of-nixpkgs-in-flake-lock.md
[atom-workspace]: https://github.com/flakeyard/atom-workspace
[fy-0012]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0012-develop-in-container.md
[fy-0042]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0042-set-up-the-dev-container-with-one-command-and-keep-worktrees-inside-it.md
[fy-0044]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0044-forbid-tool-configs-in-atom-workspace.md
