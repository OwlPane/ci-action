# Owlpane CI action

Sends CI runs, deploys, JUnit test results and coverage to Owlpane's Delivery pages (CI, Tests, Coverage, DORA). It runs the `@owlpane/cli` release that matches this tag.

```yaml
- uses: OwlPane/ci-action@v1
  with:
    ingest-key: ${{ secrets.OWLPANE_INGEST_KEY }}
    ingest-url: ${{ vars.OWLPANE_INGEST_URL }}
    run: npm test
    junit: reports/junit.xml
    coverage: coverage/lcov.info
```

| Input | Required | Default | What it does |
|-------|----------|---------|--------------|
| `ingest-key` | no | | Project ingest key (`owl_ing_…`). Store it as a secret. Leave it out for keyless mode. |
| `project-id` | no | | Keyless mode: the project to send to when more than one project trusts this workflow. |
| `ingest-url` | yes | | Your workspace's OTLP ingest endpoint, shown on every Delivery setup card in the console. |
| `pipeline` | no | workflow name | Pipeline name on the CI page. |
| `run` | no | | Command to time and report as one pipeline run. Its exit code becomes the step's exit code. |
| `deploy-environment` | no | | Marks the run as a deploy to this environment (deploy frequency, lead time, change failure rate). |
| `junit` | no | | JUnit XML file to import after the run (Tests page). |
| `coverage` | no | | Coverage report to import after the run (Coverage page). |
| `coverage-format` | no | `lcov` | `lcov`, `cobertura` or `json-summary`. |
| `cli-version` | no | this release | `@owlpane/cli` version to run. |

## Keyless mode (no stored key)

Trust the repository under **Projects & keys → Trusted CI** in the console, then let the job request an OIDC token:

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - uses: OwlPane/ci-action@v1
    with:
      ingest-url: ${{ vars.OWLPANE_INGEST_URL }}
      run: npm test
```

The CLI requests a token for audience `owlpane`, trades it for an ingest key that lasts at most one hour, and uses that key for the rest of the step. A stored `ingest-key` still wins when both are present.

Check your setup from any shell with `npx @owlpane/cli ci doctor`.

`v1` follows the latest release with the same inputs. Pin a full tag (for example `v0.1.11`) or a commit SHA to stay on one release.

This repository is generated from the Owlpane SDK on each release; open issues and changes there.
