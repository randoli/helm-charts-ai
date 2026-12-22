# Randoli SRE Agent



## Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Install together with the Randoli agent](#install-together-with-the-randoli-agent)
- [MCP servers](#mcp-servers)
- [Guardrails](#guardrails)
- [What an MCPConfiguration says, and what the agent does with it](#what-an-mcpconfiguration-says-and-what-the-agent-does-with-it)
  - [spec.tools: the allow list and what each tool does](#spectools-the-allow-list-and-what-each-tool-does)
  - [spec.sensitiveTools: tools whose output is credentials](#specsensitivetools-tools-whose-output-is-credentials)
  - [After changing a CR](#after-changing-a-cr)
- [Choosing the models](#choosing-the-models)
  - [The LLM provider](#the-llm-provider)
  - [Picking models: provider, family and preset](#picking-models-provider-family-and-preset)
  - [What a model accepts](#what-a-model-accepts)
- [Further configuration](#further-configuration)
- [Turning the tracing overlay on and off](#turning-the-tracing-overlay-on-and-off)
  - [Before you turn it on](#before-you-turn-it-on)
  - [Turn it on](#turn-it-on)
  - [Check that it works](#check-that-it-works)
  - [Turn it off](#turn-it-off)
- [Every setting](#every-setting)
  - [Credentials and the provider](#credentials-and-the-provider)
  - [Budget](#budget)
  - [Model calls](#model-calls)
  - [What an agent may investigate](#what-an-agent-may-investigate)
  - [Tool results and the context window](#tool-results-and-the-context-window)
  - [SRE chat](#sre-chat)
  - [MCP client](#mcp-client)
  - [Server and pools](#server-and-pools)
  - [Datastore](#datastore)
  - [Observability](#observability)
  - [Models](#models)
- [Troubleshooting](#troubleshooting)

## Prerequisites
1) Before installing the SRE agent, install the [Randoli agent](https://github.com/randoli/helm-charts)
2) Create a secret named `randoli-sre-agent-secret` in the `randoli-agents` namespace that holds your LLM provider's credentials. For Amazon Bedrock, the default, it holds `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_REGION`. For the Anthropic API it holds `ANTHROPIC_API_KEY`. Only the keys of the provider in use are loaded into the agent. See [The LLM provider](#the-llm-provider). Example for Bedrock:

```yaml
apiVersion: v1
data:
  AWS_ACCESS_KEY_ID: <YOUR_AWS_ACCESS_KEY_ID>
  AWS_SECRET_ACCESS_KEY: <YOUR_AWS_SECRET_ACCESS_KEY>
  AWS_REGION: <YOUR_AWS_REGION>
kind: Secret
metadata:
  name: randoli-sre-agent-secret
  namespace: randoli-agents
type: Opaque

```

## Installation
Add the repository
```
helm repo add randoli https://helm.randoli.io
```

Install the Helm Chart
```
helm install sre-agent randoli/sre-agent -n randoli-agents --set analysis.enabledNamespaces='<namespace1\,namespace2>'
```

NOTE: replace <namespace1\,namespace2> with a list of namespaces which can be analyzed by the Randoli SRE agent, separated by a escaped comma.

### Install together with the Randoli agent

The SRE agent is also bundled into the `randoli-agent` umbrella chart as an optional
dependency. When installed this way, all endpoint configuration (Prometheus, Loki, Tempo,
OTel collector, agent callback URL, PostgreSQL connection) is provided by the umbrella chart:

```
helm install randoli randoli/randoli-agent -n randoli-agents \
  --set sreAgent.enabled=true \
  --set sreAgent.analysis.enabledNamespaces='<namespace1\,namespace2>'
```

> The legacy repository URL `https://randoli.github.io/helm-charts-ai` is frozen at
> sre-agent 0.1.0 and no longer receives updates. Use `https://helm.randoli.io`.

## MCP servers

The chart installs four MCP servers by default. Each one reaches the agent through an
`MCPConfiguration` custom resource (CR), and its templates, CR and server notes are in
[charts/sre-agent/templates/mcp/](charts/sre-agent/templates/mcp/). The CRD is in
[charts/sre-agent/crds/](charts/sre-agent/crds/).

| Server | What the chart installs | Turn it off |
|---|---|---|
| Kubernetes | Deployment, Service, RBAC, and two CRs: a read-only one for the RCA agent, and one that can make changes for the runbook, periodic runbook and chat agents | `mcpServers.kubernetes.enabled=false`. It is also off when `global.openshift.enabled=true` |
| Prometheus | Deployment, Service and CR, when `observability.prometheusUrl` is set | `mcpServers.prometheus.enabled=false` |
| Loki | Deployment, Service and CR | `mcpServers.loki.enabled=false` |
| Tempo | Only the CR, which points at `<observability.tempoUrl>/api/mcp`. The chart that installs Tempo must turn that endpoint on | `mcpServers.tempo.enabled=false` |

Other MCP servers, such as GitHub, Atlassian (Jira and Confluence), Argo CD, Strimzi and Kyverno,
are not part of this chart. Their manifests and CRs live in the `ai-agent` repo under `deploy/mcp/`.
Apply a server's manifests and CR from there, then restart the agent so it reads the new CR.

## Guardrails

The Kubernetes MCP server can delete pods and change replica counts. The chart stops it from doing
either to the workloads the agent itself runs on, so a chat or a runbook cannot take the agent down.

- Three ValidatingAdmissionPolicies refuse these requests when they come from the Kubernetes MCP
  server's service account, or the OpenShift server's (`mcp-server-openshift`): deleting a protected
  workload's pods or ReplicaSets, deleting or restarting the workload, and changing its replica
  count. `randoli-tproxy` may be scaled, but not below one replica. RBAC can only grant, never deny,
  so this cannot be a ClusterRole rule. The server's `pods_delete` deletes pods rather than evicting
  them, so Pod Disruption Budgets alone would not stop it either.
- The policies need Kubernetes 1.30 or later (OpenShift 4.17 or later). On older clusters the chart
  leaves them out, and the server notes do not mention them.
- Optionally (`guardrails.podDisruptionBudgets: true`, off by default), a PodDisruptionBudget with
  `minAvailable: 1` for each protected workload keeps one replica up through voluntary disruptions
  such as node drains. Every protected workload runs a single replica, so the budget allows no
  evictions at all: a drain of the node that runs it cannot finish until someone moves the pod, and
  managed node-pool upgrades (AKS, EKS, GKE) fail. The budgets add nothing against the MCP servers,
  which delete pods rather than evict them, so leave them off unless you run more replicas. Pods
  that are not healthy can still be evicted.
- The agent reads these policies from the cluster when it starts, the same way it reads the MCP
  server's RBAC, and adds them to the Kubernetes server's notes with an explanation. Its prompts treat
  a change the policies refuse as one it never makes or asks approval for, whoever asks,
  administrators included, and however often; anyone who needs it makes it by hand. The agent's ClusterRole can read `validatingadmissionpolicies` and their bindings for this.
  A change to the policies reaches the agent when it restarts.

| Value | What it does |
|---|---|
| `guardrails.enabled` | Turns the policies and the budgets on or off |
| `guardrails.podDisruptionBudgets` | Turns the budgets on or off (default `false`; blocks node drains with single replicas) |
| `guardrails.serviceAccounts` | More service accounts held to the same rules, each a `name` and an optional `namespace` |
| `guardrails.workloads` | The protected workloads: `name`, `kind` (`Deployment` or `StatefulSet`), `matchLabels` of their pods, an optional `namespace`, and `allowScale: true` to allow scaling to one replica or more |

The default list is the Randoli agent (`randoli-agent`), its database (`randoli-fsqld`), the SRE
agent, `randoli-tproxy`, the MCP servers this chart installs, and the optional MCP servers from the
`ai-agent` repo.

## What an MCPConfiguration says, and what the agent does with it

A CR is the whole contract for one MCP server: which agents get it, where it is, what it may be used
for, which of its tools may be called, which of those change things, and which of them return
credentials. Nothing about a server is decided in the agent's code, so adding a server or changing
what it may do is a `kubectl apply` and a restart.

```yaml
apiVersion: mcp.ai.randoli.io/v1beta1
kind: MCPConfiguration
metadata:
  name: mcp-kubernetes
  annotations:
    mcp.ai.randoli.io/runbook:  "enabled"
    mcp.ai.randoli.io/sre-chat: "enabled"
spec:
  type: kubernetes
  transport: streamable_http
  url: http://randoli-mcp-server-kubernetes.randoli-agents.svc:8080/mcp
  tools:
    pods_list:       read
    pods_get:        read
    pods_log:        read
    resources_get:   read
    pods_delete:     mutate
    resources_scale: mutate
  sensitiveTools: []
  prompt: |
    ## Kubernetes server notes
    Scope: the live state of this cluster through the Kubernetes API ...
```

| Field | Required | What the agent does with it |
|---|---|---|
| `metadata.annotations` | yes, at least one | Decides which agents get this server. The key is `mcp.ai.randoli.io/<agent>`, for `rca`, `runbook`, `periodic-runbook`, `runbook-validation` or `sre-chat`, and the value must be the string `"enabled"`. An agent that is not annotated never sees the server |
| `spec.type` | yes | The kind of server. For `kubernetes`, `openshift`, `prometheus`, `loki` and `tempo` the server **replaces** the agent's own tools of that kind; any other value is **additive**, so the server's tools are added alongside. One type may be enabled once per agent, and a second CR claiming the same type for the same agent is a configuration error the agent reports at startup rather than picking one silently |
| `spec.transport` | yes | `streamable_http` or `sse` |
| `spec.url` | yes | Where the server is. In-cluster Service URLs are what the chart uses |
| `spec.prompt` | yes | The server's own notes, put into the agent's system prompt as written, after the agent's core rules. This is where a server says what it is the source of truth for, which identifier keys which signal, its label names and query shapes, and its limits. It cannot loosen the agent's evidence or safety rules |
| `spec.tools` | in practice yes | The tools this server may expose, each marked `read` or `mutate`. See below |
| `spec.sensitiveTools` | no | Tools whose output is credentials. See below |
| `spec.headers` | no | Headers sent to the server. `${VAR}` is expanded from the pod's environment, so a token stays in a Kubernetes Secret and never in the CR |
| `spec.category` | no | A free label. Only `ticketing` is read today, so the runbook agent can find whichever ticketing server is connected without knowing its type |
| `spec.allowedTools` | no | Deprecated, replaced by `spec.tools`. Still accepted so an older CR applies, but a server that has only this is not enabled |

### `spec.tools`: the allow list and what each tool does

The keys are the allow list. A tool the map does not name is never given to any agent, however many
tools the server advertises. The value says what the tool does, and the agent acts on it:

| Value | What happens |
|---|---|
| `read` | The tool is bound and called freely |
| `mutate` | The tool is only bound for the agents that may change things, and **every call is refused until the user approves that exact call, arguments and all**. In the chat agent the user is shown what will be done, what the object looks like now and after, what else it touches and how to undo it, and their approval unlocks that one call and no other. The read-only agents, which are RCA, periodic runbook and runbook validation, are never given the tool, and in eval mode no agent may call it |

Nothing is inferred from a tool's name. A tool named `pods_evict` is a read unless the CR says
otherwise, which is why **a CR with no `spec.tools` is not enabled at all**: the agent logs an error
naming the CR and carries on without that server, because a change nobody put to the user is worse
than a server the agent does not have. A value other than `read` or `mutate` is rejected by the API
server, and a tool name the server does not advertise is logged and skipped.

### `spec.sensitiveTools`: tools whose output is credentials

Most servers need none of this, because three rules already apply to **every** server, declared or
not:

- a `Secret` anywhere in a result has its `data` and `stringData` values replaced, and its keys kept,
  so the agent can still say which keys exist and never sees one
- a value whose **key name** reads like a credential is replaced at any depth in any structured
  result, against `analysis.credentialKeyPattern`. That is what leaves a ConfigMap readable while
  the `DB_PASSWORD` inside it is not
- a credential **inside** a value is replaced wherever the value appears, structured or not: the
  password in a `scheme://user:password@host` address and one handed over in a query string. No key
  name betrays these - `MONGODB_URL` is a name worth reading - so only the credential goes and the
  host, port, database and query stay

Name a tool here only when neither rule can see its output: a secret store read that returns a bare
string, for instance. Then its result keeps its shape and key names with every value replaced, and a
result that cannot be parsed is withheld whole and the agent is told so, rather than being handed
something it could read as "nothing found".

All of this happens where the tool returns, so no summary, log line, audit row, ticket or stored
answer downstream ever holds a value.

### After changing a CR

Apply it and restart the agent, which reads the CRs at startup:

```
kubectl apply -f my-server-cr.yaml
kubectl rollout restart deployment/randoli-sre-agent -n randoli-agents
```

The startup log is the confirmation. Each server logs how many of its tools were kept, how many of
them change systems and their names, and how many return credentials; `mcp.init` names each server
per agent, and the toolset dump lists every tool the agent bound, tagged by origin.

## Choosing the models

### The LLM provider

`llm.provider` decides where every model call goes: `aws` for Amazon Bedrock, the default,
or `anthropic` for the Anthropic API. In dev it can also be `cohere`, for Cohere's Chat API. Any other value stops the agent at start with a log line that
lists the valid providers.

| `llm.provider` | Serves | Credentials it reads |
|---|---|---|
| `aws` | Claude on Amazon Bedrock, through the Converse API | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_REGION`, all from the secret |
| `anthropic` | Claude on the Anthropic API | `ANTHROPIC_API_KEY` |
| `cohere`, dev only | Command A+ on Cohere's Chat API | `COHERE_API_KEY` |

Put the provider's keys in the secret named by `llm.credentialsSecretName`
(`randoli-sre-agent-secret`). The chart does not create it. The chart checks `llm.provider` first
and loads only that provider's keys from the secret, by name; any other key in it is not loaded. A
key the provider needs that is missing stops the pod with `CreateContainerConfigError`. For `aws`,
the secret must also hold `AWS_REGION`; for `anthropic` and `cohere` no region is read.

### Picking models: provider, family and preset

Three values pick the agent's model profile: `llm.provider`, `llm.family` and `llm.preset`. Each is an
enum in `values.schema.json` holding only the values that have a profile today, so the chart refuses
any other value. Today each provider has one profile with preset `balanced`. On `aws` and `anthropic`
the family is `claude`: Sonnet 5.5 runs every agent loop, and Haiku 5.5 runs compaction summaries and
the chat title. On `cohere` the family is `command`, and Command A+ runs every role.

| `llm.provider` | `llm.family` | `llm.preset` | Agent loops | Compaction and chat title |
|---|---|---|---|---|
| `aws` | `claude` | `balanced` | `us.anthropic.claude-sonnet-5-5` | `us.anthropic.claude-haiku-5-5` |
| `anthropic` | `claude` | `balanced` | `claude-sonnet-5-5` | `claude-haiku-5-5` |
| `cohere`, dev only | `command` | `balanced` | `command-a-plus-05-2026` | `command-a-plus-05-2026` |

The chart has no per-role model keys. To switch provider, put the new provider's keys in the
credentials secret and set `llm.provider`:

```
helm upgrade sre-agent randoli/sre-agent -n randoli-agents --set llm.provider=anthropic
```

Cohere is for dev only. The chart refuses it unless `llm.devProfiles` is true, and the recommendation service
serves its profile only in a dev environment. It also needs its family, since `claude` has no Cohere profile:

```
helm upgrade sre-agent randoli/sre-agent -n randoli-agents --set llm.devProfiles=true --set llm.provider=cohere --set llm.family=command
```

Every role, the credentials per provider and the switch step by step are in
[docs/model_profiles.md](docs/model_profiles.md).

### What a model accepts

Each model's profile in the agent sets everything the agent needs to call it: whether the provider
holds structured replies to a schema, whether the agent may force a tool call, the thinking setting
(Sonnet 5.5 is sent `between_tools`, so it writes no notes between tool calls, and Haiku 5.5 is sent
`disabled`), the temperature (none), the context window (1,000,000 tokens), the reply cap (32,000
tokens) and the prices for the daily budget. None of it is a chart setting. Each provider's table
with every value is in [docs/model_profiles.md](docs/model_profiles.md#4-the-mapping-behind-each-profile).

The agent compacts its history before it passes `analysis.compactionTriggerPct` of the window,
keeping the newest replies word for word up to `analysis.compactionKeepRecentPct` of it. A tool
result reaches the model whole unless it is over the window limit: `analysis.toolResultMaxWindowPct`
of the window (15%), and at most `analysis.toolResultMaxTokens` tokens (25,000). A longer result is
saved to a file in the pod and reaches the model with a large preview, and the model reads the rest
with a read-only `bash` tool, whose own large reads are saved the same way.

## Further configuration

- To change the daily budget for model calls, set `analysis.dailyBudgetUsd`, in US dollars. Example:

`helm upgrade sre-agent randoli/sre-agent -n randoli-agents --set analysis.dailyBudgetUsd=30`

- **Standalone installs** (without the randoli-agent data plane chart): the defaults in the
  `observability` and `dataPlane` groups point at the data plane's service names, so override every
  endpoint there to match your own backends. Example:

```
helm upgrade sre-agent randoli/sre-agent -n randoli-agents \
  --set observability.prometheusUrl=http://my-prometheus:9090 \
  --set observability.lokiUrl=http://my-loki:3100 \
  --set mcpServers.loki.lokiUrl=http://my-loki:3100 \
  --set observability.tempoUrl=http://my-tempo:3200 \
  --set observability.otelExporterEndpoint=http://my-otel-collector:4317 \
  --set dataPlane.agentCallbackUrl=http://my-agent:8080/ \
  --set dataPlane.dbHost=my-postgres.my-namespace.svc \
  --set dataPlane.dbSslMode=require \
  --set dataPlane.databaseSecretName=my-db-secret
```

  The database password is read from key `sre-agent-password` of `dataPlane.databaseSecretName`
  (`dataPlane.databasePasswordKey`); the role is `dataPlane.dbUser` (`sre_agent`).

- **LLM call timeouts** are split in two, because the two kinds of call are nothing alike. A big
  reasoning call can legitimately run for minutes (`llm.readTimeoutSeconds`, 240s), while the small
  side calls - summaries, per-iteration findings, compaction, chat titles - never do
  (`llm.sideReadTimeoutSeconds`, 60s). The timeout is what a dead connection costs you, so raise the
  first one only if you see real calls being cut off, and leave the second one low.

- **Idle connections** get dropped by NAT gateways and VPC endpoints after about 350 seconds. The
  agent's Bedrock sockets send TCP keepalive probes, so a dropped connection is found and replaced
  before a call uses it.

- Every setting, with its `values.yaml` key and what it changes, is in [Every setting](#every-setting). The [values.yaml](charts/sre-agent/values.yaml) file holds the defaults

## Turning the tracing overlay on and off

The tracing overlay records each run of the agent, so that the run can be evaluated: spans go to Tempo,
and the question, the tool outputs and the answer go to Loki. In this chart version it is **on by default**, with the dev
images named in `values.yaml`.

**Use it in dev only.** It stores the full questions, answers and tool outputs, so never leave it on for a client: a
production release sets `tracingOverlay.enabled` to `false`.

The overlay is a separate image. The OpenTelemetry Operator copies its packages into the agent pod when
the pod starts, so the agent image itself does not change.

### Before you turn it on

- The cluster has the OpenTelemetry Operator.
- Both images exist: the overlay, and the agent built from `Dockerfile-python`. The released agent image is a compiled
  binary: it runs normally but ignores the overlay, so there are no traces. Build both with the manual pipeline
  `sre-agent-python` in `app-insights-dev1`, from `otel-overlay/pipelinerun.yaml` in the `ai-agent` repo:

  ```
  sed 's/__REVISION__/<branch>/; s/__TAG__/<tag>/g' otel-overlay/pipelinerun.yaml | kubectl create -f -
  ```

  That pushes `docker.io/randoli/ai-agent:<tag>-python` and `docker.io/randoli/sre-agent-otel-overlay:<tag>`. Build
  both from the same branch in the same run, so the overlay's packages match the agent's, and build them again whenever
  the agent's `requirements.txt` changes.

- The pod can pull both. Both repositories are private, so the `randoli-sre-agent` service account needs a pull
  secret that can read them. `global.imagePullSecrets` sets it.

### Turn it on

The defaults already turn it on. To use other images, or to turn it on where a values file had turned it off, set these
in the values the cluster is installed with, then upgrade the release or let Argo CD sync it. On a cluster Argo CD
installs, that is the values file of its Application, not this chart: for dev1 it is in the `infra-cluster-lower` repo.

```yaml
tracingOverlay:
  enabled: true
  image: docker.io/randoli/sre-agent-otel-overlay:0.1.1
  agentImage: docker.io/randoli/ai-agent:0.1.1-python
```

While the overlay is on, the pod runs `agentImage` and ignores `image.repository` and `image.tag`.

Set `tracingOverlay.collector` too if your collector is not at `http://randoli-otel-collector`. Give it without
a port: the overlay sends to 4318.

In the `randoli-agent` umbrella chart, put the same block under `sreAgent:`.

The chart adds an `Instrumentation` resource named `sre-agent-dev` and an annotation on the agent pod that asks
for it. The pod restarts by itself. If `enabled` is true and `image` or `agentImage` is empty, the chart refuses to render.

If an `Instrumentation` named `sre-agent-dev` was created by hand before, Argo CD takes it over on the first sync and
replaces it with the chart's. A plain `helm upgrade` refuses instead, saying it already exists: delete it and upgrade again.

```
kubectl delete instrumentation sre-agent-dev -n randoli-agents
```

### Check that it works

The agent pod must have an init container named `opentelemetry-auto-instrumentation-python`:

```
kubectl get pods -n randoli-agents -o custom-columns='POD:.metadata.name,INIT:.spec.initContainers[*].name' | grep sre-agent
```

Then run any agent once and look for its `invoke_agent` span in Tempo.

- **No init container:** the operator did not add the overlay when the pod was created. Check that the operator is
  running, then restart the pod with `kubectl rollout restart deployment/randoli-sre-agent -n randoli-agents`.
- **The init container or the agent container is in `ImagePullBackOff`:** the pull secret cannot read that image. Both
  repositories are private.
- **The init container is there but there are no spans:** check that the pod runs `agentImage` and not the released
  image, then the collector address.

### Turn it off

```yaml
tracingOverlay:
  enabled: false
```

Upgrade or sync again. The `Instrumentation` resource and the annotation are removed, and the pod restarts without
the overlay, on `image.repository` and `image.tag` again. You can leave `image` and `agentImage` set. Traces already stored stay in Tempo and Loki.

The agent's own metrics and audit log work the same with the overlay on or off.

## Every setting

Each row is one environment variable the agent reads, the `values.yaml` key that sets it, and what it
changes. Set them with `--set <key>=<value>` or in your own values file. The defaults are what the
chart ships.

A handful of variables are not settable because the chart fixes them:
`LOG_PROVIDER` (`loki`), `TRACE_PROVIDER` (`tempo`), `OTEL_SERVICE_NAME` (`randoli-sre-agent`),
`RUNNING_IN_KUBERNETES` (`true`),
`TOOL_RESULT_STORAGE_PATH` (`/var/lib/sre-agent/tool_results`, the mounted `emptyDir`),
`OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT` (`1000`),
`OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT` (`100000`) and `OTEL_SPAN_EVENT_COUNT_LIMIT` (`256`).

### Credentials and the provider

These have no safe default. The agent cannot start without them.

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `LLM_PROVIDER` | `llm.provider` | `aws` | Which provider's profile the agent uses: `aws` (Amazon Bedrock), `anthropic` (the Anthropic API) or, in dev only, `cohere` (Cohere's Chat API, with `llm.family` `command` and `llm.devProfiles` true). See [docs/model_profiles.md](docs/model_profiles.md) |
| `MODEL_FAMILY` | `llm.family` | `claude` | The model family of the profile: `claude` |
| `MODEL_PRESET` | `llm.preset` | `balanced` | The preset of the profile: `balanced` |
| `AWS_REGION` | key `AWS_REGION` of `llm.credentialsSecretName` | | Bedrock region, read when `llm.provider` is `aws`. Required, with no default |
| `ORGANIZATION_ID` | key `recommendationService.orgIdSecretKey` of `recommendationService.orgIdSecretName`, or `recommendationService.orgId` when set | `ORGANIZATION_ID` of `randoli-agent-secret` | The organisation's id, sent as `randoli-user-org-id`. The service answers `401 ORG_MISSING` without it. The secret is created by the platform agent's install in the same namespace, so no cluster sets a value by hand; `orgId` overrides it |
| `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET` | keys `keycloak.urlKey`, `keycloak.realmKey`, `keycloak.clientIdKey`, `keycloak.clientSecretKey` of `keycloak.secretName` | the keys of the same names in `randoli-agent-secret` | Required. Where and as whom the agent fetches its JWT: a `password` grant with the client id and secret over mutual TLS, the same flow as the platform agent, so the same secret serves both. The token goes on every call to the service as `Authorization: Bearer`. The agent serves nothing until the token call succeeds |
| `CLIENT_CERT_PATH`, `CLIENT_PRIVATE_KEY_PATH` | `keycloak.certSecretName`, `keycloak.certKey`, `keycloak.privateKeyKey`, `keycloak.mountPath` | `client-cert.pem` and `client-key.pem` of `randoli-agent-cert`, mounted at `/app/certs` | The client certificate the agent presents to Keycloak, which identifies the agent by it. Mounted read-only from the platform agent's certificate secret |
| `KEYCLOAK_TOKEN_PATH` | `keycloak.tokenPath` | `/auth/realms/{realm}/protocol/openid-connect/token` | The token route under `KEYCLOAK_URL`; `{realm}` is replaced by the realm. A Keycloak without the legacy `/auth` prefix uses `/realms/{realm}/protocol/openid-connect/token` |
| `KEYCLOAK_TIMEOUT_S`, `KEYCLOAK_REFRESH_MARGIN_S` | `keycloak.timeoutSeconds`, `keycloak.refreshMarginSeconds` | `60`, `30` | Seconds one token call may take, and how many seconds before its expiry the token is fetched again |
| `RECOMMENDATION_MODEL_PROFILE_PATH`, `RECOMMENDATION_AGENT_PROMPTS_PATH`, `RECOMMENDATION_AGENT_SCHEMAS_PATH`, `RECOMMENDATION_RCA_FIX_SCHEMA_PATH`, `RECOMMENDATION_BLAST_SCORE_PATH` | `recommendationService.paths.*` | `/appdir/recommendations/v1/...` | The service's route paths on the control plane; the service itself serves them under `/recommendations/api/v1` |
| `CONTROLPLANE_TIMEOUT_S`, `CONTROLPLANE_RETRY_MAX_S` | `controlPlane.timeoutSeconds`, `controlPlane.retryMaxSeconds` | `10`, `60` | Seconds one call to the control plane may take, and the longest wait between startup retries |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | keys in the `llm.credentialsSecretName` secret | | Bedrock credentials, read when `llm.provider` is `aws` |
| `ANTHROPIC_API_KEY` | a key in the `llm.credentialsSecretName` secret | | The Anthropic API key, read when `llm.provider` is `anthropic` |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | `dataPlane.dbHost`, `dataPlane.dbPort`, `dataPlane.dbName` | `randoli-db`, `5432`, `randoli` | The platform's PostgreSQL datastore, which also holds the audit and chat tables |
| `DB_SSLMODE` | `dataPlane.dbSslMode` | `disable` | libpq sslmode: `disable`, `require`, `verify-ca` or `verify-full` |
| `DB_USER` | `dataPlane.dbUser` | `sre_agent` | The agent's database role |
| `DB_PASSWORD` | `dataPlane.databaseSecretName`, `dataPlane.databasePasswordKey` | `randoli-agent-db`, `sre-agent-password` | Read from this existing secret |
| `AGENT_CALLBACK_URL` | `dataPlane.agentCallbackUrl` | `http://randoli-agent:8080/` | Where reports are POSTed when a request omits `callbackUrl` |
| `CONTROLPLANE_URL` | key `controlPlane.urlSecretKey` of `controlPlane.urlSecretName`, or `controlPlane.url` when set | `CONTROLPLANE_URL` of `randoli-agent-secret` | The platform control plane, which hosts the insights-recommendation-service under `/appdir/recommendations/v1`. The agent loads its model profile, prompts and schemas from it at startup and serves nothing until that load succeeds. Read from the agent secret the platform agent's install creates in the same namespace; `url` overrides it. Required |
| `PROMETHEUS_URL` | `observability.prometheusUrl` | `http://randoli-obs-prometheus:80` | Metrics backend |
| `TEMPO_URL` | `observability.tempoUrl` | `http://randoli-obs-tempo:3200` | Trace backend |
| `LOG_LOKI_URL` | `observability.lokiUrl` | `http://randoli-obs-loki:3100` | Log backend |

### Budget

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `DAILY_USAGE_BUDGET_IN_USD` | `analysis.dailyBudgetUsd` | `20` | Hard daily cap on model spend. `0` turns enforcement off |
| `BUDGET_CALL_ESTIMATE_USD` | `analysis.budgetCallEstimateUsd` | `0.3` | What each call claims from the budget until it settles at its real cost |
| `BUDGET_RESERVE_WAIT_S` | `analysis.budgetReserveWaitSeconds` | `180` | How long a call waits for in-flight claims to settle when only those claims fill the budget |
| `BUDGET_RESERVE_WAIT_CHAT_S` | `analysis.budgetReserveWaitChatSeconds` | `15` | The same wait for a chat call, kept short because a user is watching. When it runs out the question is refused as busy |
| `BUDGET_REPROBE_S` | `analysis.budgetReprobeSeconds` | `60` | How long a spent-budget latch stops agents before the next call re-checks |
| `BUDGET_SWEEP_INTERVAL_S` | `analysis.budgetSweepIntervalSeconds` | `600` | How often claims left behind by crashed calls are released |

### Model calls

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `LLM_CALL_TIMEOUT_S` | `llm.callTimeoutSeconds` | `120` | Seconds one call may take before it is retried |
| `LLM_CALL_RETRIES` | `llm.callRetries` | `2` | Retries after a timed-out call. When all of them time out the run stops |
| `LLM_FIRST_TOKEN_RETRIES` | `llm.firstTokenRetries` | `1` | How often a streamed call that sent no first token in time is sent again |
| `LLM_READ_TIMEOUT_S` | `llm.readTimeoutSeconds` | `240` | Socket read timeout for the big reasoning calls |
| `LLM_SIDE_READ_TIMEOUT_S` | `llm.sideReadTimeoutSeconds` | `60` | The same for the small side calls: compaction, chat titles |
| `LLM_CONNECT_TIMEOUT_S` | `llm.connectTimeoutSeconds` | `10` | Socket connect timeout |
| `LLM_HELLO_RETRY_S` | `llm.helloRetrySeconds` | `600` | While the provider health shows a failure, the agent checks the provider again on this interval until a call succeeds. At least 60 |
| `AGENT_VERSION` | none, the chart's `appVersion` | `0.4.0-rc.2` | The `version` the provider health route reports |
| `LLM_STREAMING` | `llm.streaming` | `true` | Stream the loop call so the first token lands early |
| `PROMPT_CACHE_TTL` | `llm.promptCacheTtl` | `1h` | Prompt cache lifetime. `1h` keeps it warm across a whole run |

### What an agent may investigate

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `ENABLED_NAMESPACES` | `analysis.enabledNamespaces` | `namespace1,namespace2` | Comma-separated. A request outside the list is denied. Empty means all |
| `ENABLED_WORKLOADS` | `analysis.enabledWorkloads` | empty, meaning all | The same, by workload name |
| `RCA_INVESTIGATOR_MAX_ITERATIONS` | `analysis.maxIterationsRCA` | `25` | Model calls one RCA run may make. The last one is asked for the answer with tools unbound |
| `RUNBOOK_MAX_ITERATIONS` | `analysis.maxIterationsRunbook` | `35` | The same for the runbook agent |
| `RUNBOOK_VALIDATION_MAX_ITERATIONS` | `analysis.maxIterationsRunbookValidation` | `11` | The same for runbook validation |
| `PERIODIC_RUNBOOK_MAX_ITERATIONS` | `analysis.maxIterationsPeriodicRunbook` | `15` | The same for the periodic runbook |
| `MCP_MAX_ITERATIONS` | `analysis.maxIterationsMCP` | `25` | The same for the MCP server agents, such as ticketing |
| `RCA_MIN_CONFIDENCE_FOR_FIXES` | `analysis.minConfidenceForFixesRCA` | `8` | On the 1 to 9 scale, the lowest RCA confidence that still carries fixes. Below it the report drops them |
| `AGENT_TOOL_CONCURRENCY` | `analysis.toolConcurrency` | `8` | Tool calls one step runs at once. Keep it at or below `TOOL_POOL_WORKERS` |
| `MAX_TOOL_CALLS_PER_ITERATION` | `analysis.maxToolCallsPerIteration` | `5` | Tool calls one reply may run. The model is told the limit, and calls past it are not run. `0` means no limit |
| `AGENT_PROGRESS_MODE` | `analysis.progressMode` | `report_progress` | Where the chat's live step line comes from: `report_progress` binds a progress tool the model calls in every step, so each line is one to five short sentences; `reply_text` takes the text the model writes before its tool calls. The prompts carry only the chosen mode's instruction |
| `TOOL_TRANSIENT_RETRIES` | `analysis.toolTransientRetries` | `2` | How often an agent may re-run a call whose server timed out or was unavailable |
| `K8S_OPERATION_TIMEOUT_S` | `analysis.kubernetesOperationTimeoutSeconds` | `30` | How long an in-house Kubernetes change waits for the cluster to settle. Raising it above about 85 can outlive the tool's own call timeout |
| `CREDENTIAL_KEY_PATTERN` | `analysis.credentialKeyPattern` | a regex over password, token, secret and similar | Which field names count as credentials, so their values are blanked before anything is stored or shown |

### Tool results and the context window

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `TOOL_RESULT_MAX_WINDOW_PCT` | `analysis.toolResultMaxWindowPct` | `15` | Share of the model's window one tool result may take |
| `TOOL_RESULT_MAX_TOKENS` | `analysis.toolResultMaxTokens` | `25000` | The absolute cap on one result. The smaller of the two applies. A larger result is saved to a file and arrives as a preview the agent reads with its `bash` tool |
| `TOOL_RESULT_RETENTION_HOURS` | `analysis.toolResultRetentionHours` | `24` | How long a chat's saved results are kept. A single run's are deleted when it ends |
| `TOOL_RESULT_STORAGE_MAX_BYTES` | `analysis.toolResultStorageMaxBytes` | `1610612736` (1.5 GiB) | Byte budget for the saved results folder. Past it the sweep deletes the oldest folders no run is using. Keep it under the volume's size limit |
| `COMPACTION_TRIGGER_PCT` | `analysis.compactionTriggerPct` | `95` | Share of the window at which an agent summarizes the older part of its history |
| `COMPACTION_KEEP_RECENT_PCT` | `analysis.compactionKeepRecentPct` | `25` | Share of the window the newest replies may take and still survive a compaction unchanged |
| `BASH_TOOL_MEMORY_LIMIT_MB` | `analysis.bashToolMemoryLimitMb` | `256` | Memory each program of the read-only `bash` tool may use. One that needs more fails with a hint to read less. `0` turns the cap off |

### SRE chat

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `SRE_CHAT_MAX_ITERATIONS` | `sreChat.maxIterations` | `30` | Model calls one question may make. The last is told to answer from what it has. A reply to a clarification or an approval starts a new count |
| `SRE_CHAT_HISTORY_COUNT` | `sreChat.historyCount` | `30` | Earlier questions listed as history on every new question, each as a thread id and a summary. In a chat about a correlation pair, half come from this chat and half from the user's other chats about the same pair, and a side with fewer gives its unused places to the other. The agent reads any of them in full |
| `SRE_CHAT_MAX_CLARIFICATION_ROUNDS` | `sreChat.maxClarificationRounds` | `8` | Clarifying questions one question may ask. After this the agent answers with what it has |
| `SRE_CHAT_RELATED_THREADS_PAGE_SIZE` | `sreChat.relatedThreadsPageSize` | `20` | Questions per page when the agent lists a user's other chats about the same correlation pair |
| `SRE_CHAT_INCIDENT_WINDOW_BEFORE_HOURS` | `sreChat.incidentWindowBeforeHours` | `3` | How far before an incident's `occurredAt` a question about it reads. The window starts early because a problem usually begins before the detector records it |
| `SRE_CHAT_INCIDENT_WINDOW_AFTER_HOURS` | `sreChat.incidentWindowAfterHours` | `1` | How far after it, or up to now if that is sooner |
| `SRE_CHAT_TITLE_MAX_CHARS` | `sreChat.titleMaxChars` | `1000` | The chat title, and a name a user gives, is cut to this |
| `SRE_CHAT_TITLE_TIMEOUT_S` | `sreChat.titleTimeoutSeconds` | `20` | A new chat is named before the agent starts. Past this the question's own text becomes the title |
| `SRE_CHAT_MAX_RUNNING_TURNS` | `sreChat.maxRunningTurns` | `30` | Questions running at once; one more is refused at once as busy, nothing waits |
| `SRE_CHAT_KEEPALIVE_S` | not set, the default is used | `15` | Seconds of quiet on the answer stream before a keepalive comment is sent. It is a comment line, not a frame |

### MCP client

One pool per server and credential set. Full detail in the agent repo's `docs/mcp-integration/mcp_session_pool.md`.

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `MCP_SESSIONS_PER_SERVER` | `mcpClient.sessionsPerServer` | `4` | Sessions one server may hold open |
| `MCP_CALLS_PER_SESSION` | `mcpClient.callsPerSession` | `16` | Calls one session carries before another is opened |
| `MCP_DEFAULT_MAX_CALLS` | `mcpClient.defaultMaxCalls` | `10` | Calls one server runs at once, for a server type with no specific limit. Set a type's own with `MCP_MAX_CALLS_<TYPE>` |
| `MCP_ACQUIRE_TIMEOUT_S` | `mcpClient.acquireTimeoutSeconds` | `4` | How long a call waits for a free slot, and again for a session |
| `MCP_CONNECT_TIMEOUT_S` | `mcpClient.connectTimeoutSeconds` | `4` | TCP connect timeout to a server |
| `MCP_OPEN_TIMEOUT_S` | `mcpClient.openTimeoutSeconds` | `15` | How long opening a session may take |
| `MCP_CALL_TIMEOUT_S` | `mcpClient.callTimeoutSeconds` | `30` | How long one call attempt may take |
| `MCP_MAX_ATTEMPTS` | `mcpClient.maxAttempts` | `2` | Attempts per call. Only a call that never reached the server, or a read-only one, is sent again |
| `MCP_RETRY_BACKOFF_S` | `mcpClient.retryBackoffSeconds` | `0.5` | Base backoff between attempts, with jitter |
| `MCP_OPEN_FAILURE_BACKOFF_S` | `mcpClient.openFailureBackoffSeconds` | `2` | How long after a failed open before another is tried, so a dead server is not reopened in a tight loop |
| `MCP_SESSION_MAX_AGE_S` | `mcpClient.sessionMaxAgeSeconds` | `600` | Age at which a session is retired once its calls finish |
| `MCP_SESSION_IDLE_S` | `mcpClient.sessionIdleSeconds` | `300` | Idle time at which it is closed |

### Server and pools

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `SERVER_BACKLOG` | `server.backlog` | `4096` | Pending connections the server accepts |
| `SERVER_LIMIT_CONCURRENCY` | `server.limitConcurrency` | `0`, meaning no limit | Requests the server handles at once |
| `SERVER_TIMEOUT_KEEP_ALIVE_S` | `server.timeoutKeepAliveSeconds` | `5` | How long an idle connection is held |
| `SERVER_TIMEOUT_GRACEFUL_SHUTDOWN_S` | `server.timeoutGracefulShutdownSeconds` | `30` | How long shutdown waits for work in flight |
| `OUTBOUND_HTTP_TIMEOUT_S` | `server.outboundHttpTimeoutSeconds` | `30` | Timeout on the agent's own outbound HTTP, such as posting a report |
| `LLM_POOL_WORKERS` | `server.workers.llm` | `64` | Threads for model calls. It also sizes the event loop's default executor, which streamed calls run on |
| `TOOL_POOL_WORKERS` | `server.workers.tool` | `64` | Threads available to run tool calls. The ceiling `AGENT_TOOL_CONCURRENCY` must not exceed |
| `DB_POOL_WORKERS` | `server.workers.db` | `4` | Threads for database calls. Keep it equal to `dataPlane.dbPoolMaxConnections` |
| `BLOCKING_POOL_WORKERS` | `server.workers.blocking` | `8` | Threads for other blocking work, such as writing saved results and reading cluster RBAC |
| `RATE_LIMIT_ENABLED` | `server.rateLimit.enabled` | `true` | Per-endpoint and per-client limits. Over a limit answers 429 with `Retry-After` |
| `RATE_LIMIT_ENDPOINT_BURST` | `server.rateLimit.endpointBurst` | `2000` | Requests one endpoint takes at once, from all clients together |
| `RATE_LIMIT_ENDPOINT_PER_SECOND` | `server.rateLimit.endpointPerSecond` | `200` | And per second after that |
| `RATE_LIMIT_CLIENT_BURST` | `server.rateLimit.clientBurst` | `1000` | The same for one client on one endpoint |
| `RATE_LIMIT_CLIENT_PER_SECOND` | `server.rateLimit.clientPerSecond` | `100` | And per second after that |
| `RATE_LIMIT_MAX_CLIENTS` | `server.rateLimit.maxClients` | `10000` | Clients remembered at once. The one idle longest is forgotten first. A client is the first `X-Forwarded-For` address, else the peer address |

### Datastore

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `DB_POOL_MAX_CONNECTIONS` | `dataPlane.dbPoolMaxConnections` | `4` | Database connections open at once across the process, and so statements running at once |
| `DB_POOL_ACQUIRE_TIMEOUT_S` | `dataPlane.dbPoolAcquireTimeoutSeconds` | `30` | How long a statement waits for a free connection before failing |
| `DB_POOL_IDLE_TIMEOUT_S` | `dataPlane.dbPoolIdleTimeoutSeconds` | `60` | Idle time after which a connection is closed |
| `DB_TIMEOUT_QUERY_S` | `dataPlane.dbTimeoutSeconds` | `10` | The longest any one database statement may take |
| `HEALTH_DB_CHECK_TTL_S` | `dataPlane.healthDbCheckTtlSeconds` | `5` | How long `/health` reuses its last database check instead of making a new one |

### Observability

| Variable | Chart value | Default | What it does |
|---|---|---|---|
| `LOG_METRICS_EXPORTERS_ENDPOINT` | `observability.otelExporterEndpoint` | `http://randoli-otel-collector:4317` | Where the agent's own metrics and audit log go, over gRPC |
| `OTEL_METRICS_DISABLED` | `observability.otelDisabled` | `false` | Turns the agent's own metrics export off |
| `LOG_LEVEL` | `logLevel` | `INFO` | Log level for the agent's own logs |
| `LOG_LOKI_TIMEOUT` | `observability.lokiTimeoutSeconds` | `100` | Timeout on a log query |
| `TEMPO_TIMEOUT` | `observability.tempoTimeoutSeconds` | `30` | Timeout on a trace query |

The tracing overlay is for dev only and on by default in this chart version. See
[Turning the tracing overlay on and off](#turning-the-tracing-overlay-on-and-off).

| Chart value | Default | What it does |
|---|---|---|
| `tracingOverlay.enabled` | `true` | `true` adds the `sre-agent-dev` `Instrumentation` resource and the pod annotation that asks for it; `false` takes both away. Either way the agent pod restarts. Set to `false` for production |
| `tracingOverlay.image` | `docker.io/randoli/sre-agent-otel-overlay:0.1.1` | The overlay image. Required when enabled |
| `tracingOverlay.agentImage` | `docker.io/randoli/ai-agent:0.1.1-python` | The agent image the pod runs while the overlay is on, built from `Dockerfile-python`. Required when enabled |
| `tracingOverlay.collector` | `http://randoli-otel-collector` | The collector, without a port. The overlay sends to 4318 |

### Models

The chart sets no model variable. `LLM_PROVIDER` picks the provider's profile in the agent, and the
profile gives every role its model, its settings and its prices. See
[Choosing the models](#choosing-the-models).

## Troubleshooting
- If you see this log message with `llm.provider: aws`: "The security token included in the request is invalid", check that `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are in the credentials secret, that they reach the randoli-sre-agent pod as environment variables, and that `AWS_REGION` is the right region.
