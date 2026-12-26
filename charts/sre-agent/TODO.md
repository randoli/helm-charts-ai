Conditionally Installed (Based on umbrella values)
- OpenCost MCP -> aiAgent.enabled && cost.enabled
- Tempo MCP -> DONE (templates/mcp/mcp-tempo): CR-only, points at <observability.tempoUrl>/api/mcp
- Loki MCP -> DONE (templates/mcp/mcp-loki): Deployment+Service+CR via randoli/loki-mcp image
- Promethus MCP -> DONE (templates/mcp/mcp-prometheus): Deployment+Service+CR via ghcr.io/tjhop/prometheus-mcp-server, queries observability.prometheusUrl
- Kubernetes/Openshift MCP -> DONE on Kubernetes (templates/mcp/mcp-kubernetes, auto-disabled on OpenShift via global.openshift.enabled)

TODO
- Agent MCP -> 
- RandoliPlatformMCP -> DONE (templates/mcp/mcp-platform): CR-only, off by default (mcpServers.platform.enabled), points at ${CONTROLPLANE_URL}/appdir/mcp/mcp with spec.auth.type randoli-keycloak and a randoli-cluster-id header from CLUSTER_ID (randoli-agent-secret, or mcpServers.platform.clusterId); platform-mcp answers only about that cluster. Tools: namespaces, workloads, incidents and monitors, all read-only (the dashboard tools were removed from platform-mcp). The platform-mcp Deployment (not in this chart) needs TROUBLESHOOTING_BASE_URL, CLUSTER_RESOURCES_BASE_URL and INCIDENTS_BASE_URL. Needs the updated MCPConfiguration CRD (url pattern + auth field): Helm never upgrades crds/, so existing installs must `kubectl apply -f crds/mcpconfigurations-crd.yaml` before enabling it.

Customer Managed (Will be added to docs)
- GitHub (Auth via github app)
- ArgoCD
- Atlassian (research)
- Strimzi (Image needs to be built and published)
- Kyverno (Image needs to be built and published)

Model profiles
- Test the models of more families (nova, mistral, deepseek, qwen and gpt-oss on aws) and the quality preset on every route they run on: schema calls, held loop replies, forced tool calls, thinking types and prices. Then add their profiles to the recommendation service and their names to the llm.family and llm.preset enums in values.schema.json
