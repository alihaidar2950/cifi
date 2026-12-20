# CIFI: CI Failure Intelligence

A GitHub Action that explains a failed CI run. When a step fails, it reads the log, the source files the log
mentions and the git diff, asks a language model what went wrong, and posts the answer as a pull request comment.

It runs inside your workflow. There is no server to set up, and it uses the workflow's own `GITHUB_TOKEN`.

## Quick start

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      models: read        # required for the GitHub Models API

    steps:
      - uses: actions/checkout@v4

      - name: Run tests
        run: pytest tests/ -v 2>&1 | tee $GITHUB_WORKSPACE/cifi-test.log; exit ${PIPESTATUS[0]}

      - name: Analyze failure with CIFI
        if: failure()
        uses: alihaidar2950/cifi@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          log-file: cifi-test.log   # relative path inside the workspace
```

CIFI runs in a Docker container, so the log file has to be inside the workspace.

**See it work:** [a failing pull request in cifi-demo](https://github.com/alihaidar2950/cifi-demo/pull/1), with
the comment CIFI posted.

## How it works

```mermaid
flowchart LR
    logs["CI log, source files, git diff"] --> pre["Preprocess:\nstrip noise, find the error"]
    pre --> llm["GitHub Models API"]
    llm --> check["Validate against\na fixed schema"]
    check -->|valid| out["PR comment and\nstep outputs"]
    check -->|invalid| retry["Retry, up to 3 tries"]
    retry --> llm
```

Every answer has to match a [Pydantic schema](cifi/schemas.py) before it is posted. If the model returns
anything else, CIFI tries again, and after three failed tries it reports an error instead of guessing.

## Inputs and outputs

| Input | Required | Default |
|---|---|---|
| `github-token` | Yes | |
| `log-file` | No | Fetches the run's logs from GitHub, which only works reliably from a separate job |
| `model` | No | `openai/gpt-4o-mini` |

| Output | Values |
|---|---|
| `failure-type` | `test_failure`, `build_error`, `infra_error`, `config_error`, `timeout`, `unknown` |
| `confidence` | `high`, `medium`, `low` |
| `root-cause` | One-line summary |

## What it does not do yet

- **Its accuracy has not been measured.** There is no labelled set of failures to score it against, so treat each
  answer as a lead to check. `confidence` is the model's own rating.
- **GitHub Models is the only provider.** The [provider interface](cifi/llm/base.py) is there for others, but none
  are written.
- **It keeps no history.** Each failure is analyzed on its own.

Some files in `docs/` describe a larger design, with more providers and a backend that tracks repeat failures.
That part was planned and not built.

## Development

```bash
pip install -e ".[dev]"
pytest tests/unit
```

| Path | Contents |
|---|---|
| `cifi/` | Log ingestion, preprocessing, prompt, model call and schemas |
| `action/` | The GitHub Action entrypoint and Dockerfile |
| `tests/` | Unit tests, plus integration tests that call the real API |
| `docs/` | Design documents |

## License

[MIT](LICENSE)
