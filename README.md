# Saer check: a design system linter for pull requests

Fails a pull request only when it brings in a new design token or accessibility problem. Problems that were already there never fail it. Free, with no account and no secret.

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 2
- uses: Sammii-HK/saer-action@v1.0.0
```

[`examples/saer.yml`](examples/saer.yml) is a complete workflow, ready to copy. Saer itself is at [Sammii-HK/saer-cli](https://github.com/Sammii-HK/saer-cli) and [saer.app](https://saer.app).

You get:

- an annotation on each line with a new problem, with the fix;
- a job summary with the same list, the code and what to do next;
- the full HTML report, kept with the run;
- one comment on the pull request, if you ask for it.

## What it runs on

`ubuntu-latest`, or any Linux runner on x64 or arm64 with glibc 2.28 or newer. A macOS runner on Apple silicon, such as `macos-15`, works too. On Alpine, Windows or an Intel Mac the job stops with exit code 2 and says so.

GitHub's standard runners are free for public repositories. For a private one, GitHub counts each macOS minute as ten, so use Linux there.

## Without the Action

This one line does the same check, with the same annotations and summary. The Action adds the report, the comment, the outputs and a kept download.

```yaml
- run: npx --yes saer-cli@latest check
```

`npx saer-cli@latest init --github` writes that workflow for you, and a baseline of what is there today.

## One comment, kept up to date

Set `comment: 'true'` and give the job `pull-requests: write`. There is one comment for each project folder, changed in place on every push. A pull request that never had a problem gets none.

A pull request from a fork never gets a comment, because its token can only read. Its annotations and summary work as usual. Do not use `pull_request_target` to get round that: it would run a stranger's code with your token.

## Inputs

| Input | What it does | Default |
| :-- | :-- | :-- |
| `path` | The project folder | `.` |
| `base` | What to compare with | The commit the pull request is merged into |
| `baseline` | The baseline file | `saer.check-baseline.json`, when there is one |
| `config` | A settings file | `saer.config.json`, when there is one |
| `fail-on` | `high`, `medium`, `low` or `never` | `medium` |
| `comment` | Keep one comment up to date | `false` |
| `report` | Keep the full HTML report with the run | `true` |
| `version` | The version of saer-cli | `latest` |
| `saer-path` | Use a saer command that is already on the runner | |
| `github-token` | The token for the comment | The job's own |

## Outputs

| Output | What it holds |
| :-- | :-- |
| `status` | `passed`, `failed` or `could_not_run` |
| `exit-code` | `0`, `1` or `2`, in the same order |
| `new-problems` | How many new problems fail the check |
| `sarif` | The path of a SARIF file, for code scanning |

A check that could not run fails the job and says so. It is never shown as a pass.

## What leaves the runner

Nothing is sent to Saer. The check downloads `saer-cli` from npm and reads your code on the runner. The summary, the report and the comment go to your own repository on GitHub, and they quote the lines with problems.

## Which version to use

Use an exact tag, `v1.0.0`, or a full commit SHA, which is stricter still. Dependabot can offer you new versions.

## The same Action in the main repository

`Sammii-HK/saer-cli/action@action-v1.0.0` is this Action at its first address, and it keeps working. The Team check, which needs an account and a runner key, is [`Sammii-HK/saer-cli/action/team`](https://github.com/Sammii-HK/saer-cli/tree/main/action/team).

## Licence

MIT. See [LICENSE](LICENSE).
