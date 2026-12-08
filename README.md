# Upload build to QA Wolf

## Introduction

This action uploads an Android `.apk` or `.aab`, an iOS `.ipa`, a Linux Electron `.deb` or `.rpm`, a Windows `.msi`, or a Mac app as a `.zip` of its `.app` to QA Wolf and registers it, so runs can install it. QA Wolf reads the app ID, version and build number from the file. Mac runs are on Apple silicon, so a Mac `.zip` must hold an arm64 or universal `.app`. This action uses [the `@qawolf/ci-sdk` package](https://www.npmjs.com/package/@qawolf/ci-sdk).

A build goes on an environment when you pass `environment` or `environment-id`: runs there install it from now on, until a newer build of the same app and platform arrives. Without either, only runs created with the build install it.

## Inputs

### `qawolf-api-key`

**Required**. The QA Wolf API key, which you can find on the application's workspace settings page.

### `input-file-path`

**Required**. The path to the `.apk`, `.aab`, `.ipa`, `.deb`, `.rpm`, `.msi` or Mac `.zip` file to upload, at most 1 GB by default. Must exist at this location on the file system. Its file name may hold only letters, digits, `.`, `_` and `-`.

### `workspace-id`

The id of the QA Wolf workspace to upload into. Required when the API key belongs to an organization or a user rather than a single workspace.

### `environment`

The name or alias of the QA Wolf environment whose runs install the build. Creates the environment when none matches. Mutually exclusive with `environment-id`.

### `environment-id`

The id of an existing QA Wolf environment whose runs install the build. Never creates an environment. Mutually exclusive with `environment`.

### `ephemeral-environment`

Set to `true` when `environment` names an ephemeral environment that QA Wolf should create for this build, such as a pull request's. Requires `environment`.

### `base-environment`

The name or alias of the environment a created ephemeral environment copies from. Only valid with `ephemeral-environment`.

### `app-id`

The app ID flows name the build by, as in `launch({ app: { id } })`. Only for a Windows `.msi`, whose app ID is otherwise its ProductName, such as "Figma (Machine - MSI)". Other builds take the app ID in the file, and QA Wolf refuses this input for them.

### `branch`

The git branch the build came from, shown with the build. Extracted from the event when omitted: a pull request's head branch, or the pushed branch.

### `commit-sha`

The SHA of the commit the build came from, shown with the build. Extracted from the event when omitted: a pull request's head commit, or the pushed commit.

### `qawolf-base-url`

The base URL of the QA Wolf API. Defaults to `https://app.qawolf.com`.

## Outputs

### `build-id`

The id of the build QA Wolf created.

### `app-id`

The package name (Android, Linux) or bundle ID (iOS, Mac) QA Wolf read from the file, or for Windows the `app-id` input or the `.msi`'s ProductName. A flow launches the app with `launch({ app: { id } })`, or a native Mac or Windows app with `startApp({ id })`.

### `platform`

The platform the build runs on: `android`, `ios`, `linux`, `windows` or `mac`.

### `version`

The `versionName` (Android), `CFBundleShortVersionString` (iOS, Mac) or package version (Linux) of the build. Empty when the file has none.

### `build-number`

The `versionCode` (Android), `CFBundleVersion` (iOS, Mac) or RPM release (Linux) of the build. Empty when the file has none.

### Usage Example

```yml
name: Upload Build
on: push
jobs:
  upload-build:
    runs-on: ubuntu-latest
    steps:
      ....
      - name: Upload Build
        id: upload-build
        uses: qawolf/upload-build-action@v1
        with:
          qawolf-api-key: "${{ secrets.QAWOLF_API_KEY }}"
          workspace-id: "${{ vars.QAWOLF_WORKSPACE_ID }}"
          input-file-path: "app/build/outputs/apk/release/app-release.apk"
          environment: "staging"
      - name: Print the build
        env:
          BUILD_ID: ${{ steps.upload-build.outputs.build-id }}
          APP_ID: ${{ steps.upload-build.outputs.app-id }}
          VERSION: ${{ steps.upload-build.outputs.version }}
          BUILD_NUMBER: ${{ steps.upload-build.outputs.build-number }}
        run: echo "$BUILD_ID $APP_ID $VERSION $BUILD_NUMBER"
      ....
```

### Usage on a Pull Request

Upload the build of a pull request to its own ephemeral environment, copied from `staging`:

```yml
- name: Upload Build
  uses: qawolf/upload-build-action@v1
  with:
    qawolf-api-key: "${{ secrets.QAWOLF_API_KEY }}"
    input-file-path: "app/build/outputs/apk/release/app-release.apk"
    environment: "pr-${{ github.event.pull_request.number }}"
    ephemeral-environment: "true"
    base-environment: "staging"
```

Use the same environment name in the `qawolf/notify-qawolf-on-deploy-action` step that reports the deployment, so the runs it starts install this build.
