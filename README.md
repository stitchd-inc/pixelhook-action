# Pixelhook GitHub Action

Capture your website in CI with [Pixelhook](https://pixelhook.dev). The action can:

- take screenshots, PDFs, videos, Markdown and other formats of one or more pages, on several devices;
- run a saved Capture Flow.

The action saves the files in a folder and uploads the folder as a workflow artifact. It also writes a results table to the job summary. If you turn on the pull request comment, it posts the same table on the pull request.

## Before you start

1. Create an API key in the Pixelhook dashboard.
2. In your repository, go to **Settings > Secrets and variables > Actions** and add the key as a secret named `PIXELHOOK_API_KEY`.
3. Always pass the key as `${{ secrets.PIXELHOOK_API_KEY }}`. Never write the key in the workflow file. The action masks the key in the logs.

Captures use Pixelhook credits. Artifacts use GitHub storage.

## Examples

### Screenshots of each successful deployment

When the event is `deployment_status`, the action captures the deployment URL (`environment_url`, or `target_url` if there is no `environment_url`). You do not need to set `urls`.

```yaml
name: Deployment screenshots
on:
  deployment_status:

permissions:
  contents: read

jobs:
  screenshots:
    if: github.event.deployment_status.state == 'success'
    runs-on: ubuntu-latest
    steps:
      - uses: stitchd-inc/pixelhook-action@v2
        with:
          api-key: ${{ secrets.PIXELHOOK_API_KEY }}
          device-profiles: |
            desktop
            iphone_15_pro
          formats: png,pdf
```

### Screenshots on pull requests, with a comment

The action posts one comment on the pull request and updates the same comment on each new push. The comment has a table of the pages, devices, status and credits, with links to the workflow run and the artifact. It does not include images.

```yaml
name: Preview screenshots
on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  screenshots:
    # Pull requests from forks get no secrets and a read-only token.
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    steps:
      - uses: stitchd-inc/pixelhook-action@v2
        with:
          api-key: ${{ secrets.PIXELHOOK_API_KEY }}
          urls: |
            https://staging.example.com/
            https://staging.example.com/pricing
          device-profiles: desktop, pixel_8
          comment-on-pr: true
          fail-on-error: false
```

Do not change the trigger to `pull_request_target`. With that trigger, workflows from forks can get your secrets.

### A Capture Flow on a schedule

```yaml
name: Nightly checkout flow
on:
  schedule:
    - cron: "17 3 * * *"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  flow:
    runs-on: ubuntu-latest
    steps:
      - id: flow
        uses: stitchd-inc/pixelhook-action@v2
        with:
          api-key: ${{ secrets.PIXELHOOK_API_KEY }}
          mode: flow
          flow-id: flow_123
          timeout-seconds: 900
          artifact-name: checkout-flow
      - env:
          RUN_ID: ${{ steps.flow.outputs.run-id }}
          RUN_STATUS: ${{ steps.flow.outputs.run-status }}
        run: echo "Run $RUN_ID finished with status $RUN_STATUS"
```

The step fails when the run does not complete. The artifact has the run's files and `flow-run-<run id>.json`.

### Audit a page

```yaml
- uses: stitchd-inc/pixelhook-action@v2
  with:
    api-key: ${{ secrets.PIXELHOOK_API_KEY }}
    urls: https://staging.example.com/
    formats: png, audit
```

The `audit` format adds 1 credit. The report, with the performance, accessibility, SEO and security scores (0 to 100) and the findings, is saved as `<host>-<path>-<device>.audit.json`.

### Bot-protected pages and other countries

```yaml
- uses: stitchd-inc/pixelhook-action@v2
  with:
    api-key: ${{ secrets.PIXELHOOK_API_KEY }}
    urls: https://www.example.com/
    capture-options: '{"stealth":"auto","proxyMode":"always","proxyCountry":"de"}'
```

- `stealth` acts like a person when a page shows a bot challenge: `off` (default), `auto` or `always`. Paid plans only. It adds 1 credit to each capture that used it.
- `proxyMode: "always"` sends the capture through Pixelhook's managed residential proxy, so the page loads as it does for visitors in `proxyCountry` (default `us`). Pro plan and up. It adds 5 credits for the first 5 MB through the proxy, then 2 credits for each further started MB.

You can use either option alone. For the country list and the full pricing, read the [capture options](https://pixelhook.dev/docs).

### Use the outputs

```yaml
- id: shots
  uses: stitchd-inc/pixelhook-action@v2
  with:
    api-key: ${{ secrets.PIXELHOOK_API_KEY }}
    urls: https://www.example.com/
    upload-artifact: false
- env:
    CREDITS: ${{ steps.shots.outputs.credits-charged }}
    RESULTS: ${{ steps.shots.outputs.results }}
    OUTPUT_DIR: ${{ steps.shots.outputs.output-dir }}
  run: |
    echo "Credits: $CREDITS"
    echo "$RESULTS" | jq -r '.[] | "\(.url) \(.device) \(.status)"'
    ls "$OUTPUT_DIR"
```

Pass the outputs through `env`, as shown. Do not write `${{ steps.shots.outputs.results }}` in a `run` script: it contains the page URLs, and a URL can contain characters that the shell runs as commands.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `api-key` | (required) | Pixelhook API key. Pass `${{ secrets.PIXELHOOK_API_KEY }}`. |
| `base-url` | `https://pixelhook.dev` | Pixelhook API base URL. Must use `https`, except on `localhost`. |
| `mode` | `capture` | `capture` or `flow`. |
| `urls` | | Capture mode. Pages to capture, separated by newlines or commas. A comma inside a URL is kept: only a comma before the next `http://` or `https://` separates. On `deployment_status`, the deployment URL is used when this is empty. |
| `formats` | `png`, or the preset's | Capture mode. `png`, `jpeg`, `avif`, `webp`, `tiff`, `gif`, `pdf`, `video`, `html`, `mhtml`, `markdown`, `text`, `metadata`, `elements`, `json`, `audit`, `accessibility` (WCAG 2.2 A and AA problems, 1 extra credit; an API key made before this format existed does not allow it). At most one image format. |
| `device-profiles` | `desktop`, or the preset's | Capture mode. `desktop`, `desktop_1440p`, `desktop_4k`, `laptop`, `ipad_pro`, `iphone_15_pro`, `pixel_8`. The action makes one capture for each URL and each device. |
| `full-page` | `true`, or the preset's | Capture mode. Capture the full scrollable page. |
| `wait-for-selector` | | Capture mode. CSS selector to wait for before the capture. |
| `capture-options` | | Capture mode. JSON object of other [capture options](https://pixelhook.dev/docs), added to each request, for example `{"blockAdsAndBanners":true,"failOn5xx":true}`. To redact text with your own pattern, use `{"redaction":{"customRegex":"ORD-[0-9]{6}","failOnError":true}}`: with `failOnError`, a capture fails with `REDACTION_FAILED`, free of charge, when the pattern cannot be applied. Its values win over `full-page`, `wait-for-selector` and `preset`. It cannot set `url`, `html`, `formats`, `deviceProfile`, `webhookUrl` or `byosUploadUrl`. |
| `preset` | | Capture mode. Capture preset id or name. Inputs that you set win over the preset. |
| `flow-id` | | Flow mode. The Capture Flow to run. |
| `output-dir` | `pixelhook-captures` | Folder for the files. |
| `upload-artifact` | `true` | Upload `output-dir` as a workflow artifact. |
| `artifact-name` | `pixelhook-captures` | Artifact name. In a matrix, give each job its own name. Also identifies the pull request comment, so two jobs with different names post two comments. |
| `fail-on-error` | `true` | `true`: the step fails when a Pixelhook job fails, and no new captures start after the first failure. `false`: the action reports failures as warnings and runs all captures. |
| `timeout-seconds` | `300` | How long to wait for each capture or flow run. |
| `comment-on-pr` | `false` | On `pull_request` events, post or update one comment. Needs `permissions: pull-requests: write`. If the comment cannot be written, the action logs a warning and does not fail. |
| `github-token` | `${{ github.token }}` | Token for the comment. |

## Outputs

| Output | Description |
| --- | --- |
| `capture-ids` | JSON array of the capture ids (or the run id). |
| `results` | JSON array of `{url, device, id, status, files, creditsCharged, errorCode, warnings}`. `url` has no query values (see [Security](#security)). `status` is `completed`, `failed`, `blocked`, `error` (the request failed) or `skipped` (not started after an earlier failure). `errorCode` is `null` on success. `warnings` is only there when Pixelhook reported any, for example an unknown name in `capture-options`. |
| `output-dir` | The folder with the files. |
| `credits-charged` | Total credits charged. |
| `run-id` | Flow mode. The flow run id. |
| `run-status` | Flow mode. The run status: `completed`, `failed`, `blocked`, or `error` if the run did not start. |

## Files

Each file is named `<host>-<path>-<device>.<extension>`, for example `example.com-pricing-iphone_15_pro.png`. The home page is `home`. The name also has the names of the URL's query parameters, but not their values. If two captures get the same name, the action adds `-2`, `-3` and so on.

| Format | File |
| --- | --- |
| `png`, `jpeg`, `avif`, `webp`, `tiff`, `gif` | `.png`, `.jpg`, `.avif`, `.webp`, `.tiff`, `.gif` |
| `pdf`, `video`, `html`, `mhtml` | `.pdf`, `.mp4`, `.html`, `.mhtml` |
| `markdown`, `text` | `.md`, `.txt` |
| `metadata`, `elements`, `json`, `audit`, `accessibility` | `.metadata.json`, `.elements.json`, `.data.json`, `.audit.json`, `.accessibility.json` |

The action runs at most 3 captures at a time. The Pixelhook API also limits how many jobs run at once for your plan, and the SDK retries `QUEUE_FULL` responses.

## Security

- The action does not need `actions/checkout`. Do not run code from the pull request in the same job as the API key.
- Use `pull_request`, not `pull_request_target`.
- Pin the action to a full commit SHA if your policy requires it, for example `uses: stitchd-inc/pixelhook-action@<commit sha> # v2.1.1`.
- The action does not show the values of a URL's query (`?token=…`) in logs, outputs, comments, summaries or file names: it writes `REDACTED`. The files themselves can contain the page's address. If the page needs a token, for example to get past the protection of a preview deployment, send it as a header: `capture-options: '{"headers":{"x-vercel-protection-bypass":"${{ secrets.BYPASS_TOKEN }}"}}'`.
- URLs with a user name or password are refused. To capture a page behind HTTP Basic auth, put `httpAuth` in `capture-options` and read the password from a secret.

## Development

```bash
npm ci
npm run typecheck
npm test
npm run build       # writes dist/index.js
npm run check-dist  # fails if dist/index.js is not the output of the current source
```

`dist/index.js` is committed, because GitHub runs it directly. Run `npm run build` and commit `dist/` with each source change. CI (`.github/workflows/ci.yml`) runs the typecheck, the tests and `npm run check-dist` on every push and pull request.

### End-to-end test

`.github/workflows/e2e.yml` runs the action against the real Pixelhook API and checks what it produced: the outputs, the saved files, the uploaded artifacts, an audit report, and a failed capture with and without `fail-on-error`. It needs the repository secret `PIXELHOOK_API_KEY` and is skipped without it.

- It runs on pull requests that change `action.yml`, `dist/` or the workflow itself (not from forks, which get no secrets), and posts the results comment on the pull request.
- Run it by hand from **Actions > E2E > Run workflow**. You can change the page, add a Capture Flow run, and test the published `v2` tag as well as the current commit.
- Each run spends about 4 credits: 2 captures (1 credit each) and 1 capture with an audit (2 credits). The captures that are meant to fail cost nothing.

The code is in `src/`: `inputs.ts` reads and checks the inputs, `modes.ts` runs the two modes, `files.ts` names and saves the files, `report.ts` makes the summary and the comment, and `run.ts` connects them. The action uses the official [`@pixelhook/sdk`](https://www.npmjs.com/package/@pixelhook/sdk).

## Releases

Users refer to the action by a tag, for example `@v1`. Each release has an exact tag (`v1.0.0`) and a major tag (`v1`) that moves to the newest `v1.x.y` release.

1. Add a section with the release date to `CHANGELOG.md`. Update `version` in `package.json`, run `npm run build`, and commit the source and `dist/`. Merge to `main`.
2. Run **Actions > Release > Run workflow** on `main`.

The Release workflow (`.github/workflows/release.yml`) runs the typecheck, the tests and `npm run check-dist`. Then it creates the exact tag (for example `v1.0.2`) on that commit, moves the major tag (`v1`) to it, and makes a GitHub release with notes generated from the merged pull requests. It stops before it changes anything if the version is not newer than the newest release of that major version, or if the major tag is on a commit that is not in the history of `main`. If a run fails after it made the tag, run it again: it keeps what it made and makes what is missing. Tick **draft** to make a draft release that you publish by hand.

The workflow uses the built-in `GITHUB_TOKEN`. If a ruleset or tag protection covers `v*` tags, it must let GitHub Actions create tags and move the major tag.

The workflow moves the major tag of the new version, so `v1` gets every `1.x.y` release. Release a breaking change (a removed input, a changed default or a changed output) as `2.0.0`: the workflow then creates `v2` and leaves `v1` where it is.

To list a release on the GitHub Marketplace, run the workflow with **draft** ticked, then edit the draft release, select **Publish this Action to the GitHub Marketplace** and publish it. The Marketplace needs the `name` in `action.yml` to be unique there. Read GitHub's current Marketplace requirements before the first listing.

## License

MIT. See [LICENSE](LICENSE).
