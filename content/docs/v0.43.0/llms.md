+++
title = "llms.txt"
template = "llms_txt.html"
weight = 100
slug = "llms.txt"

[extra]
common_design_patterns = [
  { title = "Design principles: short activities, decisions in workflows, bounded waits, compatible upgrades", path = "patterns/principles/" },
  { title = "Cleanup supervisor / saga", path = "patterns/cleanup-supervisor/" },
  { title = "Parallel fan-out and durable polling", path = "js/js-patterns/" },
  { title = "Human-in-the-loop signals with stub activities", path = "concepts/activities/stub/" },
]
preamble = """
# Obelisk

Obelisk is a deterministic durable execution engine. Write new apps in JavaScript by default; they run on the JS runtime selected by the server (see "JavaScript / JS Runtime" under Docs). Use Rust components in Wasmtime when performance or an existing Rust library matters.

## Migration
Read the version-specific migration guide at /docs/v0.43.0/migrating-to-0.43/ before upgrading from 0.42.

## Obelisk Cloud
Most apps are deployed to Obelisk Cloud; read /docs/v0.43.0/cloud/ first.
- Deploy with `obelisk cloud app push -a app.toml -d deployment.toml`, after `obelisk cloud auth login` on a person's machine, or with a token from `obelisk cloud token new` in `OBELISK_CLOUD_API_TOKEN` where there is no terminal. The app is served at `https://myapp.obelisk.works`.
- Never ask for secret values. When `app.toml` requires env vars or secrets you were not given, run `obelisk cloud app stage -a app.toml -d deployment.toml` instead: it creates a missing app and stages the configuration and deployment without applying. Then tell the person which values to set (`obelisk cloud app secrets set`, `env set`, or the dashboard) and to run `obelisk cloud app apply`.
- Bind private pages and tools to the `internal` server (`https://internal--myapp.obelisk.works`). The platform handles sign-in and names the caller in the `obelisknet-user-slug` header, so do not build a login. Public webhooks use `external`, which `app.toml` must list in `public_http_servers`.
- Only `__Host-` cookies reach webhooks. Set them with `Secure`, `Path=/` and no `Domain`; anything else is dropped and named in the `obelisknet-cookie-rejected` response header. `SameSite` does not stop forged requests from other apps on the domain, so check `Origin` on unsafe methods.

## Default authoring path
- Start every new app with `obelisk generate new NAME` (or `obelisk generate new` inside an empty directory). It writes a runnable `app.toml`, `deployment.toml`, JavaScript webhook, workflow, and HTTP activity, and a `README.md`. Adapt the generated files instead of writing the configuration from scratch.
- To add a single configuration file to an existing project, generate its commented reference instead: `obelisk generate app-config app.toml`, `obelisk generate deployment deployment.toml`, or `obelisk generate server-config server.toml` (optional; only needed to change platform defaults such as ports or limits). Every setting in these references is commented out; at minimum uncomment and set `app_name` in `app.toml`.
- JavaScript components are plain `.js` files with WIT-defined signatures.
- Activities are short-lived idempotent units of side-effecting work and can be retried automatically. Activities should spawn containers or VMs for CPU-intensive or long running workloads.
- Workflows are deterministic and replayable. They orchestrate child executions - workflows and activities, and durable timers. Keep decisions in workflows: an activity makes one request and returns its outcome.
- Every execution must eventually finish: retention never deletes unfinished executions. Race each wait for human or external input against a durable delay (the example agents use 7 days) and end the workflow when it fires. See the Design principles page.
- Webhook endpoints are HTTP handlers that can spawn executions.
- Deployments are versioned. Workflows can be paused between runs, replayed, advanced step by step, or automatically replayed and upgraded when code changes between deployments.
- Cancellation is part of structured concurrency. Activities and delays are cancellable; workflows are cancellable only when their exported function name ends in `-cancellable`. A cancelled workflow is not advanced again, so an ancestor must own cleanup.
- All functions are identified by an FFQN (`namespace:package/interface.function`) and typed with WIT.
- JS components declare their types inline in `deployment.toml` — no WIT files needed, or use `wit = "path/to/wit" to share types with other components.
- Every function must return a fallible type: `result`, `result<T>`, `result<T, string>`, or `result<T, E>` where `E` is a variant containing `execution-failed`. See the Activities and Workflows concept pages for details.
- Configuration is split by owner: `server.toml` (platform admin: limits and listeners, optional), `app.toml` (app admin: app name, secrets, public environment, outbound HTTP, and exec approvals), and `deployment.toml` (components). Agents edit component code and `deployment.toml` freely; a deployment can only use what `app.toml` and `server.toml` grant. Any change to `app.toml` or `server.toml` widens what the app can do, so point it out to a human for review instead of treating it as routine.
- Every `app.toml` must set `app_name`; `obelisk generate new` creates it. Set `OBELISK_APP_NAME` only when running without an app policy file; if set alongside `app.toml`, it must match `app_name`.
- Outbound HTTP needs a component `allowed_host` entry in `deployment.toml` and a matching `[[outbound_http.allowed_host]]` entry in `app.toml`. Deployment environment variables must be declared in the app's `[public_env]`; credentials go in the app's `[secrets]`.
- Use `obelisk deployment verify --deployment deployment.toml` to check components. Use `obelisk server verify --skip-db --app-config app.toml --deployment deployment.toml --fix` to scaffold missing app configuration, then run `obelisk server run --app-config app.toml --deployment deployment.toml`.
- On Obelisk Cloud, drive a headless browser through the `browser` integration (Cloud Browser page): send one step batch per activity, list what pages may load in `[[cloud.integrations.browser.allowed_host]]`, and check `ext.browser` system events and the session log for denied requests. To test the app's own webhook UIs, use a `debug` session instead of credentials. Name the `debug` server in browser entries as `${DEBUG_BASE_URL}` (a `public_env` `http-server-url` variable), never by address. Run it locally with `obelisknet-local browser --app app.toml --server-config server.toml`; `demo-browser` shows the whole setup.
- On Obelisk Cloud, notify the app owner through the `email` integration (Cloud page, Email): a Resend `POST /emails` request with only `subject` and `text` or `html`, safe to retry; the cloud sets the sender (`<app_name>@obelisk.works`) and the recipient (the owner's email).
- Read the Example Applications page before building an app. Start an agent from `demo-agent` and study `demo-tutorial` for basic workflow patterns; for browser work use the `browser` integration above. Copy the relevant source and permissions into the new app.
"""
+++
