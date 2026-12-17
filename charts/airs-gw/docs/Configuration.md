## AIRS Gateway Configuration Variables

### General Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `replicaCount` | integer | `1` | Number of gateway pod replicas to deploy |
| `nameOverride` | string | `""` | Override for the chart name |
| `fullnameOverride` | string | `""` | Override for the full resource name |
| `autoRestart` | boolean | `false` | Enable automatic pod restart |

### Image Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `images.gatewayImage.repository` | string | `"registry.airs-gw.portkey.ai/gateway_enterprise"` | Gateway container image repository |
| `images.gatewayImage.pullPolicy` | string | `"IfNotPresent"` | Image pull policy for gateway |
| `images.gatewayImage.tag` | string | `"1.15.8"` | Gateway image tag |
| `images.dataserviceImage.repository` | string | `"registry.airs-gw.portkey.ai/data-service"` | Dataservice container image repository |
| `images.dataserviceImage.pullPolicy` | string | `"IfNotPresent"` | Image pull policy for dataservice |
| `images.dataserviceImage.tag` | string | `"1.2.8"` | Dataservice image tag |
| `images.redisImage.repository` | string | `"docker.io/redis"` | Redis container image repository |
| `images.redisImage.pullPolicy` | string | `"IfNotPresent"` | Image pull policy for Redis |
| `images.redisImage.tag` | string | `"7.2-alpine"` | Redis image tag |
| `images.minioImage.repository` | string | `"minio/minio"` | MinIO container image repository |
| `images.minioImage.pullPolicy` | string | `"IfNotPresent"` | Image pull policy for MinIO |
| `images.minioImage.tag` | string | `"RELEASE.2025-09-07T16-13-09Z"` | MinIO image tag |
| `images.etcdImage.repository` | string | `"quay.io/coreos/etcd"` | etcd container image repository |
| `images.etcdImage.pullPolicy` | string | `"IfNotPresent"` | Image pull policy for etcd |
| `images.etcdImage.tag` | string | `"v3.5.5"` | etcd image tag |
| `images.milvusImage.repository` | string | `"docker.io/milvusdb/milvus"` | Milvus container image repository |
| `images.milvusImage.pullPolicy` | string | `"IfNotPresent"` | Image pull policy for Milvus |
| `images.milvusImage.tag` | string | `"v2.3.21"` | Milvus image tag |
| `imagePullSecrets` | array | `[]` | Reference pre-existing registry secrets. Supports both string (`["my-secret"]`) and object (`[{name: "my-secret"}]`) forms |

### Image Credentials

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `imageCredentials[].name` | string | `"airsgatewayregistrycredentials"` | Name of the image pull secret |
| `imageCredentials[].create` | boolean | `true` | Whether to create the secret via the chart |
| `imageCredentials[].registry` | string | `"https://index.docker.io/v1/"` | Docker registry URL |
| `imageCredentials[].username` | string | `"<docker-user>"` | Docker registry username |
| `imageCredentials[].password` | string | `"<docker-pwd>"` | Docker registry password |
| `imageCredentials[].email` | string | `""` | Email for Docker registry (optional) |
| `imageCredentials[].auth` | string | `""` | Base64 encoded auth token (alternative to username/password) |

> **Note:** You can use `imagePullSecrets` to reference a secret created outside the chart, or `imageCredentials` to have the chart create one. Both can be used together — names are merged and deduplicated automatically. To use only a pre-existing secret, set `imageCredentials: []`.

### Vault Integration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `useVaultInjection` | boolean | `false` | Enable HashiCorp Vault secret injection |
| `vaultConfig.vaultHost` | string | `"vault.hashicorp.com"` | Vault server hostname |
| `vaultConfig.secretPath` | string | `"path/to/your/secret"` | Path to secrets in Vault |
| `vaultConfig.role` | string | `"your-vault-role"` | Vault role for authentication |
| `vaultConfig.kubernetesSecret` | string | `""` | Kubernetes secret name for Vault |

### Idira Secrets Manager Integration

Idira Secrets Manager can supply chart secrets through the [External Secrets Operator (ESO)](https://external-secrets.io) using ESO's built-in provider. No chart code changes are required: ESO materializes a standard Kubernetes Secret in the release namespace, and existing chart fields (`imagePullSecrets`, `environment.existingSecret`, `minio.authKey.existingSecret`) reference it by name.

> **Note:** for a video walkthrough of the JWT authenticator setup on the Idira side, see [How to setup Idira Secrets Manager for JWT authentication with External Secrets Operator](https://www.youtube.com/watch?v=4KTu5QFgIzQ).

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `SecretStore.spec.provider.conjur.url` | string | `""` | Idira tenant URL (e.g. `https://<tenant>.secretsmgr.cyberark.cloud`) |
| `SecretStore.spec.provider.conjur.auth.jwt.account` | string | `"conjur"` | Idira account name (Cloud tenants use `conjur`) |
| `SecretStore.spec.provider.conjur.auth.jwt.serviceID` | string | `""` | JWT authenticator service ID (e.g. `k8s-cluster-name`) |
| `SecretStore.spec.provider.conjur.auth.jwt.serviceAccountRef.name` | string | `""` | Kubernetes ServiceAccount whose projected JWT authenticates to Idira |
| `ExternalSecret.spec.refreshInterval` | duration | `"1h"` | Refresh cadence for pulling updates from Idira |
| `ExternalSecret.spec.target.name` | string | `""` | Name of the Kubernetes Secret ESO materializes. Reference this name from `environment.existingSecret` or `imagePullSecrets` |
| `ExternalSecret.spec.data[].secretKey` | string | `""` | Target key inside the materialized Secret (e.g. `PORTKEY_CLIENT_AUTH`) |
| `ExternalSecret.spec.data[].remoteRef.key` | string | `""` | Idira variable path (e.g. `data/portkey/airs-gw/client-auth`) |

> **Note:** the ESO provider identifier in `SecretStore.spec.provider.*` reflects ESO's upstream naming and is required verbatim for the config to work.

#### Wire-in Pattern

1. Create a `ServiceAccount` in the release namespace and register its projected JWT with the Idira JWT authenticator. Idira's Platform Discovery documents the Kubernetes host and permission grants.
2. Apply a `SecretStore` (or `ClusterSecretStore`) pointing at the Idira tenant URL and authenticator service ID.
3. Apply an `ExternalSecret` mapping variable paths to keys inside a target Secret (for example, `airs-gw-credentials`).
4. Point the chart at the materialized Secret in `values.yaml`:

```yaml
environment:
  create: false
  existingSecret: "airs-gw-credentials"
  secretKeys:
    - PORTKEY_CLIENT_AUTH
    - LOG_STORE_SECRET_KEY
    - REDIS_URL
imagePullSecrets:
  - name: airs-gw-registry
```

ESO's `refreshInterval` rotates the Kubernetes Secret in place. Combine with `autoRestart: true` (or an external reloader) if the gateway pods need to pick up rotated values without a manual restart.

### Environment Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `environment.create` | boolean | `true` | Create environment configuration |
| `environment.secret` | boolean | `true` | Deploy as Secret (true) or ConfigMap (false) |
| `environment.existingSecret` | string | `""` | Use existing Secret for sensitive values |
| `environment.secretKeys` | array | `[]` | List of keys to pull from existingSecret (recommended) |
| `environment.data` | object | `{...}` | Environment variables |

#### Secret Management Best Practices

**Option 1: Create New Secret/ConfigMap**
```yaml
environment:
  create: true
  data:
    SERVICE_NAME: "my-service"
    REDIS_URL: "redis://redis:6379"
```
- All values from `environment.data` are stored in a new Secret or ConfigMap
- Best for development or simple deployments

**Option 2: Use Existing Secret (Recommended)**
```yaml
environment:
  create: false
  existingSecret: "my-secret"
  secretKeys:  # List sensitive keys here
    - REDIS_URL
    - LOG_STORE_SECRET_KEY
  data:
    SERVICE_NAME: "my-service"
    PORT: "8787"
```
- **Recommended**
- Keys listed in `secretKeys` are pulled from the external secret
- Other keys in `data` are used as direct values
- Clear separation of sensitive vs non-sensitive configuration

**Option 3: Use Existing Secret (Lookup Pattern)**
```yaml
environment:
  create: false
  existingSecret: "my-secret"
  # No secretKeys specified
  data:
    SERVICE_NAME: "my-service"
    REDIS_URL: "redis://redis:6379"  # Fallback if not in secret
```
- Uses Kubernetes `lookup` to check if keys exist in secret
- Falls back to `data` values if keys not found in secret
- Less explicit about what's sensitive

**Option 4: Vault Injection**
```yaml
useVaultInjection: true
vaultConfig:
  vaultHost: "vault.example.com"
  secretPath: "secret/airs-gw"
  role: "airs-gw"
```
- All secrets are injected by HashiCorp Vault

#### Example: Setup with External Secret

**Step 1: Create the external secret**
```bash
kubectl create secret generic airs-gw-credentials \
  --from-literal=REDIS_URL='redis://user:pass@redis:6379' \
  --from-literal=LOG_STORE_ACCESS_KEY='AKIA...' \
  --from-literal=LOG_STORE_SECRET_KEY='secret-key...' \
  -n airs-gw
```

**Step 2: Configure values.yaml**
```yaml
environment:
  create: false
  existingSecret: "airs-gw-credentials"
  
  # List sensitive keys that come from the secret
  secretKeys:
    - REDIS_URL
    - LOG_STORE_ACCESS_KEY
    - LOG_STORE_SECRET_KEY
  
  # All other configuration
  data:
    SERVICE_NAME: "airsgateway"
    PORT: "8787"
    LOG_STORE: "s3"
    LOG_STORE_REGION: "us-east-1"
```

**Benefits:**
- Secrets managed separately from configuration
- Clear separation of sensitive vs non-sensitive values
- Works with external secret managers (AWS Secrets Manager, Azure Key Vault, etc.)

### Application Environment Variables

> **Note**: These variables are configured under `environment.data`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `environment.data.SERVICE_NAME` | string | `"airsgateway"` | Service name identifier |
| `environment.data.PORT` | string | `"8787"` | Gateway service port |
| `environment.data.LOG_STORE` | string | `"control_plane"` | Log storage backend (e.g., s3, azure) |
| `environment.data.ANALYTICS_STORE` | string | `"control_plane"` | Analytics storage backend (e.g., clickhouse) |
| `environment.data.LOG_STORE_REGION` | string | `""` | AWS/Azure region for log storage |
| `environment.data.LOG_STORE_ACCESS_KEY` | string | `""` | Access key for log storage (consider using secretKeys) |
| `environment.data.LOG_STORE_SECRET_KEY` | string | `""` | Secret key for log storage (consider using secretKeys) |
| `environment.data.LOG_STORE_GENERATIONS_BUCKET` | string | `""` | S3/Azure bucket for generation logs |
| `environment.data.LOG_STORE_BASEPATH` | string | `""` | Base path within log storage bucket |
| `environment.data.AWS_ASSUME_ROLE_ACCESS_KEY_ID` | string | `""` | Access key for AWS role assumption (consider using secretKeys) |
| `environment.data.AWS_ASSUME_ROLE_SECRET_ACCESS_KEY` | string | `""` | Secret key for AWS role assumption (consider using secretKeys) |
| `environment.data.AWS_ASSUME_ROLE_REGION` | string | `""` | AWS region for role assumption |
| `environment.data.AZURE_AUTH_MODE` | string | `""` | Azure authentication mode (`workload`, `managed`, `entra`) |
| `environment.data.AZURE_MANAGED_CLIENT_ID` | string | `""` | Azure managed identity client ID (used when `AZURE_AUTH_MODE=managed`) |
| `environment.data.AZURE_ENTRA_CLIENT_ID` | string | `""` | Azure Entra (service principal) client ID (used when `AZURE_AUTH_MODE=entra`) |
| `environment.data.AZURE_ENTRA_CLIENT_SECRET` | string | `""` | Azure Entra client secret (used when `AZURE_AUTH_MODE=entra`, consider using secretKeys) |
| `environment.data.AZURE_ENTRA_TENANT_ID` | string | `""` | Azure Entra tenant ID (used when `AZURE_AUTH_MODE=entra`) |
| `environment.data.AZURE_STORAGE_ACCOUNT` | string | `""` | Azure storage account name |
| `environment.data.AZURE_STORAGE_CONTAINER` | string | `""` | Azure storage container name |
| `environment.data.GCP_AUTH_MODE` | string | `""` | GCP authentication mode (`workload`). Required for both GCS log storage and Vertex AI workload identity |
| `environment.data.GCP_WIF_AUDIENCE` | string | `""` | Workload Identity Federation audience (used with `GCP_AUTH_MODE=workload` outside GKE; when unset the GKE metadata server is used) |
| `environment.data.CACHE_STORE` | string | `"redis"` | Cache storage backend (minimum Redis version: 6.2) |
| `environment.data.REDIS_URL` | string | `"redis://redis:6379"` | Redis connection URL (consider using secretKeys if contains auth) |
| `environment.data.REDIS_TLS_ENABLED` | string | `"false"` | Enable TLS for Redis connection |
| `environment.data.REDIS_MODE` | string | `""` | Redis deployment mode (standalone/cluster) |
| `environment.data.PORTKEY_CLIENT_AUTH` | string | `""` | Client authentication configuration |
| `environment.data.ORGANISATIONS_TO_SYNC` | string | `""` | Organizations to synchronize |
| `environment.data.SERVER_MODE` | string | `""` | Server operation mode |
| `environment.data.MCP_PORT` | string | `""` | MCP service port |

### Service Account

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `serviceAccount.create` | boolean | `true` | Create a service account |
| `serviceAccount.automount` | boolean | `true` | Automatically mount service account credentials |
| `serviceAccount.annotations` | object | `{}` | Annotations for the service account |
| `serviceAccount.name` | string | `""` | Service account name (auto-generated if empty) |

### Pod Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `podAnnotations` | object | `{}` | Annotations to add to gateway pods |
| `podLabels` | object | `{}` | Labels to add to gateway pods |
| `podSecurityContext` | object | `{}` | Security context for pods |
| `securityContext` | object | `{}` | Security context for containers |

### Service Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `service.type` | string | `"NodePort"` | Kubernetes service type |
| `service.port` | integer | `8787` | Service port |
| `service.additionalLabels` | object | `{}` | Additional labels for the service |
| `service.annotations` | object | `{}` | Annotations for the service |

### Ingress Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `ingress.enabled` | boolean | `false` | Enable ingress resource |
| `ingress.hostname` | string | `""` | Ingress hostname |
| `ingress.ingressClassName` | string | `"nginx"` | Ingress class name |
| `ingress.annotations` | object | `{}` | Ingress annotations |
| `ingress.labels` | object | `{}` | Ingress labels |
| `ingress.tls` | array | `[]` | TLS configuration for ingress |
| `ingress.hostBased` | boolean | `false` | `true` for host-based routing (separate hostnames for gateway and MCP), `false` for path-based routing (same hostname, different paths) |
| `ingress.mcpHostname` | string | `""` | MCP hostname, only used when `hostBased` is `true`. Defaults to `mcp.{hostname}` |
| `ingress.mcpPath` | string | `"/mcp"` | MCP path, only used when `hostBased` is `false` |
| `ingress.gatewayPath` | string | `"/"` | Gateway path, only used when `hostBased` is `false` |

### Gateway API Configuration

Alternative to `ingress` for clusters running a [Gateway API](https://gateway-api.sigs.k8s.io/) implementation (Istio, Envoy Gateway, NGINX Gateway Fabric, GKE Gateway, Kong, ...). The Gateway API CRDs must already be installed in the cluster.

Setting `gatewayApi.enabled=true` renders:

- a `Gateway` (unless `gatewayApi.gateway.create=false`), and
- one `HTTPRoute` per enabled endpoint — `{fullname}` for the gateway and `{fullname}-mcp` for the MCP server, following the same `SERVER_MODE` gating as the ingress template.

Hostname and path semantics mirror the `ingress` block.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `gatewayApi.enabled` | boolean | `false` | Enable Gateway API resources |
| `gatewayApi.apiVersion` | string | `gateway.networking.k8s.io/v1` | API group/version of the generated resources. Use `gateway.networking.k8s.io/v1beta1` on older Gateway API installs |
| `gatewayApi.hostname` | string | `""` | Primary hostname. Leave empty in path-based mode to match any hostname |
| `gatewayApi.hostBased` | boolean | `false` | `true` for host-based routing (separate hostnames for gateway and MCP), `false` for path-based routing (same hostname, different paths) |
| `gatewayApi.mcpHostname` | string | `""` | MCP hostname, only used when `hostBased` is `true`. Defaults to `mcp.{hostname}` |
| `gatewayApi.mcpPath` | string | `"/mcp"` | MCP path, only used when `hostBased` is `false` |
| `gatewayApi.gatewayPath` | string | `"/"` | Gateway path, only used when `hostBased` is `false` |
| `gatewayApi.gateway.create` | boolean | `true` | Create a `Gateway`. Set to `false` to attach the HTTPRoutes to a Gateway managed outside the chart (requires `gatewayApi.httpRoute.parentRefs`) |
| `gatewayApi.gateway.name` | string | `""` | Gateway name (defaults to the release fullname) |
| `gatewayApi.gateway.namespace` | string | `""` | Gateway namespace (defaults to the release namespace). If set to a different namespace, `listener.allowedRoutes` must permit the release namespace (e.g. `from: All`), otherwise rendering fails |
| `gatewayApi.gateway.gatewayClassName` | string | `"istio"` | `GatewayClass` to use, e.g. `istio`, `envoy-gateway`, `nginx`, `gke-l7-global-external-managed` |
| `gatewayApi.gateway.annotations` | object | `{}` | Additional Gateway annotations |
| `gatewayApi.gateway.labels` | object | `{}` | Additional Gateway labels |
| `gatewayApi.gateway.addresses` | array | `[]` | Static addresses requested for the Gateway |
| `gatewayApi.gateway.infrastructure` | object | `{}` | Implementation-specific infrastructure settings (labels, annotations, `parametersRef`) |
| `gatewayApi.gateway.listener.name` | string | `"http"` | Listener name, also used as the HTTPRoute `sectionName` |
| `gatewayApi.gateway.listener.port` | integer | `80` | Listener port |
| `gatewayApi.gateway.listener.protocol` | string | `"HTTP"` | Listener protocol, `HTTP` or `HTTPS` |
| `gatewayApi.gateway.listener.hostname` | string | `""` | Restrict the listener to one hostname. Empty accepts the HTTPRoute hostnames |
| `gatewayApi.gateway.listener.tls.mode` | string | `"Terminate"` | TLS mode, only used when protocol is `HTTPS` |
| `gatewayApi.gateway.listener.tls.certificateRefs` | array | `[]` | Certificate Secret references. Required when protocol is `HTTPS` with mode `Terminate` |
| `gatewayApi.gateway.listener.tls.options` | object | `{}` | Implementation-specific TLS options |
| `gatewayApi.gateway.listener.allowedRoutes` | object | `{namespaces: {from: Same}}` | Which namespaces may attach routes to the listener |
| `gatewayApi.gateway.listeners` | array | `[]` | Fully override the generated listeners. When set, `listener` is ignored |
| `gatewayApi.httpRoute.annotations` | object | `{}` | Additional HTTPRoute annotations |
| `gatewayApi.httpRoute.labels` | object | `{}` | Additional HTTPRoute labels |
| `gatewayApi.httpRoute.parentRefs` | array | `[]` | Gateways the HTTPRoutes attach to. Defaults to the chart-managed Gateway. Required when `gateway.create` is `false` |
| `gatewayApi.httpRoute.filters` | array | `[]` | Filters applied to every generated rule |
| `gatewayApi.httpRoute.timeouts` | object | `{}` | Timeouts applied to every generated rule, e.g. `request: 60s` |

#### Example: path-based routing behind an Envoy Gateway with TLS

```yaml
gatewayApi:
  enabled: true
  hostname: airs-gw.example.com
  hostBased: false
  gatewayPath: /
  mcpPath: /mcp
  gateway:
    gatewayClassName: envoy-gateway
    listener:
      name: https
      port: 443
      protocol: HTTPS
      tls:
        certificateRefs:
          - name: airs-gw-tls
```

#### Example: host-based routing on a Gateway owned by the platform team

```yaml
gatewayApi:
  enabled: true
  hostname: airs-gw.example.com
  mcpHostname: mcp.example.com
  hostBased: true
  gateway:
    create: false
  httpRoute:
    parentRefs:
      - name: shared-gateway
        namespace: infra
        sectionName: https
```

### Resource Management

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `resources` | object | `{}` | CPU/memory resource requests and limits |

### Health Probes

> **Probe port auto-selection:** For `httpGet` probes, omit `httpGet.port` to have it default to the active server port — the gateway port (`PORT`, default `8787`) in `gateway`/`all` mode, or the MCP port (`MCP_PORT`, default `8788`) in `mcp` mode. Set `httpGet.port` explicitly to override. This prevents probes from targeting a port the process isn't listening on (e.g. probing `8787` while running in `mcp`-only mode).

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `livenessProbe.httpGet.path` | string | `"/v1/health"` | Liveness probe HTTP path |
| `livenessProbe.httpGet.port` | integer | active server port | Liveness probe port (auto-selected from `SERVER_MODE` when omitted) |
| `livenessProbe.initialDelaySeconds` | integer | `5` | Initial delay before liveness probe |
| `livenessProbe.periodSeconds` | integer | `60` | Liveness probe check interval |
| `livenessProbe.timeoutSeconds` | integer | `3` | Liveness probe timeout |
| `livenessProbe.failureThreshold` | integer | `3` | Liveness probe failure threshold |
| `readinessProbe.httpGet.path` | string | `"/v1/health"` | Readiness probe HTTP path |
| `readinessProbe.httpGet.port` | integer | active server port | Readiness probe port (auto-selected from `SERVER_MODE` when omitted) |
| `readinessProbe.initialDelaySeconds` | integer | `5` | Initial delay before readiness probe |
| `readinessProbe.periodSeconds` | integer | `60` | Readiness probe check interval |
| `readinessProbe.timeoutSeconds` | integer | `3` | Readiness probe timeout |
| `readinessProbe.successThreshold` | integer | `1` | Readiness probe success threshold |
| `readinessProbe.failureThreshold` | integer | `3` | Readiness probe failure threshold |

### Autoscaling (Gateway)

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `autoscaling.enabled` | boolean | `false` | Enable HPA for gateway |
| `autoscaling.minReplicas` | integer | `2` | Minimum number of replicas |
| `autoscaling.maxReplicas` | integer | `20` | Maximum number of replicas |
| `autoscaling.targetCPUUtilizationPercentage` | integer | `60` | Target CPU utilization percentage |
| `autoscaling.targetMemoryUtilizationPercentage` | integer | `60` | Target memory utilization percentage |
| `autoscaling.behavior.scaleUp.stabilizationWindowSeconds` | integer | `0` | Scale up stabilization window |
| `autoscaling.behavior.scaleUp.podScaleUpValue` | integer | `2` | Number of pods to add during scale up |
| `autoscaling.behavior.scaleUp.percentScaleUpValue` | integer | `100` | Percentage to scale up |
| `autoscaling.behavior.scaleUp.periodSeconds` | integer | `2` | Scale up evaluation period |
| `autoscaling.behavior.scaleDown.stabilizationWindowSeconds` | integer | `300` | Scale down stabilization window |
| `autoscaling.behavior.scaleDown.podScaleDownValue` | integer | `1` | Number of pods to remove during scale down |
| `autoscaling.behavior.scaleDown.periodSeconds` | integer | `60` | Scale down evaluation period |

### Advanced Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `volumes` | array | `[]` | Additional volumes for gateway pods |
| `volumeMounts` | array | `[]` | Additional volume mounts for gateway containers |
| `extraContainerConfig` | object | `{}` | Extra container configuration options |
| `topologySpreadConstraints` | array | `[]` | Topology spread constraints for pod distribution |
| `nodeSelector` | object | `{}` | Node selector for pod scheduling |
| `tolerations` | array | `[]` | Tolerations for pod scheduling |
| `affinity` | object | `{}` | Affinity rules for pod scheduling |

### Dataservice Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dataservice.name` | string | `"dataservice"` | Dataservice component name |
| `dataservice.enabled` | boolean | `false` | Enable dataservice component |
| `dataservice.containerPort` | integer | `8081` | Container port for dataservice |
| `dataservice.env.DEBUG_ENABLED` | boolean | `false` | Enable debug mode |
| `dataservice.env.SERVICE_NAME` | string | `"airsgateway-dataservice"` | Service name for dataservice |

### Dataservice Deployment

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dataservice.deployment.autoRestart` | boolean | `true` | Enable automatic restart |
| `dataservice.deployment.replicas` | integer | `1` | Number of dataservice replicas |
| `dataservice.deployment.labels` | object | `{}` | Labels for dataservice deployment |
| `dataservice.deployment.selectorLabels` | object | `{}` | Selector labels for dataservice |
| `dataservice.deployment.annotations` | object | `{}` | Annotations for dataservice deployment |
| `dataservice.deployment.podSecurityContext` | object | `{}` | Pod security context |
| `dataservice.deployment.securityContext` | object | `{}` | Container security context |
| `dataservice.deployment.resources` | object | `{}` | Resource requests and limits |
| `dataservice.deployment.extraEnv` | array | `[]` | Additional environment variables |
| `dataservice.deployment.extraContainerConfig` | object | `{}` | Extra container configuration |
| `dataservice.deployment.topologySpreadConstraints` | array | `[]` | Topology spread constraints |
| `dataservice.deployment.nodeSelector` | object | `{}` | Node selector |
| `dataservice.deployment.tolerations` | array | `[]` | Tolerations |
| `dataservice.deployment.affinity` | object | `{}` | Affinity rules |
| `dataservice.deployment.volumes` | array | `[]` | Additional volumes |
| `dataservice.deployment.volumeMounts` | array | `[]` | Additional volume mounts |

### Dataservice Probes

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dataservice.deployment.startupProbe.httpGet.path` | string | `"/health"` | Startup probe path |
| `dataservice.deployment.startupProbe.httpGet.port` | integer | `8081` | Startup probe port |
| `dataservice.deployment.startupProbe.initialDelaySeconds` | integer | `60` | Startup probe initial delay |
| `dataservice.deployment.startupProbe.failureThreshold` | integer | `3` | Startup probe failure threshold |
| `dataservice.deployment.startupProbe.periodSeconds` | integer | `10` | Startup probe period |
| `dataservice.deployment.startupProbe.timeoutSeconds` | integer | `1` | Startup probe timeout |
| `dataservice.deployment.livenessProbe.httpGet.path` | string | `"/health"` | Liveness probe path |
| `dataservice.deployment.livenessProbe.httpGet.port` | integer | `8081` | Liveness probe port |
| `dataservice.deployment.livenessProbe.failureThreshold` | integer | `3` | Liveness probe failure threshold |
| `dataservice.deployment.livenessProbe.periodSeconds` | integer | `10` | Liveness probe period |
| `dataservice.deployment.livenessProbe.timeoutSeconds` | integer | `1` | Liveness probe timeout |
| `dataservice.deployment.readinessProbe.httpGet.path` | string | `"/health"` | Readiness probe path |
| `dataservice.deployment.readinessProbe.httpGet.port` | integer | `8081` | Readiness probe port |
| `dataservice.deployment.readinessProbe.failureThreshold` | integer | `3` | Readiness probe failure threshold |
| `dataservice.deployment.readinessProbe.periodSeconds` | integer | `10` | Readiness probe period |
| `dataservice.deployment.readinessProbe.timeoutSeconds` | integer | `1` | Readiness probe timeout |

### Dataservice Service

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dataservice.service.type` | string | `"ClusterIP"` | Service type for dataservice |
| `dataservice.service.port` | integer | `8081` | Service port for dataservice |
| `dataservice.service.labels` | object | `{}` | Service labels |
| `dataservice.service.annotations` | object | `{}` | Service annotations |
| `dataservice.service.loadBalancerSourceRanges` | array | `[]` | Load balancer source ranges |
| `dataservice.service.loadBalancerIP` | string | `""` | Load balancer IP |

### Dataservice Service Account

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dataservice.serviceAccount.create` | boolean | `true` | Create service account for dataservice |
| `dataservice.serviceAccount.name` | string | `""` | Service account name |
| `dataservice.serviceAccount.labels` | object | `{}` | Service account labels |
| `dataservice.serviceAccount.annotations` | object | `{}` | Service account annotations |

### Dataservice Autoscaling

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dataservice.autoscaling.enabled` | boolean | `false` | Enable autoscaling for dataservice |
| `dataservice.autoscaling.createHpa` | boolean | `false` | Create HPA resource |
| `dataservice.autoscaling.minReplicas` | integer | `1` | Minimum replicas |
| `dataservice.autoscaling.maxReplicas` | integer | `5` | Maximum replicas |
| `dataservice.autoscaling.targetCPUUtilizationPercentage` | integer | `80` | Target CPU utilization |
| `dataservice.autoscaling.targetMemoryUtilizationPercentage` | integer | `80` | Target memory utilization |
| `dataservice.autoscaling.behavior.scaleUp.stabilizationWindowSeconds` | integer | `0` | Scale up stabilization window |
| `dataservice.autoscaling.behavior.scaleUp.podScaleUpValue` | integer | `2` | Pods to add during scale up |
| `dataservice.autoscaling.behavior.scaleUp.percentScaleUpValue` | integer | `100` | Percentage scale up value |
| `dataservice.autoscaling.behavior.scaleUp.periodSeconds` | integer | `2` | Scale up period |
| `dataservice.autoscaling.behavior.scaleDown.stabilizationWindowSeconds` | integer | `300` | Scale down stabilization window |
| `dataservice.autoscaling.behavior.scaleDown.podScaleDownValue` | integer | `1` | Pods to remove during scale down |
| `dataservice.autoscaling.behavior.scaleDown.periodSeconds` | integer | `60` | Scale down period |

### Redis Configuration

> **Note**: Minimum supported Redis version is **6.2**.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `redis.name` | string | `"redis"` | Redis component name |
| `redis.containerPort` | integer | `6379` | Redis container port |
| `redis.resources` | object | `{}` | Resource requests and limits for Redis |

### MinIO Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `minio.name` | string | `"minio"` | MinIO component name |
| `minio.enabled` | boolean | `false` | Enable MinIO deployment |
| `minio.apiPort` | integer | `9000` | MinIO API port |
| `minio.consolePort` | integer | `9001` | MinIO WebUI console port |

#### MinIO Secret

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `minio.authKey.create` | boolean | `true` | Create MinIO credentials secret. Mutually exclusive with `existingSecret` |
| `minio.authKey.existingSecret` | string | `""` | Use an existing secret for MinIO credentials instead of creating one |
| `minio.authKey.accessKey` | string | `""` | MinIO root username / access key. **Required** when `create: true` (no default) |
| `minio.authKey.secretKey` | string | `""` | MinIO root password / secret key. **Required** when `create: true` (no default) |

> **Note:** When MinIO is enabled with `authKey.create: true`, both `accessKey` and `secretKey` must be set explicitly — the chart no longer ships default credentials and rendering will fail fast if either is empty. Alternatively, set `authKey.existingSecret` (with `create: false`) to supply credentials from a pre-existing Secret. Setting both `create: true` and `existingSecret` is rejected.

#### MinIO StatefulSet

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `minio.statefulSet.labels` | object | `{}` | Labels for MinIO StatefulSet |
| `minio.statefulSet.annotations` | object | `{}` | Annotations for MinIO StatefulSet |
| `minio.statefulSet.podSecurityContext` | object | `{}` | Pod security context |
| `minio.statefulSet.securityContext` | object | `{}` | Container security context |
| `minio.statefulSet.resources` | object | `{}` | Resource requests and limits |
| `minio.statefulSet.nodeSelector` | object | `{}` | Node selector for scheduling |
| `minio.statefulSet.tolerations` | array | `[]` | Tolerations for scheduling |
| `minio.statefulSet.affinity` | object | `{}` | Affinity rules for scheduling |

#### MinIO Service

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `minio.service.type` | string | `"ClusterIP"` | MinIO service type |
| `minio.service.labels` | object | `{}` | Service labels |
| `minio.service.annotations` | object | `{}` | Service annotations |

#### MinIO Persistence

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `minio.persistence.enabled` | boolean | `true` | Enable persistent storage for MinIO |
| `minio.persistence.size` | string | `"10Gi"` | Storage size for MinIO data |
| `minio.persistence.storageClassName` | string | `""` | Storage class for MinIO PVC |
| `minio.persistence.accessMode` | string | `"ReadWriteOnce"` | PVC access mode |

### Milvus Configuration

> **Note**: Milvus requires MinIO for object storage. Enable MinIO (`minio.enabled: true`) when using Milvus.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `milvus.enabled` | boolean | `false` | Enable Milvus vector database deployment |

#### Milvus etcd Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `milvus.etcd.port` | integer | `2379` | etcd client port |
| `milvus.etcd.env.autoCompactionMode` | string | `"revision"` | etcd auto compaction mode |
| `milvus.etcd.env.autoCompactionRetention` | string | `"1000"` | etcd auto compaction retention |
| `milvus.etcd.env.quotaBackendBytes` | string | `"4294967296"` | etcd backend quota in bytes |
| `milvus.etcd.env.snapshotCount` | string | `"50000"` | etcd snapshot count |
| `milvus.etcd.persistence.enabled` | boolean | `true` | Enable persistent storage for etcd |
| `milvus.etcd.persistence.size` | string | `"10Gi"` | Storage size for etcd data |
| `milvus.etcd.persistence.storageClassName` | string | `""` | Storage class for etcd PVC |
| `milvus.etcd.service.serviceType` | string | `"ClusterIP"` | etcd service type |
| `milvus.etcd.service.labels` | object | `{}` | etcd service labels |
| `milvus.etcd.service.annotations` | object | `{}` | etcd service annotations |
| `milvus.etcd.resources` | object | `{}` | Resource requests and limits for etcd |
| `milvus.etcd.statefulSet.labels` | object | `{}` | Labels for etcd StatefulSet |
| `milvus.etcd.statefulSet.annotations` | object | `{}` | Annotations for etcd StatefulSet |
| `milvus.etcd.statefulSet.podSecurityContext` | object | `{}` | Pod security context |
| `milvus.etcd.statefulSet.securityContext` | object | `{}` | Container security context |
| `milvus.etcd.statefulSet.nodeSelector` | object | `{}` | Node selector for scheduling |
| `milvus.etcd.statefulSet.tolerations` | array | `[]` | Tolerations for scheduling |
| `milvus.etcd.statefulSet.affinity` | object | `{}` | Affinity rules for scheduling |

#### Milvus Server Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `milvus.milvus.grpcPort` | integer | `19530` | Milvus gRPC port |
| `milvus.milvus.httpPort` | integer | `9091` | Milvus HTTP port |
| `milvus.milvus.persistence.enabled` | boolean | `true` | Enable persistent storage for Milvus |
| `milvus.milvus.persistence.size` | string | `"10Gi"` | Storage size for Milvus data |
| `milvus.milvus.persistence.storageClassName` | string | `""` | Storage class for Milvus PVC |
| `milvus.milvus.persistence.accessMode` | string | `"ReadWriteOnce"` | PVC access mode |
| `milvus.milvus.service.serviceType` | string | `"ClusterIP"` | Milvus service type |
| `milvus.milvus.service.labels` | object | `{}` | Milvus service labels |
| `milvus.milvus.service.annotations` | object | `{}` | Milvus service annotations |
| `milvus.milvus.resources` | object | `{}` | Resource requests and limits for Milvus |
| `milvus.milvus.statefulSet.labels` | object | `{}` | Labels for Milvus StatefulSet |
| `milvus.milvus.statefulSet.annotations` | object | `{}` | Annotations for Milvus StatefulSet |
| `milvus.milvus.statefulSet.podSecurityContext` | object | `{}` | Pod security context |
| `milvus.milvus.statefulSet.securityContext` | object | `{}` | Container security context |
| `milvus.milvus.statefulSet.nodeSelector` | object | `{}` | Node selector for scheduling |
| `milvus.milvus.statefulSet.tolerations` | array | `[]` | Tolerations for scheduling |
| `milvus.milvus.statefulSet.affinity` | object | `{}` | Affinity rules for scheduling |