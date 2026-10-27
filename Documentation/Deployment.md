# Deployment

Mastermind is deployed as a static Vite/React app in a Docker container.

The VPS itself, Caddy, and the general recipe for deploying an app there are
documented in the infrastructure repository:
[deploy-new-app.md](https://github.com/mkjems/infrastructure/blob/main/docs/deploy-new-app.md),
which also has the troubleshooting notes from setting up this deploy. This page
only covers what is specific to Mastermind.

## Production File Serving

Use `nginxinc/nginx-unprivileged:stable-alpine` to serve the built `dist/`
folder in production.

Why this choice:

- The app is static after `npm run build`, so it does not need a Node server at
  runtime.
- The image runs Nginx as an unprivileged user.
- It listens on internal port `8080`, which matches the VPS Compose convention.
- The custom Nginx config includes SPA fallback, so a refreshed client-side URL
  returns `index.html`.

Caddy on the VPS handles HTTPS for `mastermind.mkjems.dk` and proxies it to
the container's private localhost port, `127.0.0.1:8081`. That route lives in
the infrastructure repository.

Target shape:

```text
Browser
  -> https://mastermind.mkjems.dk
  -> Caddy on the VPS
  -> http://127.0.0.1:8081
  -> Mastermind container port 8080
```

## Docker Image

The production [Dockerfile](../Dockerfile):

1. Uses `node:22-alpine` to install dependencies and run `npm run build`.
2. Copies the generated `dist/` folder into
   `nginxinc/nginx-unprivileged:stable-alpine`.
3. Serves the app on port `8080` using [docker/nginx.conf](../docker/nginx.conf).

The planned GHCR image is:

```text
ghcr.io/mkjems/mastermind:latest
```

## VPS Compose

Mastermind runs from `/opt/mastermind` on the VPS. The Compose file is
`/opt/mastermind/compose.yaml`:

```yaml
services:
  mastermind:
    image: ghcr.io/mkjems/mastermind:latest
    ports:
      - "127.0.0.1:8081:8080"
    restart: unless-stopped
```

The left side, `127.0.0.1:8081`, is the private host port on the VPS. The right
side, `8080`, is the port inside the container. Do not expose this as a public
host port; Caddy is the public entrypoint.

## Local Docker Check

Build the production image:

```sh
docker build -t ghcr.io/mkjems/mastermind:latest .
```

Run Mastermind locally on host port `8081`, mapped to the container's internal
port `8080`:

```sh
docker run --rm -p 8081:8080 ghcr.io/mkjems/mastermind:latest
```

This means `http://localhost:8081` serves Mastermind. It is fine if another
project, such as Gunfight, is already using `http://localhost:8080`; each
project needs its own host port, while the containers can all use internal port
`8080`.

## GitHub Actions Deployment

The workflow at [.github/workflows/deploy.yml](../.github/workflows/deploy.yml)
runs on pushes to `master` and can also be started manually from GitHub Actions.
The pipeline has been verified end to end: a push to `master` builds, pushes,
deploys, and smoke-tests the live site.

The flow is:

1. Run `npm ci` and `npm run check`.
2. Build the Docker image and push `ghcr.io/mkjems/mastermind:latest` to GHCR.
3. SSH into the VPS.
4. Run `docker compose pull` and `docker compose up -d` in `/opt/mastermind`.
5. Smoke-test the local container health endpoint and
   `https://mastermind.mkjems.dk`.

Required GitHub repository secrets:

- `VPS_HOST`
- `VPS_USER`
- `VPS_SSH_KEY`
