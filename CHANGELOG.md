# Changelog

What changed in each Apinx version. Apinx Cloud always runs the latest one.

## 1.3.30 (2027-01-01)

Includes everything prepared as 1.3.29.

- **Security: keys and tokens stay hidden in traces.** Two kinds of credential could be read in a
  request's trace in **Traffic**: an API key sent in a header with a name of your own, when the
  request was refused before its key was checked, and an **Apinx access token** sent in a query
  parameter with a name of your own. Both are now hidden, like every other credential.
- **Validation says what is wrong.** When **Request validation** refuses a request, the `400` now
  tells the caller which part of it is wrong and why, with up to five reasons, such as
  `got string, want integer`. This also works for schemas imported from an OpenAPI document. See
  [Request validation](https://apinx.io/docs/guides/request-validation/).
- **See who was refused, and why.** Traffic and Analytics now name the application behind a request
  that was refused before its key was checked, or whose key or token was good but not allowed.
  The trace also says which rule refused it: the **Threat protection** pattern and where it
  matched, or the header that was missing.
- **Deny is not a backend error.** What a **Deny** policy answers, such as a `503` during
  maintenance, is now counted as refused by the gateway, not as a backend failure.
- **Required headers.** Lists of allowed values typed in the console now work: before, a list
  matched nothing, and an empty one refused every caller. The `400` names the header and the
  values it accepts.
- **SOAP backends behind a `GET`.** The envelope is now always sent with `POST`, so an operation
  that only reads can be published as `GET /orders/{id}`. See
  [SOAP backends](https://apinx.io/docs/guides/soap-backends/).
- **Service callout secrets** are hidden while you type them, and the console no longer shows
  their encrypted text.
- **Transform** has form fields for the rules that change the status of a response, each with its
  condition and status.
- **Normalize errors** shows the backend's body when you ask to keep it, without verbose errors.
- **The response flow in the console** is drawn in the order the gateway runs it, and an
  application's list of sessions stays up to date while the page is open.
- **Changing a listener under load** no longer drops a request that has just arrived.
- **Training videos.** The [playlists on YouTube](https://www.youtube.com/@apinxio/playlists) have a
  beginner's course and a series that explains one policy at a time. The website, the console and
  the manual link to them.

## 1.3.28 (2026-12-31)

- **Security: caller addresses behind a proxy.** Some proxies write the caller's address with a
  port (`203.0.113.7:51234`) in `X-Forwarded-For`. Such an entry was skipped, so an address the
  caller had typed into the header could be believed, and pass an **IP filter** allow list that
  trusts the header. Addresses with a port are now read, and an entry that names no address ends
  what is believed. On premises, update if you use **Trust X-Forwarded-For** behind such a proxy.
- **Security: the CORS policy decides alone.** On an API with a **CORS** policy, the backend's
  own `Access-Control-*` headers are now dropped. Before, a backend that trusts every site could
  let one your policy does not list read the answer. If you relied on a header the backend sent,
  set it in the policy.
- **Request rules without a schema.** **Request validation** has plain rules for query parameters
  and headers: refuse a name, require it, require at least one of several, limit its length, or
  accept only the parameters you list. See
  [Request validation](https://apinx.io/docs/guides/request-validation/).
- **Unreadable query strings are refused.** When the policy checks the query, a query
  string that cannot be read, such as one with a bare `;`, now gets a `400`.
- **Rate limits tell the true wait.** `Retry-After` on a refused call is now when the next call
  is accepted, for rate limits and product plans. With several limits on a request, the
  `RateLimit-*` headers all describe the same one.
- **Traffic.** **Clear** empties the list on your screen and deletes nothing, and
  **Path contains** also searches the query string.
- **Typing lists in the console.** Commas in list fields, and spaces in the sign-in **Scopes**
  field, stay as you type them; `openid email` was saved as one scope.

## 1.3.27 (2026-12-27)

- **The beginner's walkthrough in the console.** In Apinx Cloud, the video card on the Overview
  plays the new [Build your first API from scratch](https://apinx.io/#watch).
- **Nine videos in the manual.** The same walkthrough opens the
  [Videos](https://apinx.io/docs/getting-started/videos/) page.

## 1.3.26 (2026-12-27)

- **A new walkthrough for beginners.** [Build your first API from scratch](https://apinx.io/#watch)
  on the website: 10 minutes, narrated, with subtitles, and eight chapters to jump to. It goes
  from signing up to a live API, built by hand, with an API key and a rate limit, and shows the
  calls that are accepted and refused.
- **Unsaved changes are protected.** Leaving a page with edits to an API, its policies or its
  code asks first, so a click elsewhere no longer loses them.
- **See what is live.** The API list and each API's page say whether it is live and at which
  revision, has changes pending, or is only a draft.
- **Know what you deploy.** The quick start lists everything that will go live, and asks you to
  confirm changes outside the API you just made. If someone changes the draft while you are
  reviewing it, you see the new preview before anything is deployed. Deployments also names
  changes to shared settings, such as global defaults.
- **Better on a phone.** The console has a proper menu on small screens, and its pages fit
  narrow ones.
- **Copy buttons that work everywhere**, including a console opened over plain HTTP, and that
  say so when the browser blocks copying. Example commands use your gateway's own address.

## 1.3.25 (2026-12-19)

- **Every API's pass-through paths in one list.** **Traffic → Pass-through paths** shows every
  method and path that reached a backend through a pass-through (catch-all) operation, across
  all your APIs, with calls, errors and when each was first and last seen. A path first seen
  in the last 7 days is marked **New**, and the Overview says when there are new ones: often
  an endpoint a backend team added without telling you. **Add an operation** opens that API's
  operation editor with the path filled in; **Ignore** sets aside a path that needs no
  operation of its own, such as a health check; **CSV** downloads the list.
- **The quick start asks how you want to start.** Pass everything through, as before, or add
  your APIs now: type the first operations, or import an OpenAPI, Postman or WSDL file right
  in the wizard.
- **Faster everywhere.**
    - Threat protection with its bundled patterns costs a fraction of what it did on ordinary
      requests.
    - Analytics pages read long periods in a fraction of the time and memory.
    - The console asks the server less: the draft badge, the Traffic list and the dashboards
      in background tabs.
    - Product APIs with plans spend less on each accepted call.
    - Access log lines are written several times faster.
- **Security.**
    - Emailed sign-in, confirmation and deploy codes allow their few tries across every
      instance, however many guesses arrive at once; asking for a new code ends the old one.
    - A locked account refuses every password until the lock ends.
    - Request validation checks every spelling of a parameter name and every value of a
      repeated parameter.
    - In Apinx Cloud, sign-in and account pages accept JSON requests only, policies see the
      caller's own address, and each organization's cookies stay with it.
    - Traces keep a bounded part of very large requests.
- **Analytics.** A period's p50 and p99 are now worked out over the whole period, not averaged
  from its buckets.
- **Access log.** In Apinx Cloud each line names the organization (`org`).
- **Server settings.** The systemd unit, the container image and the Kubernetes example set
  `GOGC=200` (more requests a second for a little more memory); set `GOMEMLIMIT` for your
  server as [Deploying on Linux](https://apinx.io/docs/operations/deploy-linux/#4-the-systemd-unit)
  describes. In Apinx Cloud you may be asked to sign in once more after the update.

## 1.3.24 (2026-12-09)

- **See who is calling.** **Traffic** and the **Recent requests** list on every dashboard
  (Analytics, each API, application and product) have a **Caller IP** column beside
  **Caller**. In Apinx Cloud it is the caller's own address, not the platform's; on premises
  it is the address the connection came from. The request inspector's **Caller** line shows
  the same address.
- **The access log keeps it too.** In Apinx Cloud each access log line also records the
  caller's own address (`caller_ip`), beside the connection's (`client_ip`). On premises the
  lines are unchanged.

## 1.3.23 (2026-12-07)

- **Eight videos in the manual.** The [Videos](https://apinx.io/docs/getting-started/videos/)
  page has two new walkthroughs, each also at the top of the tutorial it follows:
    - [A real-world API transformation scenario](https://apinx.io/docs/tutorials/search-over-post-backend/)
      (14 minutes): a legacy `POST` backend offered to partners as a `GET` with their own
      access tokens;
    - [A mobile backend, end to end](https://apinx.io/docs/tutorials/mobile-backend/)
      (15 minutes): a three-step login and an employee directory made ready for a mobile app,
      ending with the Postman collection for the client team.
- **Apinx Academy on the manual's home page.** A card under the introduction opens the video
  library and says how many videos there are and how long they run.
- **Videos in the website's header and footer**, beside the manual.
- **A new first walkthrough.** "Your first API on Apinx Cloud" is now a shorter edit with
  larger subtitles, wherever it plays.

This version changes the manual and the website only.

## 1.3.22 (2026-12-06)

- **The tutorial is now a real-world API transformation scenario.**
  [A real-world API transformation scenario](https://apinx.io/docs/tutorials/search-over-post-backend/)
  shows how to expose a legacy `POST` API as a modern `GET` API without changing the backend.
  It opens with the problem and the value before any configuration:
    - **what the consumer sees**: a `GET` with query parameters and an Apinx-issued Bearer
      token;
    - **what happens behind the scenes**: Apinx authenticates the consumer, turns the `GET`
      into the `POST` the backend expects, builds the JSON body from the query, adds the
      backend's HTTP Basic credentials and forwards the request;
    - **the result**: one backend, two interfaces, compared side by side.

  The six configuration steps, the failure table and the full definition follow as before.
  The page's address is unchanged.

This version changes the manual only.

## 1.3.21 (2026-12-06)

- **The emailed code is asked in two places, and nowhere else.** In Apinx Cloud the console
  now asks for a code sent to your email:
    - on **every deploy**, on every plan. A roll back of the whole gateway is a deploy and asks
      like one. Until now only the Free plan was asked;
    - on the **Admin** actions that already asked (people, the sessions setting, the trace
      export, rotating the signing key, exporting the configuration), and on deleting an
      environment or the organization.
- The code is **no longer asked** on the screens you work in all day: an application's keys,
  secrets, allowed addresses and test tokens, and tracing with request bodies.
- Signing in from a new network still asks for a code, as before. See
  [Console sessions in Apinx Cloud](https://apinx.io/docs/guides/console-sessions/).
- The tutorial added in 1.3.19 has a clearer title and introduction:
  [Publish a POST-only backend as a GET API for partners](https://apinx.io/docs/tutorials/search-over-post-backend/).
  It opens with what you start with, what you need and what you build, and shows the
  partner's call beside the call the gateway makes to the backend. Its address is unchanged.

Enterprise organizations: your next deploy asks for a code. On-premises installations are
not asked for codes.

## 1.3.19 (2026-12-06)

- **Query names in any case.** The Transform policy has a new **Query → Ignore case**
  (`query.ignore_case`). Query parameter names are case-sensitive, so a caller's `familyname`
  was not the `familyName` your policy reads, and the search ran with an empty filter. With
  the setting on, a parameter sent in another case is first renamed to the spelling your
  policy uses: in `remove`, `set` and `add`, in `${query.<name>}`, and where a body program
  reads `.query.<name>`. Programs stay as they are, `remove` takes every spelling off the
  backend's URL, and a parameter that stays reaches the backend in your spelling. It is off
  by default, so existing APIs keep exact matching. See
  [Query names in any case](https://apinx.io/docs/guides/transformations/#query-names-in-any-case).
- Two names in one policy that differ only in case, and the setting on a transform that names
  no query parameter, are refused when the definition is saved, with what to change.
- **New tutorial: a search API in front of a POST backend.** One integration from the
  backend's specification to the first call: an upstream given as an address and a port, two
  partner applications with their own client credentials, access tokens, limits per partner,
  a `GET` forwarded as a `POST` with a built JSON body, the backend's own account kept in the
  gateway, a 30-second timeout, and a table of every failure with its code. See
  [A search API in front of a POST backend](https://apinx.io/docs/tutorials/search-over-post-backend/).
- The manual now says what happens to quotes, backslashes and markup a caller puts in a
  parameter that goes into a built body: they stay inside their JSON string, and a caller
  cannot add or change a field.

No setting changes on upgrade.

## 1.3.18 (2026-12-06)

- **The request inspector shows what the gateway sent to your backend.** Under the request
  the client sent, **Sent to the backend as** gives the method and the address the gateway
  called. **What changed on the way to the backend** lists the method, the path, the query and
  the body where a policy changed them (`GET → POST`, `/search → /api/getdata`, "7 removed",
  "none → 152 B, built by a policy"); a request forwarded as it came says so. See
  [Observability](https://apinx.io/docs/guides/observability/).
- **Why a request failed, in a sentence.** At the top of the inspector: no target to call, a
  backend that could not be reached or did not answer in time, a backend that answered an
  error itself, or the policy that refused the request and what it found wrong.
- When a policy built the body or put another in its place, the **Request** tab shows the
  body as sent to the backend beside the one the client sent.
- A call refused for a missing scope (`403 APX-PL-0003`) says which scope in its trace.
- A Transform step in a trace names the body change and the method change together.
- The inspector no longer says "no body": a request without one has no empty Body section,
  and a body that was not captured says "Not kept".
- People with the Viewer role no longer receive the bodies of a SOAP backend exchange in a
  trace, like every other body.

The backend's side of a request is recorded only while tracing is on.

## 1.3.17 (2026-12-05)

- **A GET your backend serves on POST.** Callers send a plain `GET` with query parameters;
  the Transform policy forwards it as a `POST` (or `PUT`, `PATCH`) and builds the JSON body
  from the query with a short program. The body is built from the request as the caller sent
  it, so the same policy can then take those parameters off the backend's URL. See
  [Transforming requests and responses](https://apinx.io/docs/guides/transformations/).
- **Backends that take a username and password.** Backend authentication has a new
  **Request: basic**: the gateway sends a service account as HTTP Basic on every request, with
  no token endpoint. The password is stored encrypted and is absent from exports, the audit
  and traces. See
  [Authenticating to a backend](https://apinx.io/docs/guides/backend-authentication/).
- **Preview against a sample** shows the method the backend receives, and starts a transform
  that builds a body from a `GET` with a query.
- A new sample in the manual puts the two together: two partner applications with Apinx
  access tokens, a rate limit for each, a `GET` turned into a `POST` with Basic credentials,
  and a 30-second timeout. See
  [YAML samples](https://apinx.io/docs/guides/yaml-samples/).
- Backend authentication no longer refuses **Allow HTTP** beside an `https://` token address.

## 1.3.15 (2026-11-27)

- **Apinx Cloud: each plan sets the largest request.** One call may send up to 1 MB on the
  Free plan and 25 MB on Enterprise; a larger one is answered `413 APX-SAAS-0086`. The count
  is of the bytes sent, whether or not the caller declared a length, and of the whole call: a
  gRPC client stream is one call, however long it lasts. **Subscription** shows your
  organization's number as **Largest request**; write to us if you need more. See
  [gRPC](https://apinx.io/docs/guides/grpc/).
- **Bytes in counts every upload.** A body sent without a declared length (a chunked upload,
  any gRPC call) was recorded as 0 bytes; analytics, the access log and traces now show what
  was sent.
- **gRPC behind nginx:** the
  [Linux deployment page](https://apinx.io/docs/operations/deploy-linux/) gives gRPC calls an
  upstream block of their own. With one block for REST and gRPC, nginx mixed their
  connections and calls failed at random once both kinds of traffic arrived. Apinx Cloud's
  edge is set up the same way.
- A request body refused for its size while it is being sent is answered 413, and no longer
  counts against the backend that was receiving it.
- The manual's page on AI models links `llms.txt`, `llms-full.txt` and `llms-yaml.txt`
  directly.

## 1.3.14 (2026-11-25)

- **A video library in the manual.** Six narrated videos with subtitles on the new
  [Videos](https://apinx.io/docs/getting-started/videos/) page: your first API, transforming
  requests and responses, policies, products and plans, using the manual with an AI
  assistant, and a tour of the manual. Each one also plays on the page it teaches, and the
  home page and the console's Overview link to the Videos page.
- **The manual for AI assistants:** every page has **Copy for AI**, and the whole manual is
  published as `llms.txt`, `llms-full.txt` and `llms-yaml.txt` for an assistant to read. See
  [Using the manual with an AI model](https://apinx.io/docs/guides/ai-models/).
- The console says "operation" everywhere, the policy catalogue too.
- **Try it** shows the response headers.
- The trace says "Answered by" when a policy answers a call itself, such as a cache hit or a
  mock response.
- Policy code fields show JSON instead of `[object Object]`, and a new Transform policy opens
  empty, with **Insert example**.
- A product's subscribe form follows the product once it is published, and **Deployments**
  refreshes after an API is saved.

## 1.3.13 (2026-11-24)

- **Apinx Cloud: Enterprise starts when you send the transfer receipt.** The Enterprise invoice
  arrives by email with the bank details for the transfer, the reference to quote and the date
  to pay by, seven working days after it is issued. Reply with the transfer receipt and the
  plan is switched on the same working day, before the money arrives; it is confirmed when the
  payment arrives. If the payment has not arrived by the pay-by date, the organization may
  return to the plan it had, with everything it configured kept, and the invoice can still be
  paid afterwards.
- A redesigned invoice: one page with the amount, the bank details and what happens next, to
  print or save as a PDF from the **Subscription** screen.
- The Subscription screen shows where each invoice stands (due, receipt received, paid,
  overdue, not paid in time, cancelled), and says so while a plan is on ahead of its payment.
  See [Console screens](https://apinx.io/docs/reference/console-screens/#subscription).

## 1.3.12 (2026-11-23)

- **A jq program is held to what it returns and to what it holds:** its output takes at most
  four times `max_bytes`, or twice its input when that is more, and an output that repeats one
  array thousands of times is refused before it is written. What a program holds in memory at
  once is at most 128 times `max_bytes`. A global `match`, `scan` or `gsub` that would build
  more matches than fit is refused before it builds any. Ordinary transformations run as
  before. See [Transforming requests and
  responses](https://apinx.io/docs/guides/transformations/).
- Apinx Cloud: the programs of one organization may together hold four times what one may;
  when they do, a request is answered `503 APX-PL-0040` with `Retry-After`, and fits a moment
  later.

## 1.3.11 (2026-11-23)

- **Transformations keep to their time budget, call by call:** a single jq function (a sort,
  a search, a comparison, a merge, a regular expression) whose worst case cannot finish in the
  time the program has left is refused before it starts, as over the budget, and the error
  names the call. Ordinary transformations run as before; a program that needs more time can
  raise `time_budget`. See [Transforming requests and
  responses](https://apinx.io/docs/guides/transformations/).
- Regular expressions you write in threat protection, path rewrites, schema patterns and route
  header matches are checked against the length of the value before they run. A value too long
  for its pattern is refused with `413 APX-PL-0039` (threat protection and path rewrites),
  fails the pattern (schemas), or does not match (route headers).
- Apinx Cloud does not deploy a regular expression over 32 KB, or one whose counted repeats
  make it too large (`422 APX-SAAS-0085`). Patterns already deployed keep working.
- Threat protection's built-in command-injection check reads long headers and bodies faster,
  and jq's `match(…; "g")` and `delpaths` are faster on large values.

## 1.3.10 (2026-11-22)

- **A walkthrough video:** your first API on Apinx Cloud, step by step: a backend, two
  operations, an API key, a rate limit, a transformation, the same API as YAML, and its
  traffic. Nine minutes, narrated, with subtitles. On [apinx.io](https://apinx.io/#watch), in
  the manual's [Start here](https://apinx.io/docs/getting-started/), and on the console's
  Overview until you choose **Don't show again**.
- Apinx Cloud: a new Free organization's address ends in `-org` instead of `-dev`
  (`acme-org`). Existing addresses do not change. Overview shows Free organizations what
  Enterprise adds, and how to reach sales.
- Apinx Cloud: news about Apinx reaches registered users by email, with an unsubscribe link
  in every message, and one-click unsubscribe in mail apps that offer it.
- Apinx Cloud operators see when each organization's people last signed in.
- Fix: a second **Add route** no longer opens with the fields and policies of the route
  added before it.

## 1.3.9 (2026-11-16)

- **A redesigned manual:** tabs for Start, Learn, Build, Operate and Reference, with the guides
  grouped by subject; a landing page with three learning paths; every page marked as a
  tutorial, a how-to guide, a concept or a reference, and ending with related pages.
- Diagrams of the architecture, a request's journey, the policy levels and deployment, and
  annotated screenshots of the console.
- New page: [Architecture](https://apinx.io/docs/concepts/architecture/).

## 1.3.8 (2026-11-13)

- Apinx Cloud, Enterprise: each organization can send its **request logs** to its own tool
  over OpenTelemetry, through the same collector as its traces. One request in a hundred and
  every error by default; the caller's address only when you ask for it. Sending never delays
  a request.
- A request whose path is not valid UTF-8 no longer makes a batch of traces fail.
- New guide: [Traces, metrics and logs in your own tool](https://apinx.io/docs/guides/own-tool/).

## 1.3.7 (2026-11-12)

- Apinx Cloud, Enterprise: each organization can send its **request metrics** to its own
  collector, once a minute, with a status line that shows the last send and any failure.
- Trace export: a token entered on its own is sent as `Authorization: Bearer <token>`.
- Rotating the master key now moves every value sealed with it when the server starts.
- Apinx Cloud accepts more connections at once.

## 1.3.6 (2026-11-12)

- Apinx Cloud: editors, not only administrators, can change the trace export. The trace
  window is started from the Traffic page.

## 1.3.5 (2026-11-11)

- Apinx Cloud: Enterprise includes ten people and four months of analytics, at one price from
  the first year ([pricing](https://apinx.io/pricing)). The plan card shows the console
  address and the gateway address.
- The website and the [benchmarks](https://apinx.io/docs/about/benchmarks/) carry the current
  measurements: 78,560 requests per second on a plain route on one 12-core desktop.
- Fixes from a review of the whole product.

## 1.3.3 (2026-11-11)

- **A faster request path:** a verified JWT is remembered until it expires, policies with the
  same issuer share one key set, and several callers missing the same cache entry cause one
  call to the backend.
- Every request is recorded in the access log and the analytics, however it ended.
- jq programs have limits on recursion, nesting and program depth.
- In a cluster, rotating the data key is safe while instances restart one by one: the
  previous key is kept for a day.
- Apinx Cloud: each organization has a ceiling on its requests in flight and on the request
  bodies it holds at once, so one organization cannot crowd out the others.
- Fixes: a crash on one kind of refused request, and a caller that disconnects is no longer
  counted as a failure of the shared counters.

## 1.3.2 (2026-11-07)

- Apinx Cloud: a console session stays with the browser and the network that signed in.
  **Your sessions** lists them and ends any of them, and a few risky actions ask for a code
  sent to your email first.
- A capacity view shows whether the server is turning connections away.

## 1.3.1 (2026-11-06)

- Apinx Cloud: a database migration that 1.3.0 could not apply on PostgreSQL now applies.
  Nothing changes on premises.

## 1.3.0 (2026-11-06)

- **Request validation:** the new `validate` policy checks bodies, query parameters, headers
  and path parameters against JSON Schema. An OpenAPI import keeps its schemas and binds them
  for you; a request that does not match is refused with every violation named.
- **OpenTelemetry:** one span per request to your collector over OTLP (gRPC or HTTP), every
  policy step and backend attempt on it, the caller's `traceparent` continued and passed on to
  your backends, and the trace ID on each access log line. In Apinx Cloud each organization
  sends its traces to its own collector.
- **Logs to your tools:** the access log goes straight to Grafana Loki, Elasticsearch or
  OpenSearch, Seq, a syslog server, or any TCP collector (Vector, Fluent Bit, Logstash), on a
  queue that never delays a request. A Grafana dashboard for the Loki log ships with
  on-premises releases.
- **Weighted canary:** send a share of a route's traffic to a second upstream, with a header
  your testers use to pin either side and a fallback to the stable side.
- **Compression:** the `compress` policy answers with gzip or Brotli when the caller accepts
  it.
- **Analytics:** period chips (last hour to last 30 days, or your own), key figures against
  the previous period, a traffic chart you zoom by dragging, and a sortable operations table.
- The request inspector can be shared across instances through Redis, so a cluster shows one
  list of traces.
- **Security:** sign-in is throttled per client address across accounts; JWT key sets reject
  RSA keys under 2048 bits, cap the keys they accept and the clock skew they allow; OIDC
  sign-in fails closed without an asymmetric algorithm; HSTS on a secure console; TLS by
  default to a PostgreSQL server on another host; a connection cap on every listener; query
  parameters that carry credentials are masked in traces. In Apinx Cloud, WebSocket backends
  pass the same address checks as every other connection, and secret references are refused.
- **Performance and memory:** a lighter request path, one Redis round trip per Cloud request
  for its plan, analytics merged in the database, a separate queue per telemetry sink, a
  faster SOAP decoder and leaner service callouts. In Apinx Cloud, idle organizations release
  their connections.
- Apinx Cloud: Enterprise bursts up to 2,000 calls a second, and an introductory price for
  the first year ([pricing](https://apinx.io/pricing)).
- New guides: [Grafana and other tools](https://apinx.io/docs/guides/integrations/) and
  [Authentication at a glance](https://apinx.io/docs/concepts/authentication/).

## 1.2.2 (2026-10-30)

- API health lists only the APIs in trouble, and the health grid fits the page.
- Search an API's operations by name or path on its Develop tab.

## 1.2.1 (2026-10-30)

- Analytics keep the exact status of every error, with one filter bar and one Errors section
  by status.

## 1.2.0 (2026-10-29)

- **Access tokens issued by Apinx:** applications get client IDs and secrets beside their API
  keys and trade them for access tokens (OAuth 2 client credentials), with refresh tokens that
  rotate on every use, reuse detection, sessions you list and revoke, and a signing key per
  environment rotated with an overlap. The `oauth2` policy accepts them.
- Authentication policies bound together are alternatives: a request needs one credential
  that one of them accepts.
- A Postman collection that uses client credentials against the gateway is imported with the
  `oauth2` policy.
- Dashboards show errors by status code, with 5xx in red. A version without a label can be
  given one.

## 1.1.13 (2026-10-28)

- Speed has its own colours in analytics: slow is orange, red is kept for errors.

## 1.1.12 (2026-10-27)

- API health per operation: the worst operations first, and each error with its operation.

## 1.1.11 (2026-10-27)

- **What is wrong with my APIs:** the Analytics page ranks APIs by trouble, with a health grid
  over time, performance by speed band (1, 2 and 4 seconds) and errors with since when.
- The APIs page shows a card per API.

## 1.1.10 (2026-10-27)

- Apinx Cloud: a cache purge clears the environment's own cache, and an organization's
  environments share one cache budget.

## 1.1.9 (2026-10-27)

- **SOAP backends as JSON APIs:** the `soap` policy builds the envelope from the caller's
  JSON, decodes the answer to JSON and turns a fault into a coded error. Import a WSDL and the
  API, its operations and their templates are proposed for you to review.
- A release that compiles a draft differently can still be deployed.

## 1.1.8 (2026-10-27)

- **Products offer chosen operations** of an API, and tags beside each API and operation say
  who can call it.
- A rate limit bound on an API counts its operations together; bound on one operation, that
  operation alone.
- A changed listener takes over the open socket, so no connection is refused.
- Lower cost per request, and fixes from an architecture review.

## 1.1.7 (2026-10-26)

- Operations can be switched off, and the Operations tab lists the paths each catch-all
  served.

## 1.1.6 (2026-10-25)

- The assistant's **Insert into editor** takes only a whole definition of the same kind. Part
  of one is offered as **Copy** instead.
- The recommended global defaults start the size limit at 1 MB, so they save as suggested.

## 1.1.5 (2026-10-24)

- The assistant can use Claude Sonnet or Claude Haiku, chosen per task.

## 1.1.4 (2026-10-24)

- New policies: `forward` (an allow-list of what reaches the backend) and `mock-response`
  (answer without a backend).
- Composed service callouts, and route **mirroring** to send a copy of traffic to a second
  backend.
- Rate-limit and quota counters survive a publish.
- **File mode** (`apinx gateway run`) reads `${NAME}` and `${NAME:-default}` from the
  environment.
- A configuration audit of who changed what.
- A lower cost per request, and 256 idle connections kept per backend target.

## 1.1.3 (2026-10-23)

- On and off settings in the console are switches.

## 1.1.2 (2026-10-23)

- Fixes to saving plans in the console.

## 1.1.1 (2026-10-23)

- Internal errors are logged with their request ID.
- Sign-in fix for accounts with no organization (Cloud).

## 1.1.0 (2026-10-23)

- **The console assistant:** answers about Apinx, drafts YAML and jq you apply, walk-throughs,
  field help and history. On premises it uses your own Claude API key; it never sees your
  traffic or your secrets.
- **Postman collection import** (v2.0 and v2.1): each request becomes an operation, the
  collection's auth a suggested policy. Keys, tokens and passwords are never imported.

## 1.0.13 (2026-10-22)

- The Needs attention card refreshes itself and gives the last error to the minute.
- Cloud: API keys are loaded after a restart.

## 1.0.12 (2026-10-22)

- **Security:** API keys are scoped to their organization and environment.
- The Needs attention card covers the last 24 hours in plain sentences.
- Faster analytics writes and lighter Overview polling. Components moved to **Admin › About**.

## 1.0.11 (2026-10-21)

- The new Apinx brand across the console and documentation.

## 1.0.10 (2026-10-21)

- Plan rules are checked when an upstream is saved.
- Backend health in the request inspector and the console, with the reason a target is out.

## 1.0.9 (2026-10-21)

- The `jwt` policy discovers its keys from the issuer (OpenID Connect discovery).

## 1.0.8 (2026-10-20)

- **Service callouts:** call other backends before or after the main one, in parallel, and
  stitch their answers into one body.
- Go 1.27.2 security update.
- A failed step in the console leaves nothing half-saved. A dark-mode YAML editor.

## 1.0.4 to 1.0.7 (2026-10-10)

- **Environments:** separate addresses with their own APIs, selected with the
  `X-Apinx-Environment` header.

## 1.0.3 (2026-10-10)

- Applications compared side by side in analytics.
- The WebSocket connection cap applies across instances. The node name is on every log line.

## 1.0.2 (2026-10-10)

- **gRPC pass-through**, unary and streaming, with `grpc://` targets, the gRPC health probe
  and the gRPC status in traces and analytics.
- WebSocket on by default for new routes.

## 1.0.1 (2026-10-09)

- Distributed tracing, multi-factor sign-in for the console, documentation and screenshot
  updates.

## 1.0.0 (2026-10-09)

- First release: the gateway, Admin API and console in one binary, with SQLite or PostgreSQL,
  clustering, products and plans, revisions and rollback, the request inspector and analytics.
