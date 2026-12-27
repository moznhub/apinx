<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/apinx-lockup-dark.svg">
    <img src="assets/brand/apinx-lockup.svg" alt="Apinx" width="360">
  </picture>
</p>

<p align="center">
  <b>Lightweight, fast, simple API gateway all in one file.</b><br>
  A gateway, an Admin API and a friendly console in a single product. Publish a protected, rate-limited API in five minutes.
</p>

<p align="center">
  <a href="https://apinx.io/docs/"><img alt="Documentation" src="https://img.shields.io/badge/docs-apinx.io-0f172a"></a>
  <img alt="Latest version" src="https://img.shields.io/badge/version-1.3.27-f97316">
</p>

<p align="center">
  <a href="https://apinx.io">Website</a> ·
  <a href="https://apinx.io/docs/">Documentation</a> ·
  <a href="https://apinx.io/docs/getting-started/videos/">Videos</a> ·
  <a href="https://github.com/moznhub/apinx/discussions">Community</a> ·
  <a href="mailto:sales@moznhub.com">Talk to sales</a>
</p>

---

This repository is the public home of **Apinx**: examples, the changelog, and the place to ask
questions and report issues. The source code is not published here. Apinx is a commercial
product by [MoznHub](https://moznhub.com).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/overview-dark.webp">
  <img src="assets/screenshots/overview-light.webp" alt="The Apinx console: overview of traffic, errors and the APIs that need attention">
</picture>

## Why we built a new API gateway

Every team that puts APIs in front of partners, mobile apps or other teams needs the same
things: keys and tokens checked, traffic limited, answers shaped, and a clear record of what
happened to each call. The gateways that do this well were not built for most of the teams
that need them.

- **Too many moving parts.** A typical enterprise gateway is a proxy, a management server, its
  own database, a portal and a set of plugins, often on a JVM or a cluster. Getting the first
  request through is a project before it is a product.
- **The important features cost extra.** In open-source gateways, products and plans, OAuth to
  the backend, and a real console are often in the paid enterprise edition. The free part is a
  proxy you configure with files.
- **Hosted only, or heavy to own.** The richest API platforms run in someone else's cloud.
  Regulated organisations, whose data must stay in their own country or their own data centre,
  are left with the heaviest products to install and operate.
- **Hard to see inside.** When a call fails, the question is always the same: which rule
  refused it, and what did the backend really receive? Most gateways answer with log lines.

We built Apinx to remove those trade-offs: the API management model that enterprises already
know from the large API platforms, in one product that a single team can install, understand
and run, in the cloud or entirely on its own servers.

## What makes Apinx different

- **One product, console first.** No separate management server, portal or database to run.
  SQLite is built in. Use PostgreSQL when you have it.
- **The enterprise model without the platform.** Policies at Global, Environment, Product, API and
  Operation level. Shared flows, locked flow hooks, revisions with rollback, versions with
  deprecation, and products with plans and quotas.
- **You can see what happened.** Every request has a timeline of every policy decision and the
  backend call, with credentials redacted. Send a test request and see its trace next to the
  answer. The same requests reach the tools you already run: OpenTelemetry traces, Prometheus
  metrics, and the access log in Grafana Loki, Elasticsearch, OpenSearch or Seq.
- **Fast and measured.** 78,560 requests per second at a p50 of 1.6 ms on one 12-core desktop
  that also ran the backend and the load generator, with the access log on
  ([benchmarks](https://apinx.io/docs/about/benchmarks/)). Rate limits are exact under load.
  The request path never touches the database.
- **Yours to run.** On premises, Apinx runs on your own servers, including air-gapped networks.
  The licence is perpetual, covers unlimited instances, is verified offline, and nothing calls
  home. If a licence ever lapses, your deployed APIs keep serving traffic.

### At a glance

| Capability | Apinx |
|---|---|
| One product with the console inside | Yes |
| Runs entirely on your servers, offline | Yes |
| Revisions, deploy and rollback per API | Yes |
| Visual policy flow with a trace of every step | Yes |
| Products, plans and subscriptions | Yes |
| API versions with a deprecation lifecycle | Yes |
| Locked rules every API must run | Yes |
| OAuth 2 sign-in to the backend | Yes |
| OAuth 2 access tokens issued to your applications | Yes, with rotating refresh tokens |
| Requests validated against your OpenAPI schemas | Yes |
| OpenTelemetry traces and logs to your own tools | Yes |
| Clustering and high availability | Yes |
| Own identity server, developer portal | Roadmap |

Apinx stands on years of good ideas from the API management field.

## Your first API in five minutes

<p align="center">
  <a href="https://apinx.io/#watch"><img src="assets/video/first-api.jpg" width="720" alt="Watch the walkthrough: build your first API from scratch on Apinx Cloud, 10 minutes, narrated, with subtitles"></a>
</p>

Prefer to watch? [The walkthrough](https://apinx.io/#watch) starts at sign-up and builds an API
by hand: a backend, one operation, an API key and a rate limit. Then it deploys the API and
shows which calls get through: 10 minutes, narrated, with subtitles.
**[All the videos](https://apinx.io/docs/getting-started/videos/)**, on transformations,
policies, products and the manual itself, are on the manual's Videos page. The guided setup
builds a similar API in five steps:

1. **Backend:** name the API and point it at your service.
2. **Protection:** keep **API key**. An application and its first key are created for you.
3. **Rate limit:** keep 60 a minute, or set your own.
4. **Publish:** nothing restarts. The draft becomes an immutable revision and goes live with no
   dropped requests. Rollback is one click.
5. **Try it:** **Send test request** calls through the real gateway and shows the answer next
   to its trace.

Every request then shows up in **Analyze › Traffic** with its policy timeline, and in
**Analytics** a minute later. The full walkthrough is in
[Your first API](https://apinx.io/docs/getting-started/first-api/).

## What's inside

| Area | |
|---|---|
| Protocols | HTTP/1.1, HTTP/2 (h2c and TLS), gRPC pass-through (unary and streaming), WebSocket, Server-Sent Events; SOAP backends published as JSON APIs |
| Routing | Hosts, path patterns with parameters and catch-all, methods, header conditions, priorities, prefix stripping; operations switched on and off |
| Upstreams | Round robin, weighted, least connections, consistent hash; active and passive health checks (the gRPC health protocol for gRPC); retries; circuit breaker; timeouts; weighted canary with a pin header; traffic mirroring |
| Authentication | API keys; access tokens Apinx issues (OAuth 2 client credentials, rotating refresh tokens, revocable sessions); JWT (JWKS, discovery or inline keys); HTTP Basic; several bound together as alternatives; OAuth 2 to the backend |
| Traffic | Rate limits (three algorithms, four keys), concurrency limits, quotas per day or month |
| Protection | Request validation against JSON Schema (from your OpenAPI document), threat protection (JSON, XML, injection patterns), size limits, IP filters, CORS, method allow lists, a forward allow-list to the backend |
| Transformation | Headers, path and query; jq body programs with a preview; status rules; normalized errors; gzip and Brotli compression |
| Composition | Service callouts in parallel, stitched into one answer; SOAP envelopes built from JSON; mock responses; mirroring |
| Lifecycle | Drafts, immutable revisions, deploy and rollback, environments, versions with deprecation and sunset |
| Products | Products offering chosen operations, plans, subscriptions with approval, usage per subscription |
| Console | Every capability as a screen, a visual policy flow, a code tab, OpenAPI, Postman and WSDL import, an AI assistant |
| Observability | Request inspector (shared across instances), analytics with API health over time and errors by exact status, gateway map, access log to a file, syslog, Grafana Loki, Elasticsearch, OpenSearch, Seq or a TCP collector, a Grafana dashboard, OpenTelemetry traces, Prometheus metrics, audit with export; in Apinx Cloud each organization sends its own traces, request metrics and request logs to its own collector |
| Security | Secrets sealed with your master key (a file, Vault Transit or a KMS), roles, lockout and a per-address sign-in throttle, OIDC single sign-on, a strict content security policy and HSTS; in Apinx Cloud, console sessions tied to their browser and network |
| Operations | SQLite or PostgreSQL, clustering over PostgreSQL with Redis counters, backup and restore, `apinxctl` for CI |

**Works with the tools you run:** Grafana, Prometheus, Loki, Tempo, Jaeger, any OpenTelemetry
collector, Elasticsearch, OpenSearch, Seq, syslog, Vector, Fluent Bit, Postman, OpenAPI and
HashiCorp Vault. See [Grafana and other tools](https://apinx.io/docs/guides/integrations/).

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/flow-dark.webp">
        <img src="assets/screenshots/flow-light.webp" alt="The visual policy flow of an API">
      </picture>
      <p align="center"><sub>The policy flow of an API</sub></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/inspector-dark.webp">
        <img src="assets/screenshots/inspector-light.webp" alt="The request inspector with the timeline of one request">
      </picture>
      <p align="center"><sub>Every request, step by step</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/analytics-dark.webp">
        <img src="assets/screenshots/analytics-light.webp" alt="Analytics per API, application and error cause">
      </picture>
      <p align="center"><sub>Analytics</sub></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/apis-dark.webp">
        <img src="assets/screenshots/apis-light.webp" alt="The list of APIs with their state">
      </picture>
      <p align="center"><sub>Your APIs</sub></p>
    </td>
  </tr>
</table>

## Editions

| | Apinx Cloud | Apinx on premises |
|---|---|---|
| Where it runs | Hosted by MoznHub | Your own servers, including air-gapped networks |
| Licence | Plans, including a Free plan | Perpetual, unlimited instances, verified offline |
| Get started | [apinx.io](https://apinx.io) | [sales@moznhub.com](mailto:sales@moznhub.com) |

## In this repository

| Path | What |
|---|---|
| [`examples/`](examples/) | API definitions and Postman collections you can import into Apinx |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version |
| [Discussions](https://github.com/moznhub/apinx/discussions) | Questions, ideas, and how others use Apinx |
| [Issues](https://github.com/moznhub/apinx/issues/new/choose) | Bug reports and feature requests |

## Help and feedback

- **Documentation:** [apinx.io/docs](https://apinx.io/docs/).
- **Questions and ideas:** [GitHub Discussions](https://github.com/moznhub/apinx/discussions).
- **Bugs:** [open an issue](https://github.com/moznhub/apinx/issues/new/choose).
- **Customers:** [support@moznhub.com](mailto:support@moznhub.com), with your licence number.
- **Security issues:** never in a public issue. See [SECURITY.md](SECURITY.md).

## Licence

Apinx is proprietary software, © MoznHub. No software is distributed from this repository. The
examples here are under the MIT licence, so you can copy and adapt them freely. See
[LICENSE](LICENSE).
