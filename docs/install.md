<!-- Generated from the Quartermaster guide; changes here are overwritten. -->
# Install the server

Quartermaster is one server program with a database. The web app is in the same
container, so after the install you open Quartermaster in a browser.

## What you need

- A Kubernetes cluster and Helm 3.
- PostgreSQL 15 or later, for example with CloudNativePG.
- One folder that the server and your download clients both see, with the
  downloads and the library on the same disk. Then an import is a hard link: fast,
  and it uses no extra space.

## Install with Helm

1. Put the address of the database in a secret:

   ```sh
   kubectl -n media create secret generic quartermaster-db \
     --from-literal=uri='postgres://quartermaster:PASSWORD@postgres:5432/quartermaster'
   ```

2. Install the chart of the version that you want (see [Download](https://github.com/stokbaek/quartermaster-app/releases/latest)):

   ```sh
   helm install quartermaster oci://ghcr.io/stokbaek/charts/quartermaster \
     --version 1.0.0 -n media \
     --set database.existingSecret=quartermaster-db
   ```

3. Mount your media folder: set `volumes` and `volumeMounts` in the values, at the
   same path as in the download clients (for example `/data`).

4. Open the web app (an ingress, or `kubectl port-forward svc/quartermaster 8080`).

The chart starts three replicas, a job that updates the database, and a small headless
Chrome next to each server. Chrome opens the sites that are behind a Cloudflare check,
so you do not need FlareSolverr.

> Do not set a CPU limit. The chart sets only a CPU request and a memory limit,
> because a CPU limit makes short bursts slow.

## The first start

The first page asks for the first admin user and password. Then the setup starts:
see [First steps](first-steps.md).

## Settings in the environment

Almost all settings are in the app. The environment has only what the server needs to
start:

| Variable | What it is |
|---|---|
| `QM_DATABASE_URL` | The PostgreSQL address (the chart takes it from the secret) |
| `QM_LOG_LEVEL` | `debug`, `info`, `warn` or `error` |
| `QM_OIDC_ISSUER` and the other `QM_OIDC_` variables | Single sign-on |
| `QM_AUTH_PROXY_HEADER` | Sign-in through a proxy that sets a user header |

The old variables, such as `QM_TMDB_API_KEY`, still work as the fallback of an empty
setting.
