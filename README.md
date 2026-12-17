# GitHub Artifacts Multi-Service Builds

A small example repo where one GitHub Actions workflow finds every Node.js service, builds them in parallel and uploads each build as an artifact.

- For people who keep several services in one repo and want one build workflow for all of them.
- Add a new service folder and it gets built. No workflow edits needed.

Status: example and experiment. Two demo Express services, not a product.

## Quick start

Build a service locally:

```bash
cd service-1
npm install
npm run build   # copies src/index.js to dist/
```

In GitHub, push to `main` or `develop` (or open a pull request into them) and the **Build and Upload Services** workflow runs.

## Usage

### Add a service

Create a new top-level folder with:

- a `package.json`
- a `build` script that writes `dist/index.js` (if there is no build script, the workflow copies `src/index.js` to `dist/`)

Push. The workflow picks it up.

### Control how many build at once

Run **Build and Upload Services** by hand and set `max_concurrent` (default `5`).
For example `1` builds one service at a time.

### Get a build

Each service gets an artifact named `<service>-build-<run number>-<commit sha>`.
It holds the service's `dist/` folder plus `build-id.txt` and `build-info.json`.
Artifacts are kept for 30 days.

```bash
gh run list --workflow "Build and Upload Services"
gh run download <run-id> -n <artifact-name> -D ./downloaded
```

You can also run the **List and Test Available Builds** workflow by hand to list recent artifacts.

## How it works

1. A discovery job finds every folder with a `package.json`.
2. It feeds that list into a matrix job, so each service builds in its own parallel job.
3. Each job builds, writes build metadata and uploads `dist/` as an artifact.

## Workflows

- `.github/workflows/build-and-upload.yml`: discover, build and upload all services.
- `.github/workflows/list-and-test-builds.yml`: list and test available builds.
- `.github/workflows/approval-demo.yml`: demo of a deploy with a manual approval step (staging or production).

## Repo layout

```
service-1/   Express service (port 3001)
service-2/   Express service (port 3002)
.github/workflows/
```
