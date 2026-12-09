# New Relic APM agents (native and hybrid) through Pipeline Control Gateway: findings

Last updated: 2026-12-09
Environment: fork `gainskills/opentelemetry-demo`, branch `experiment/run`, local
`docker-desktop` cluster, Pipeline Control Gateway (PCG) Helm chart and image **3.2.2**,
New Relic account 7872735.

## Summary

| Question | Answer | Basis |
|---|---|---|
| Do native APM agents work through PCG? | **Yes.** All 4 languages send spans, logs and metrics through PCG over TLS | [Live] §5 |
| Do transaction traces and SQL traces arrive through PCG? | **Not from .NET, nor from Java with `simple_compression=true`.** PCG fails to parse these payloads when they are sent as inline JSON and drops them. Java with the default setting works | [Live] [Src] §6 |
| Do hybrid APM agents work through PCG? | **No** under the acceptance criterion. Spans and logs arrive, but OTel metrics are sent as OTLP to the same host and PCG rejects them (HTTP 501) | [Live] .NET; [Src] Java, Node.js. §4, §5 |
| Can an OTel Collector or NRDOT replace PCG for APM agents? | **No.** Neither implements the New Relic agent protocol | [Src] §4 |
| Which PCG version is needed? | **3.2.1 or later.** 2.5.0–3.2.0 record APM span events with the gateway receive time instead of the span start time. 3.2.2 is deployed and the fix is verified for all 8 workloads | [Doc D12] [Live] §6 |
| Is standalone PCG billed? | **Not verified.** PCG is metered on ingress bytes; the docs do not address standalone mode | [Doc D6] §7 |

## How to read this document

Every finding carries one evidence label.

| Label | Meaning |
|---|---|
| **[Doc]** | New Relic documentation; see [References](#references) |
| **[Src]** | Agent or collector source code at a pinned commit; see [References](#references) |
| **[Live]** | Observed on the demo cluster or in New Relic (account 7872735) on the date above |
| **[Not verified]** | Open question; the claim it belongs to is named |

Acceptance criterion: a routing option counts as **working only if spans, logs and
metrics all arrive**. If any one signal is lost, the option is **not working**.

## 1. Terms

| Term | Meaning |
|---|---|
| **Native agent** | New Relic APM agent with `NEW_RELIC_OPENTELEMETRY_ENABLED` unset or `false` (the default [Doc D1]) |
| **Hybrid agent** | The same agent with `NEW_RELIC_OPENTELEMETRY_ENABLED=true`: it also captures telemetry created through OpenTelemetry (OTel) APIs [Doc D1]. In this demo the flag is the only difference between a native and a hybrid workload |
| **New Relic protocol** | New Relic's proprietary agent protocol (`preconnect`, `connect`, then data calls) [Src S13] |
| **NR SaaS** | New Relic's hosted endpoints |
| **PCG** | Pipeline Control Gateway: runs in your infrastructure and receives telemetry "from OTLP and New Relic proprietary sources" [Doc D7] |
| **OTel Collector** | Upstream OpenTelemetry Collector (core/contrib) |
| **NRDOT** | New Relic's distribution of the OTel Collector [Doc D9] |

## 2. What hybrid mode changes [Doc D1]

With OTel API support enabled the agent can "Capture spans, traces, metrics, and logs
created using OpenTelemetry APIs". New Relic instrumentation keeps working.

| Agent | Min version | Traces API | Metrics API | Logs API |
|---|---|---|---|---|
| Java | 9.1.0 | Yes | Yes | Yes |
| Node.js | 13.13.0 | Yes | Yes | Yes |
| .NET | 10.49.0 | Yes | Yes | Existing logging integration |
| Python | 11.5.0 | Yes | "Not yet supported" | Existing `logging` support |

- Java: the application must add the OTel SDK dependencies; OTel bytecode auto-instrumentation is not detected [Doc D1].
- .NET: "Traces and Metrics are both enabled by default when OpenTelemetry support is enabled" and OTel metrics "may increase dimensional metric ingest costs" [Doc D1].
- No agent documents a separate destination for OTel data [Doc D1–D5]. Python's `otlp_host` / `otlp_port` [Doc D2] apply only to the agent's own dimensional metrics and ML events [Src S11, S12].

## 3. How a hybrid agent transmits each signal [Src]

| Agent | OTel spans | OTel logs | OTel metrics |
|---|---|---|---|
| Java | Agent replaces the SDK tracer builder (`NRTracerBuilder`) and records New Relic spans [S1] | Agent replaces the logger builder (`NRLoggerBuilder`) and creates New Relic log events [S2, S4] | Agent configures the OTel SDK: `otel.metrics.exporter=otlp`, traces and logs exporters `none`, endpoint `https://<host>:443` [S3] |
| Node.js | Agent registers its own global `TracerProvider` with only its own span processor [S6] | Agent registers its own `LoggerProvider` with a `NoOpExporter`; records become New Relic log events [S7] | OTLP exporter posts to `https://${config.host}:${config.port}/v1/metrics` [S5] |
| .NET | `ActivityListener` [S10]; span events also need distributed tracing enabled [S19] | n/a (§2) | OTLP to the agent's collector host and port, path `/v1/metrics` [S8], header `api-key` [S9] |
| Python | Agent replaces the provider passed to `set_tracer_provider` [S15] | n/a (§2) | n/a (§2) |

Consequences:
- OTel spans and logs travel with the other APM data over the New Relic protocol [S1–S4, S6, S7, S15].
- OTel metrics go over **OTLP/HTTP `/v1/metrics` to the same host** as the New Relic protocol traffic (Java: port 443; Node.js and .NET: the configured port) [S3, S5, S8].
- Node.js and .NET create the OTel metrics exporter only after a successful New Relic connect [S5, S16]. Java waits up to one minute for the connect response [S3].
- .NET: with OTel metrics enabled the agent disables its EventListener samplers (`GCSamplerNetCore`, `ThreadStatsSampler`) [S14; Live].

### 3.1 Your own OTel exporter next to the agent

Out of scope for the decision; recorded for completeness.

| Agent | Finding | Evidence |
|---|---|---|
| Java | If the user sets `otel.exporter.otlp.endpoint`, the agent "will not autoconfigure the SDK" [S3]; spans still reach the SDK span processors [S4a] and log records are "still emitted to its configured destination" [S4]. Result: spans and logs are sent twice | [Src] |
| Node.js | Agent owns the global tracer, logger and meter providers [S5–S7] | [Src] |
| Python | Agent replaces the user's tracer provider [S15] | [Src] |
| .NET | Whether a separately registered OTel SDK also receives the same Activities and metrics | [Not verified] (open item 5) |

## 4. Destinations for a hybrid agent

| Destination | New Relic protocol | OTLP `/v1/metrics` on the agent's host:port | Evidence |
|---|---|---|---|
| **PCG** | Yes: `nrproprietaryreceiver`, service port 443 → 8080 with TLS in this demo | **No.** PCG logs `Invalid API path` for `/v1/metrics` and returns 501. Its OTLP receiver listens on 4317/4318 | [Doc D7], `k8s/helm/nr-pipeline-control-gateway.yaml`, [Live] |
| **OTel Collector (contrib)** | No: none of the 113 receivers implements it | Has an OTLP receiver | [Src S17] |
| **NRDOT** | No: no New Relic protocol receiver in any distribution | Has `otlpreceiver` | [Src S18] |
| **NR SaaS** | Yes | Agents send OTel metrics to the APM collector host by default [S3, S5, S8]; New Relic's OTLP docs list only `otlp.nr-data.net` endpoints [Doc D8] | [Not verified] (open item 1) |

## 5. Results on the demo cluster [Live]

All 8 workloads (Python, Node.js, Java, .NET × native, hybrid) send to
`pipeline-control-gateway.newrelic.svc.cluster.local:443` over TLS with the demo CA.

| Check | Result |
|---|---|
| Agent connect | 8/8 log a successful connect to PCG (`scripts/validate-pcg-apm.sh`) |
| TLS | Certificate verifies against the demo CA (`ssl_verify_result=0`) |
| Spans in New Relic | All 8 apps have traces with both a root span and a Transaction (§6) |
| Logs in New Relic | Java, Python, .NET (native and hybrid) arrive. Node.js forwards none: the test app logs with `console`, which the agent does not instrument (it supports winston, pino, bunyan) [Src `lib/subscribers/`]. Kept as is |
| PCG drop filter (`/healthz`) | PCG dropped 251 spans and 937 logs (`otelcol_processor_filter_*_filtered`); New Relic shows 0 healthz spans |
| PCG counters | 0 refused spans; 1 refused log record (non-permanent send failure, no error logged) |
| .NET hybrid OTel metrics | Rejected: agent logs `OTLP export failed with status 501 (NotImplemented)`; PCG logs `Invalid API path` `/v1/metrics` |
| .NET hybrid, flag only | Agent logs that the EventListener samplers are disabled, so the env flag alone enables hybrid mode |
| TransactionTrace, SqlTrace (native .NET and Java) | .NET: 0 TransactionTrace and 0 SqlTrace. Java with default `simple_compression` (2026-12-08): 12 TransactionTrace in 1 hour, no PCG errors. Java with `simple_compression=true` (2026-12-09): PCG logs the same TransactionTrace error as .NET (§6) |

Which hybrid workloads produce OTel signals with the flag only (no OTel code in the apps):

| Workload | OTel signals | Evidence |
|---|---|---|
| Python | None: no `opentelemetry` packages installed | [Live] `pip list` |
| Node.js | None: no OTel API calls | `k8s/apm-test-apps.yaml` |
| Java | None: only `newrelic.jar` and `newrelic-api.jar`; the OTel SDK dependencies [Doc D1] are absent | `k8s/apm-test-apps.yaml` |
| .NET | Runtime and ASP.NET Core meters as OTel metrics | [Live] |

So with the flag only, Python, Node.js and Java hybrid behave like native. .NET hybrid
is the only workload that exercises the OTel metrics path.

Agent versions are not pinned (`pip install newrelic`, `npm install newrelic`, Java
`current`, `dotnet add package NewRelic.Agent`). Recorded: .NET 10.58.0 (2026-12-07),
Java 9.6.0 (2026-12-08), Python 13.6.1 (earlier run). The Node.js version was not recorded.

### Result per routing option (acceptance criterion applied)

| Hybrid agent's `NEW_RELIC_HOST` | Spans | Logs | OTel metrics | Result |
|---|---|---|---|---|
| PCG | Yes [Live] | Yes [Live] | **Rejected (501)** [Live] for .NET; Java and Node.js use the same host [Src S3, S5] but no workload emits OTel metrics (open item 4) | **Not working** |
| OTel Collector or NRDOT | No | No | No | **Not working** [Src S5, S13, S16–S18] |
| NR SaaS | — | — | — | **Not evaluated** (open item 1) |

A path-routing proxy in front of PCG (`/v1/metrics` to an OTLP receiver) was considered
and set aside: it adds a component with its own TLS for one stream. Not built or tested.

## 6. PCG 3.2.2

### Release notes [Doc D12]

| Version | Date | Relevant content |
|---|---|---|
| 3.2.0 | Nov 5 | Embedded collector v0.156.0 → v0.164.0; Go 1.26; fixes HTTP 413 for APM payloads over about 1 MiB (accepts up to 30 MiB); security updates |
| 3.2.1 | Nov 16 | Fixes "span events from APM agents were recorded with the time the gateway received them instead of the span's start time"; fixes the Python agent's JSON decoding error on every harvest; security update |
| 3.2.2 | Dec 1 | `pcg_backpressure` `cpu_sustain_samples`; OTLP/HTTP returns retryable 503 during backpressure instead of 200 with a drop; Iceberg exporter fix; New Relic proprietary receiver unchanged |

### Verified fixes [Live]

- **Span start time.** For every trace with a root span (`nr.entryPoint`) and a
  Transaction, the timestamp gap is 0 ms for all 8 workloads (193 traces, 5-minute window
  after the rollout):
  ```
  SELECT count(*) AS 'traces', max(gap) AS 'max_gap_ms' FROM (FROM Span, Transaction SELECT count(*) AS n, max(timestamp)-min(timestamp) AS gap WHERE appName LIKE 'apm-%' AND (nr.entryPoint IS true OR eventType() = 'Transaction') FACET appName, traceId LIMIT MAX) WHERE n = 2 FACET appName SINCE 5 minutes ago
  ```
  The behaviour on 2.5.0 was not measured; the bug is documented in [Doc D12].
- **Python JSON decoding error.** 0 occurrences in both Python pods.

### Known issue: transaction traces and SQL traces sent as inline JSON are dropped [Live] [Src]

PCG rejects these payloads in `nrproprietaryreceiver`, before any processor runs. Seen on
3.2.2 here and on 3.2.1 in a production gateway. Not listed in [Doc D12].

| Payload | PCG error | Receiver frame |
|---|---|---|
| `transaction_sample_data` | `invalid TraceDetails type: expected string, got []interface {}` | `TransactionTraceDataTransformer.Unmarshal`, `transactionTraceDataTransformer.go:326` |
| `sql_trace_data` | `params must be a string` | `SqlTraceDataTransformer.Unmarshal`, `sqlTraceDataTransformer.go:221` |

Cause: the .NET agent always sends the trace details as an inline JSON array and the SQL
params as an inline JSON object [S21, S22]. The receiver accepts only the base64
compressed string form, which other agents send by default. The Java agent sends the
inline form only with `simple_compression=true` [S23]. The .NET agent has no setting to
change this. Workaround: send .NET apps directly to New Relic; PCG rules then do not apply
to them. Keep `simple_compression` at its default for Java apps sent through PCG.

| Agent | Inline JSON | Result through PCG 3.2.2 |
|---|---|---|
| .NET 10.58.0 | Always | Both errors above (`NewRelic-DotNetAgent/10.58.0.0`) |
| Java 9.6.0, `simple_compression` default (false) | No | Transaction traces arrive, no errors |
| Java 9.6.0, `simple_compression=true` | Yes | `invalid TraceDetails type` at the same frame (`NewRelic-JavaAgent/9.6.0`). SQL traces not tested: the app makes no SQL calls |

Check (account 7872735; `TransactionTrace` and `SqlTrace` have no `appName`, so filter on
`entity.guid`; the GUIDs are apm-dotnet-native and apm-java-native). Both entities show 0
while the issue exists:

```
FROM SqlTrace, TransactionTrace SELECT count(*) WHERE entity.guid IN ('Nzg3MjczNXxBUE18QVBQTElDQVRJT058NTE0NzQ4NDg3', 'Nzg3MjczNXxBUE18QVBQTElDQVRJT058NTE0NzQ3MjE5') FACET eventType(), entity.guid SINCE 1 hour ago
```

### Changes not mentioned in the release notes

Found by comparing 2.5.0 and 3.2.2 charts, image configs and Go build info:

| Change | Effect on this deployment |
|---|---|
| Second binary `/pipeline-control-gateway-api` and exposed port `13134` | None: the entrypoint is still `/pipeline-control-gateway` and nothing uses 13134. Purpose [Not verified] (open item 6) |
| New components compiled in: `icebergexporter`, `meteringextension`, `pcgbackpressureprocessor`, `backpressureregistry`, `jsonparserprocessor`, `attributekeylengthvalidator`, `attributeprefixremover`, `routingconnector`; AWS, GCP, Azure and OCI SDKs (dependencies 375 → 444) | None configured; startup log shows only the configured `healthcheck` extension |
| Major version 2 → 3 without a breaking-change note | Chart `values.yaml` differs only in `image.tag`; templates are identical |
| Agent Control definitions (`.fleetControl/`): schema 0.1.0 → 1.0.0; config mode requires Agent Control ≥ 1.16.1 | Agent Control path only (out of scope) |

### Operating notes

- The chart reads `deployment.resources`; a top-level `resources:` key is ignored and the
  pod falls back to the chart default (2Gi request). This demo sets 512Mi / 1Gi under
  `deployment:`; measured RSS is about 80 MB.
- Upgrade with the values file plus the installer's `--set` flags. `helm upgrade
  --reuse-values -f <values>` rendered the values file's `null` component deletions as
  empty components (`otlp/exporter: null` and others) and the gateway exited with
  `invalid configuration`.
- Applying `k8s/apm-test-apps.yaml` directly resets ConfigMap `apm-test-config` to its
  SaaS defaults. Re-run the installer, or apply only the Deployments you changed.

## 7. Cost

| Topic | Finding | Evidence |
|---|---|---|
| PCG pricing | "Pipeline Control is sold as part of the Advanced Compute SKU", charged in aCCUs | [Doc D6] |
| What PCG meters | "Data volume received at gateway endpoints (measured in uncompressed bytes)", "Charged regardless of what processing is applied or whether data is dropped" | [Doc D6], [Doc D10] |
| Ingest | Data not dropped and stored in NRDB is billed separately as GB Ingested | [Doc D6], [Doc D11] |
| Hybrid .NET metrics | "may increase dimensional metric ingest costs" | [Doc D1] |
| Standalone PCG (license key only) is billed | [Not verified] (open item 2) | — |
| Debug logs | Drops at PCG are still metered at ingress. This demo limits debug logs at the source: .NET denies `debug,trace` (`NEW_RELIC_APPLICATION_LOGGING_FORWARDING_LOG_LEVEL_DENYLIST`); Java enables `FINE` only for the app logger (a root-level `FINE` sent about 3,600 JDK log records per minute per pod) | [Live] |

## 8. Implemented in this repository

- `k8s/helm/nr-pipeline-control-gateway.yaml`: PCG chart 3.2.2; `nrproprietaryreceiver`
  on 443 → 8080 with TLS from Secret `pcg-tls`; resources under `deployment:`.
- `scripts/install-k8s.sh`, `cli/pcg_tls.go`: create a demo CA and leaf certificate in
  Secret `pcg-tls` (namespace `newrelic`) and publish the CA as ConfigMap `pcg-ca`
  (namespace `opentelemetry-demo`). Rotation procedure: `README.md`, section "Pipeline
  Control Gateway TLS".
- `k8s/apm-test-apps.yaml`: 8 workloads; native and hybrid differ only in
  `NEW_RELIC_OPENTELEMETRY_ENABLED`. Each trusts the demo CA and exits at startup if a
  configured CA bundle is missing. .NET sets `NEW_RELIC_DISTRIBUTED_TRACING_ENABLED=true`
  because its minimal `newrelic.config` leaves distributed tracing, and so span events,
  off [Src S19]. `apm-dotnet-native` and `apm-java-native` lower the transaction trace
  threshold to 100 ms so the 400 ms `/api/slow` produces traces; `apm-dotnet-native` also
  records a datastore segment with SQL text in `/api/slow` so it produces a SQL trace, and
  `apm-java-native` sets `simple_compression=true` so it sends inline JSON (§6 known
  issue). Remove that flag to get a working Java control.
- `scripts/validate-pcg-apm.sh`: TLS handshake (pod log based), per-workload connect and
  TLS errors, PCG receiver and exporter counters.
- Limitation: TLS is configured for standalone PCG only, not for PCG managed by Agent
  Control.

## 9. Open items

| # | Question | Belongs to | Can change a conclusion? | Next step |
|---|---|---|---|---|
| 1 | Does NR SaaS accept OTLP `/v1/metrics` on the APM collector host? | §4, §5 NR SaaS row | Yes: decides whether hybrid works direct to SaaS | Run a hybrid workload against SaaS and check for OTLP export errors and the .NET runtime metrics in NRDB |
| 2 | Is standalone PCG metered? | §7 | Yes, for cost | Check `NrConsumption` / `NrMTDConsumption` for Pipeline Control; ask the New Relic account team |
| 3 | Will PCG accept OTLP on the `nrproprietaryreceiver` port? | §4 PCG row | Yes: would make hybrid work through PCG | Feature request to New Relic |
| 4 | Java and Node.js hybrid OTel metrics through PCG | §5 PCG row | No: same host:port as .NET per source | Needs a workload that emits OTel metrics |
| 5 | .NET: does a separately registered OTel SDK receive the same data? | §3.1 | No (out of scope) | Test with an OTel SDK exporter next to the agent |
| 6 | Purpose of `pipeline-control-gateway-api` and port 13134 | §6 | No | Ask New Relic |
| 7 | When will PCG accept inline JSON trace payloads (.NET, Java with `simple_compression=true`)? | §6 known issue | Yes: .NET traces through PCG | Support ticket to New Relic; after an upgrade, run the §6 check |
| 8 | Production-only PCG errors for .NET 10.58.0: `Failed to unmarshal stack trace` (`unexpected EOF`), `Failed to un-marshal catGUID`, `rawMessages does not contain enough elements`. Not reproduced here | §6 known issue | No | Included in the ticket to New Relic |

## References

### New Relic documentation (retrieved 2026-09-28 and 2026-12-07)

- **D1** OpenTelemetry API support in New Relic agents: https://docs.newrelic.com/docs/apm/agents/manage-apm-agents/opentelemetry-api-support/
- **D2** Python agent configuration, Hybrid agent settings: https://docs.newrelic.com/docs/apm/agents/python-agent/configuration/python-agent-configuration/#otel-settings
- **D3** Java agent configuration, OpenTelemetry: https://docs.newrelic.com/docs/apm/agents/java-agent/configuration/java-agent-configuration-config-file/#opentelemetry
- **D4** .NET agent configuration: https://docs.newrelic.com/docs/apm/agents/net-agent/configuration/net-agent-configuration/
- **D5** Node.js agent configuration, OpenTelemetry: https://docs.newrelic.com/docs/apm/agents/nodejs-agent/installation-configuration/nodejs-agent-configuration/#opentelemetry
- **D6** Pipeline Control costs: https://docs.newrelic.com/docs/new-relic-control/pipeline-control/costs/
- **D7** Pipeline Control gateway overview: https://docs.newrelic.com/docs/new-relic-control/pipeline-control/gateway/overview/
- **D8** New Relic OTLP endpoint: https://docs.newrelic.com/docs/opentelemetry/best-practices/opentelemetry-otlp/
- **D9** New Relic Distributions of the OpenTelemetry Collector: https://docs.newrelic.com/docs/opentelemetry/nrdot/nrdot-collector/
- **D10** Pipeline Control overview: https://docs.newrelic.com/docs/new-relic-control/pipeline-control/overview/
- **D11** How New Relic pricing works: https://docs.newrelic.com/docs/accounts/accounts-billing/new-relic-one-pricing-billing/new-relic-one-pricing-billing/
- **D12** Pipeline Control Gateway release notes: https://docs.newrelic.com/docs/release-notes/pipeline-control-gateway-release-notes/ (v3.2.0: https://docs.newrelic.com/docs/release-notes/pipeline-control-gateway-release-notes/pipeline-control-gateway-3-2-0/, v3.2.2: https://docs.newrelic.com/docs/release-notes/pipeline-control-gateway-release-notes/pipeline-control-gateway-3-2-2/)

### Source code (pinned commits)

Java agent, `newrelic/newrelic-java-agent@08b5f650a5e2cc9ec49f48b1dd2ccd45659933d2`,
module `instrumentation/opentelemetry-sdk-extension-autoconfigure-1.28.0/src/main/java/io/opentelemetry/sdk/`:
- **S1** `trace/SdkTracerProvider_Instrumentation.java#L31`: https://github.com/newrelic/newrelic-java-agent/blob/08b5f650a5e2cc9ec49f48b1dd2ccd45659933d2/instrumentation/opentelemetry-sdk-extension-autoconfigure-1.28.0/src/main/java/io/opentelemetry/sdk/trace/SdkTracerProvider_Instrumentation.java#L31
- **S2** `logs/SdkLoggerProvider_Instrumentation.java#L31`: https://github.com/newrelic/newrelic-java-agent/blob/08b5f650a5e2cc9ec49f48b1dd2ccd45659933d2/instrumentation/opentelemetry-sdk-extension-autoconfigure-1.28.0/src/main/java/io/opentelemetry/sdk/logs/SdkLoggerProvider_Instrumentation.java#L31
- **S3** `autoconfigure/OpenTelemetrySDKCustomizer.java#L52-L114`: https://github.com/newrelic/newrelic-java-agent/blob/08b5f650a5e2cc9ec49f48b1dd2ccd45659933d2/instrumentation/opentelemetry-sdk-extension-autoconfigure-1.28.0/src/main/java/io/opentelemetry/sdk/autoconfigure/OpenTelemetrySDKCustomizer.java#L52-L114
- **S4** `logs/NRLogRecordBuilder.java#L115-L144`: https://github.com/newrelic/newrelic-java-agent/blob/08b5f650a5e2cc9ec49f48b1dd2ccd45659933d2/instrumentation/opentelemetry-sdk-extension-autoconfigure-1.28.0/src/main/java/io/opentelemetry/sdk/logs/NRLogRecordBuilder.java#L115-L144
- **S4a** `trace/NRSpanBuilder.java#L96`: https://github.com/newrelic/newrelic-java-agent/blob/08b5f650a5e2cc9ec49f48b1dd2ccd45659933d2/instrumentation/opentelemetry-sdk-extension-autoconfigure-1.28.0/src/main/java/io/opentelemetry/sdk/trace/NRSpanBuilder.java#L96

Node.js agent, `newrelic/node-newrelic@918ef55ea3d1877c42912c6a464673dcc6aa159c`:
- **S5** `lib/otel/metrics/index.js#L114-L142`: https://github.com/newrelic/node-newrelic/blob/918ef55ea3d1877c42912c6a464673dcc6aa159c/lib/otel/metrics/index.js#L114-L142
- **S6** `lib/otel/traces/index.js#L21-L28`: https://github.com/newrelic/node-newrelic/blob/918ef55ea3d1877c42912c6a464673dcc6aa159c/lib/otel/traces/index.js#L21-L28
- **S7** `lib/otel/logs/index.js#L37-L47`: https://github.com/newrelic/node-newrelic/blob/918ef55ea3d1877c42912c6a464673dcc6aa159c/lib/otel/logs/index.js#L37-L47
- **S13** `lib/collector/api.js#L500-L504`: https://github.com/newrelic/node-newrelic/blob/918ef55ea3d1877c42912c6a464673dcc6aa159c/lib/collector/api.js#L500-L504

.NET agent, `newrelic/newrelic-dotnet-agent@c7c4746bc24e93daecf954f57740ba840af954e3`, path `src/Agent/NewRelic/Agent/Core/`:
- **S8** `OpenTelemetryBridge/Metrics/MeterBridgeConfiguration.cs#L23`: https://github.com/newrelic/newrelic-dotnet-agent/blob/c7c4746bc24e93daecf954f57740ba840af954e3/src/Agent/NewRelic/Agent/Core/OpenTelemetryBridge/Metrics/MeterBridgeConfiguration.cs#L23
- **S9** `OpenTelemetryBridge/Metrics/OtlpExporterConfigurationService.cs#L123-L126`: https://github.com/newrelic/newrelic-dotnet-agent/blob/c7c4746bc24e93daecf954f57740ba840af954e3/src/Agent/NewRelic/Agent/Core/OpenTelemetryBridge/Metrics/OtlpExporterConfigurationService.cs#L123-L126
- **S10** `OpenTelemetryBridge/Tracing/ActivityBridge.cs#L107`: https://github.com/newrelic/newrelic-dotnet-agent/blob/c7c4746bc24e93daecf954f57740ba840af954e3/src/Agent/NewRelic/Agent/Core/OpenTelemetryBridge/Tracing/ActivityBridge.cs#L107
- **S14** `Configuration/DefaultConfiguration.cs#L2990-L3001`: https://github.com/newrelic/newrelic-dotnet-agent/blob/c7c4746bc24e93daecf954f57740ba840af954e3/src/Agent/NewRelic/Agent/Core/Configuration/DefaultConfiguration.cs#L2990-L3001
- **S16** `OpenTelemetryBridge/Metrics/MeterListenerBridge.cs#L80`: https://github.com/newrelic/newrelic-dotnet-agent/blob/c7c4746bc24e93daecf954f57740ba840af954e3/src/Agent/NewRelic/Agent/Core/OpenTelemetryBridge/Metrics/MeterListenerBridge.cs#L80

.NET agent v10.58.0, `newrelic/newrelic-dotnet-agent@ecc0d483d83beead7d594370da14fd53141fea08`, path `src/Agent/NewRelic/Agent/Core/`:
- **S19** Span events require distributed tracing, which is off when `newrelic.config` has no `distributedTracing` element:
  - `Configuration/DefaultConfiguration.cs#L814-L872`: https://github.com/newrelic/newrelic-dotnet-agent/blob/ecc0d483d83beead7d594370da14fd53141fea08/src/Agent/NewRelic/Agent/Core/Configuration/DefaultConfiguration.cs#L814-L872
  - `Config/Configuration.cs#L4074`: https://github.com/newrelic/newrelic-dotnet-agent/blob/ecc0d483d83beead7d594370da14fd53141fea08/src/Agent/NewRelic/Agent/Core/Config/Configuration.cs#L4074
- **S20** Log level denylist (`NEW_RELIC_APPLICATION_LOGGING_FORWARDING_LOG_LEVEL_DENYLIST`):
  - `Configuration/DefaultConfiguration.cs#L1880-L1890`: https://github.com/newrelic/newrelic-dotnet-agent/blob/ecc0d483d83beead7d594370da14fd53141fea08/src/Agent/NewRelic/Agent/Core/Configuration/DefaultConfiguration.cs#L1880-L1890
  - `Agent.cs#L541-L546`: https://github.com/newrelic/newrelic-dotnet-agent/blob/ecc0d483d83beead7d594370da14fd53141fea08/src/Agent/NewRelic/Agent/Core/Agent.cs#L541-L546

- **S21** `WireModels/SqlTraceWireModel.cs#L82-L84` (SQL params as an object): https://github.com/newrelic/newrelic-dotnet-agent/blob/ecc0d483d83beead7d594370da14fd53141fea08/src/Agent/NewRelic/Agent/Core/WireModels/SqlTraceWireModel.cs#L82-L84
- **S22** `WireModels/TransactionTraceWireModel.cs#L35-L36` (trace details as an array): https://github.com/newrelic/newrelic-dotnet-agent/blob/ecc0d483d83beead7d594370da14fd53141fea08/src/Agent/NewRelic/Agent/Core/WireModels/TransactionTraceWireModel.cs#L35-L36

Java agent, `newrelic/newrelic-java-agent@4faa406007b437d43f5cc3dadba5afdbb1d028b9`, path `newrelic-agent/src/main/java/com/newrelic/agent/transport/`:
- **S23** `simple_compression` sends inline JSON instead of compressed strings:
  - `DataSenderImpl.java#L489-L492`: https://github.com/newrelic/newrelic-java-agent/blob/4faa406007b437d43f5cc3dadba5afdbb1d028b9/newrelic-agent/src/main/java/com/newrelic/agent/transport/DataSenderImpl.java#L489-L492
  - `DataSenderWriter.java#L71-L72`: https://github.com/newrelic/newrelic-java-agent/blob/4faa406007b437d43f5cc3dadba5afdbb1d028b9/newrelic-agent/src/main/java/com/newrelic/agent/transport/DataSenderWriter.java#L71-L72

Python agent, `newrelic/newrelic-python-agent@239e9195096b2b435a10e788fc40ae5b4f0f0250`:
- **S11** `newrelic/core/agent_protocol.py#L554-L555`: https://github.com/newrelic/newrelic-python-agent/blob/239e9195096b2b435a10e788fc40ae5b4f0f0250/newrelic/core/agent_protocol.py#L554-L555
- **S12** `newrelic/core/data_collector.py#L116`: https://github.com/newrelic/newrelic-python-agent/blob/239e9195096b2b435a10e788fc40ae5b4f0f0250/newrelic/core/data_collector.py#L116
- **S15** `newrelic/hooks/hybridagent_opentelemetry.py#L75-L91`: https://github.com/newrelic/newrelic-python-agent/blob/239e9195096b2b435a10e788fc40ae5b4f0f0250/newrelic/hooks/hybridagent_opentelemetry.py#L75-L91

Collectors:
- **S17** `open-telemetry/opentelemetry-collector-contrib` `receiver/` (branch `main`, retrieved 2026-09-28): https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver
- **S18** `newrelic/nrdot-collector-releases@2ede2b69ef511f9050ff6d59b99dfd60c25fd39f`, `distributions/*/manifest.yaml`: https://github.com/newrelic/nrdot-collector-releases/tree/2ede2b69ef511f9050ff6d59b99dfd60c25fd39f/distributions
