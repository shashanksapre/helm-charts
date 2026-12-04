# Helm Charts

A collection of generic Helm charts for deploying applications to Kubernetes. Each chart is purpose-built for a specific workload type — pick the one that matches what your app does.

---

## Charts

### `web-service`

A long-running application that serves HTTP traffic.

**Use this for:** REST APIs, GraphQL servers, Next.js apps, gRPC services, any app that binds to a port and receives requests.

**Kubernetes resources:** `Deployment`, `Service`, `Ingress`, `ServiceAccount`, `HPA`, `PDB`, `AuthorizationPolicy` (Istio, optional)

```bash
helm install my-api ../helm-charts/web-service -f helm-values.yaml
```

#### Istio AuthorizationPolicy (ambient mode)

Set `authorizationPolicy.enabled: true`. How the policy is rendered depends on whether traffic to the service goes through a waypoint:

| `waypoint.enabled` | Enforced by | Attached via                         | Allowed rule fields                                            |
| ------------------ | ----------- | ------------------------------------ | -------------------------------------------------------------- |
| `false`            | ztunnel     | `selector` (pod labels)              | L4 only: principals, namespaces, ipBlocks, ports               |
| `true`             | waypoint    | `targetRefs` → the chart's `Service` | L4 + L7: methods, paths, hosts, requestPrincipals, `request.*` |

Without a waypoint, L7 fields make `helm template` fail; ztunnel can't enforce them and would deny traffic. With a waypoint, the Service is labeled `istio.io/use-waypoint` (disable with `waypoint.labelService: false` if the namespace is already labeled). `waypoint.lockdown: true` adds a ztunnel policy so the pods only accept traffic from the waypoint's identity, which stops callers from bypassing the waypoint.

```yaml
# No waypoint — L4 only
authorizationPolicy:
  enabled: true
  rules:
    - from:
        - source:
            namespaces: ["frontend"]
```

```yaml
# With waypoint — L7 rules
authorizationPolicy:
  enabled: true
  rules:
    - from:
        - source:
            namespaces: ["frontend"]
      to:
        - operation:
            methods: ["GET"]
            paths: ["/api/*"]
  waypoint:
    enabled: true
    name: waypoint
    lockdown: true
```

---

### `worker`

A long-running application that processes work in the background, with no inbound traffic.

**Use this for:** Queue consumers (SQS, Kafka, RabbitMQ), event stream processors, background job runners.

**Kubernetes resources:** `Deployment`, `ServiceAccount`

```bash
helm install my-worker ../helm-charts/worker -f helm-values.yaml
```

---

### `cronjob`

A task that runs on a schedule and then exits.

**Use this for:** Nightly exports, report generation, periodic cleanup, scheduled syncs.

**Kubernetes resources:** `CronJob`, `ServiceAccount`

```bash
helm install my-cronjob ../helm-charts/cronjob -f helm-values.yaml
```

---

### `job`

A task that runs once to completion and then exits.

**Use this for:** Database migrations, one-off data backups, seed scripts. Typically run as part of a deploy pipeline.

**Kubernetes resources:** `Job`, `ServiceAccount`

```bash
helm install my-job ../helm-charts/job -f helm-values.yaml
```

---

## General Usage

### Installing a chart

```bash
helm install <release-name> ../helm-charts/<chart> -f helm-values.yaml
```

### Upgrading a release

```bash
helm upgrade <release-name> ../helm-charts/<chart> -f helm-values.yaml
```

### Uninstalling a release

```bash
helm uninstall <release-name>
```

### Dry run (preview rendered templates without deploying)

```bash
helm install <release-name> ../helm-charts/<chart> -f helm-values.yaml --dry-run
```

### Debugging template rendering

```bash
helm template <release-name> ../helm-charts/<chart> -f helm-values.yaml
```

---

## Per-service Values Files

Each chart has a `values.yaml` with sensible defaults. You override these per service with your own values file — the chart itself never changes.

The charts live here in `https://github.com/username/helm-charts`. The values files live in each app's own repository, alongside its source code and `Dockerfile`:

```
my-node-api/          ← app repo
├── src/
├── Dockerfile
└── helm-values.yaml  ← references this repo for the chart
```

Deploy referencing this repo by path:

```bash
helm install my-node-api ../helm-charts/web-service -f helm-values.yaml
```

---

## Choosing the Right Chart

| Your app...                                  | Use           |
| -------------------------------------------- | ------------- |
| Listens on a port and handles requests       | `web-service` |
| Reads from a queue or stream continuously    | `worker`      |
| Runs on a schedule (e.g. every night at 2am) | `cronjob`     |
| Runs once and exits (e.g. db migrate)        | `job`         |

---

## Common values across all charts

All charts share these top-level values:

| Value                   | Description                                        | Default        |
| ----------------------- | -------------------------------------------------- | -------------- |
| `image.repository`      | Container image repository                         | `""`           |
| `image.tag`             | Image tag (defaults to `appVersion` in Chart.yaml) | `""`           |
| `image.pullPolicy`      | Image pull policy                                  | `IfNotPresent` |
| `serviceAccount.create` | Whether to create a ServiceAccount                 | `true`         |
| `env`                   | List of environment variables                      | `[]`           |
| `envFrom`               | Load env vars from ConfigMaps or Secrets           | `[]`           |
| `resources`             | CPU and memory requests/limits                     | `{}`           |
| `volumes`               | Volumes to attach to the pod                       | `[]`           |
| `volumeMounts`          | Volume mounts inside the container                 | `[]`           |
| `nodeSelector`          | Node selector constraints                          | `{}`           |
| `tolerations`           | Pod tolerations                                    | `[]`           |
| `affinity`              | Pod affinity rules                                 | `{}`           |

Refer to each chart's own `values.yaml` for the full list of available options.
