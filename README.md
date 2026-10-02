# run-tests-github

GitHub Action for Zorro QA.

- **Web / push flows**: notifies the Zorro GitHub App for this commit (`repository_dispatch`). Nothing else to configure.
- **Mobile pull requests**: your workflow builds the APK, this action uploads it to Zorro as the PR's build. Zorro then runs the `mobile_test` tests from your `zorro.yml` on that exact build and reports on the PR. There is no "preview URL" for an app; the build is the preview.

## Mobile: upload the PR's build

```yaml
name: Android PR
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

jobs:
  qa:
    runs-on: ubuntu-latest
    if: github.event.pull_request.draft == false
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew assembleRelease            # your existing build

      - uses: trynarrative/run-tests-github@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          zorro-api-key: ${{ secrets.ZORRO_API_KEY }}   # API keys page, scope builds:upload
          app-id: ${{ vars.ZORRO_APP_ID }}             # Apps page
          apk-path: app/build/outputs/apk/release/app-release.apk
```

And in the repo's `zorro.yml`:

```yaml
pull_request:
  mobile_test:
    enabled: true
    artifact: action          # run the build this action uploads
    tests: [TEST-12, TEST-13]
```

| Input | Required | Notes |
|---|---|---|
| `github-token` | yes | `${{ secrets.GITHUB_TOKEN }}` |
| `zorro-api-key` | with `apk-path` | Zorro API key with the `builds:upload` scope |
| `app-id` | with `apk-path` | The Zorro app the tests were recorded on |
| `apk-path` | no | Path to the built APK; omit for web-only repos |
| `zorro-api-url` | no | Defaults to production; set for staging |

The upload is three HTTPS calls: register the build, `PUT` the file to a signed S3 URL, confirm. The APK never passes through Zorro's servers. The build is attached to your app but is **not** made its current build; only this PR's rows run on it.

Needs `curl` and `jq`, both present on GitHub-hosted runners.
