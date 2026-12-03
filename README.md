# docker-compose-deploy

A GitHub Actions composite action that deploys or updates a Docker Compose stack on a self-hosted runner.

## How it works

The action runs `docker compose up` on the self-hosted runner, which executes directly on the deployment host. The compose file is checked out from the repository, secrets are injected via the calling workflow, and Docker Compose substitutes them at runtime.

## Prerequisites

- A self-hosted GitHub Actions runner registered to your repo or org, running on the target host with Docker socket access. See [github-multi-runner](https://github.com/nckslvrmn/github-multi-runner) for a ready-made setup.
- Docker on the runner host. Docker Compose v2 is installed automatically by this action.

## Usage

```yaml
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: [self-hosted]
    steps:
      - uses: actions/checkout@v4
      - uses: nckslvrmn/docker-compose-deploy@main
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
          API_KEY: ${{ secrets.API_KEY }}
```

Environment variables set on the action step are available to Docker Compose for variable substitution in the compose file:

```yaml
services:
  app:
    image: ghcr.io/nckslvrmn/app:latest
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
      - API_KEY=${API_KEY}
```

Secrets are never written to the compose file. They are injected at deploy time from GitHub's encrypted secret store and masked in all logs.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `file` | No | `docker-compose.yml` | Path to the compose file |
| `args` | No | — | Additional arguments passed to `docker compose up` |
| `wait` | No | `true` | Pass `--wait` so the job fails when a service doesn't reach running or healthy. Set to `false` for stacks with one-shot services that exit on purpose |
| `wait-timeout` | No | `300` | Seconds to wait for services when `wait` is enabled |
| `prune` | No | `true` | Run `docker image prune -f` after a successful deploy. This removes every dangling image on the host, including ones from other stacks |

## Bind mounts

When the runner runs in a container with the host's Docker socket mounted, as with github-multi-runner, use absolute host paths or named volumes for bind mounts. Compose resolves a relative path like `./config.yml` to the checkout path inside the runner container, and the host's Docker daemon looks for that path on the host, where it doesn't exist. For a single file, the daemon creates an empty directory there instead.

## Project name

Docker Compose uses the checkout directory name as the project name by default, which matches the repository name. To override it, set the `name` key at the top of your compose file:

```yaml
name: my-custom-project

services:
  ...
```

This ensures updates are applied to the correct running stack rather than creating a duplicate.

## Patterns

### Single service repo

Each service lives in its own repository with its own `docker-compose.yml` and workflow. The compose file serves as both the deployment config and a working example for anyone using the repository.

```
my-service/
  docker-compose.yml
  .github/
    workflows/
      deploy.yml
```

### Multiple stacks in one workflow

To deploy multiple compose files as separate stacks, use the action once per file:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: nckslvrmn/docker-compose-deploy@main
    with:
      file: infra/docker-compose.yml
    env:
      DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
  - uses: nckslvrmn/docker-compose-deploy@main
    with:
      file: services/app/docker-compose.yml
    env:
      API_KEY: ${{ secrets.API_KEY }}
```

Each step manages its own stack independently. Stacks are deployed in order.

### Central infrastructure repo

A private repository owns the base infrastructure (reverse proxy, shared networks, databases). Each service repo deploys independently and connects to the shared network declared as external:

```yaml
# base infrastructure compose (private repo)
networks:
  proxy:
    name: proxy

# per-service compose (service repo)
networks:
  proxy:
    external: true
```

The infrastructure repo and each service repo each have their own workflow. Deployments are fully independent.

## Deploying after an image build

Build the image on a hosted runner and deploy in a second job that `needs` it:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      # build and push to GHCR
  deploy:
    needs: build
    runs-on: [self-hosted]
    steps:
      - uses: actions/checkout@v4
      - uses: nckslvrmn/docker-compose-deploy@main
        env:
          APP_VERSION: ${{ github.ref_name }}
```

A separate workflow triggered by `registry_package` won't run when the image is pushed with the workflow's `GITHUB_TOKEN`, because events created by `GITHUB_TOKEN` don't start new workflow runs.
