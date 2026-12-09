# GitLab installation

## 0. Installation decisions

- Dedicated worker node for GitLab with taint `dedicated=gitlab:NoSchedule` and label `dedicated=gitlab`.
- CloudNativePG PostgreSQL cluster. Scheduled backups to the Garage S3 bucket using the Barman Cloud plugin.
- Redis created by the existing Redis operator.
- Envoy Gateway. Existing `cluster-gateway` Gateway in `infra` namespace.
- TLS from an mkcert cert/key stored in Vault and synced with ExternalSecret into `gitlab-tls` secret in `infra` namespace. The certificate must cover both `gitlab.anyman.homelab` and `kas.anyman.homelab`.
- CA trust from Vault: mkcert and Harbor CAs injected into GitLab pods. Install the mkcert CA on clients and runners as well.
- Existing Harbor container registry as the external registry via GitLab's Harbor integration.
- In-cluster S3-compatible object store using Garage.
- Git over SSH exposed through a Gateway API TCP listener on port 22.
- `longhorn-no-replicas` StorageClass for Gitaly, PostgreSQL, Redis and Garage because there is a single dedicated node.
- GitLab related pods scheduled to the dedicated node via `dedicated=gitlab` label + toleration `dedicated=gitlab:NoSchedule`.
- No GitLab Runner is installed by this chart. Register and configure a runner separately before testing CI/CD.


---

## 1. Prerequisites

### 1.0 Preflight checks

Before applying the manifests:

- Point `gitlab.anyman.homelab` and `kas.anyman.homelab` at the external address of `infra/cluster-gateway`.
- Ensure the load balancer and firewall forward TCP ports `443` and `22` to the Gateway. Port `22` must not already be in use by another listener.
- Create the TLS certificate with both names in its subject alternative names, for example:
  ```bash
  mkcert gitlab.anyman.homelab kas.anyman.homelab
  ```
  With multiple names, mkcert normally writes `gitlab.anyman.homelab+1.pem` and `gitlab.anyman.homelab+1-key.pem`; rename them to the filenames used in section 1.5 or adjust the Vault commands. Install the mkcert root CA on browsers, Git clients and CI runners that will use these internal names.
- Verify that the cluster meets the GitLab chart `10.6.3` prerequisites. In particular, chart `10.6.x` requires Kubernetes `1.30` or later. The configuration below uses `TCPRoute` in `gateway.networking.k8s.io/v1`, which requires Gateway API `1.6` or later; for an older external Envoy Gateway, set `gitlab.gitlab-shell.gatewayRoute.apiVersion: gateway.networking.k8s.io/v1alpha2` and use `v1alpha2` for the manual route as well.
- Ensure the CloudNativePG operator and its Barman Cloud plugin, the Redis operator, External Secrets Operator, Envoy Gateway and the `longhorn-no-replicas` StorageClass are installed and healthy.
- Provision enough CPU, memory and disk for GitLab, PostgreSQL, Redis and Garage. GitLab's current single-node baseline is 8 vCPU and 16 GB RAM. The volume sizes below are starting points, not retention or capacity guarantees; monitor them and increase them before they fill.
- Confirm Helm is available and note that chart `10.6.3` installs GitLab `19.6.2`.


Apply the installation in dependency order and check readiness at each checkpoint:

1. Worker node and namespace.
2. Garage, its buckets and access key.
3. Harbor robot and Vault values.
4. ExternalSecrets; verify every target Secret before continuing.
5. Garage ObjectStore, CNPG cluster/database/backups and Redis; wait for healthy database and Redis resources.
6. Gateway listeners and Envoy policies.
7. GitLab Helm release and its routes.
8. Harbor integration and the post-install tests in section 4.

### 1.1 New worker node

Add taint and label to new worker node during the join.

```
apiVersion: kubeadm.k8s.io/v1beta4
kind: JoinConfiguration
discovery:
  bootstrapToken:
    apiServerEndpoint: "<control-plane-ip>:6443"
    token: "<token>"
    caCertHashes:
      - "sha256:<hash>"
nodeRegistration:
  taints:
    - key: "dedicated"
      value: "gitlab"
      effect: "NoSchedule"
  kubeletExtraArgs:
    - name: "node-labels"
      value: "dedicated=gitlab"
```
Create a join command for the new worker node.
```
kubeadm token create --print-join-command
```
Take `control-plane-ip`, `token` and the hexadecimal portion of the discovery hash from the join command. Put those values in `join-config.yaml`, then join the node using only the configuration-file command:

```bash
kubeadm join --config join-config.yaml
```

### 1.2 Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: gitlab
  labels:
    allow-cluster-gateway: "true"
```

### 1.3 Garage object storage

**Add Garage helm chart**
```
helm repo add garage https://garagehq.deuxfleurs.fr/_helm
helm repo update
```

**Custom values for Garage installation**
```yaml
fullnameOverride: gitlab-garage

garage:
  singleNode: true

  s3:
    api:
      region: garage

persistence:
  enabled: true

  meta:
    storageClass: longhorn-no-replicas
    size: 1Gi

  data:
    storageClass: longhorn-no-replicas
    size: 20Gi

service:
  s3:
    api:
      port: 3900

nodeSelector:
  dedicated: gitlab

tolerations:
  - key: dedicated
    operator: Equal
    value: gitlab
    effect: NoSchedule

resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: "1"
    memory: 1Gi

readinessProbe:
  httpGet:
    path: /health
    port: 3903
  initialDelaySeconds: 10
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health
    port: 3903
  initialDelaySeconds: 20
  periodSeconds: 20
```
**Install Garage Helm chart**
```
helm upgrade --install garage garage/garage \
  --namespace gitlab \
  --version 0.10.7 \
  --values garage-values.yaml
```
The resulting in-cluster S3 endpoint is:
`http://gitlab-garage.gitlab.svc.cluster.local:3900`

**Create buckets and a Garage access key after gitlab-garage-0 is ready**

```bash
NS=gitlab
POD=gitlab-garage-0

buckets="
gitlab-artifacts
gitlab-lfs
gitlab-uploads
gitlab-packages
gitlab-mr-diffs
gitlab-dependency-proxy
gitlab-ci-secure-files
gitlab-terraform-state
gitlab-backups
gitlab-backups-tmp
gitlab-agent-plan-content
gitlab-ci-catalog-bundles
gitlab-duo-session-capsules
gitlab-pages
registry
runner-cache
"

for bucket in $buckets; do
  kubectl exec -n "$NS" "$POD" -- /garage bucket info "$bucket" >/dev/null 2>&1 ||
    kubectl exec -n "$NS" "$POD" -- /garage bucket create "$bucket"
done

kubectl exec -n "$NS" "$POD" -- /garage key create gitlab-app-key
# Save the displayed Key ID and Secret key securely, then grant access:
for bucket in $buckets; do
  kubectl exec -n "$NS" "$POD" -- \
    /garage bucket allow \
      --read \
      --write \
      --key gitlab-app-key \
      "$bucket"
done
```

### 1.4 GitLab project in Harbor

1. Create the Harbor project, for example `gitlab`.

   Use one project per GitLab group if you want stronger isolation, for example `gitlab-platform`.

2. Create a robot account scoped to that project:

```bash
HARBOR_URL="https://harbor.anyman.homelab"
HARBOR_USER="admin"
HARBOR_PASSWORD='<harbor-admin-password>'

curl -fsS -X POST \
  -u "$HARBOR_USER:$HARBOR_PASSWORD" \
  -H "Content-Type: application/json" \
  "$HARBOR_URL/api/v2.0/robots" \
  --data '{
    "name": "ci",
    "description": "GitLab CI push and pull",
    "level": "project",
    "duration": -1,
    "permissions": [
      {
        "kind": "project",
        "namespace": "gitlab",
        "access": [
          {
            "resource": "repository",
            "action": "pull"
          },
          {
            "resource": "repository",
            "action": "push"
          }
        ]
      }
    ]
  }'
```

The returned username is typically `robot$gitlab+ci`. **Save the token. Harbor does not show it again!**

### 1.5 Vault secrets

**Store required secrets in Vault**

`vault kv put` replaces the data at a KV v2 path. Use `vault kv patch` for subsequent partial updates so later commands do not remove keys written by earlier commands.

```bash
# TLS certificate for gitlab + kas listeners and the initial root password
vault kv put k8s/homelab/gitlab \
  gitlab-cert=@gitlab.anyman.homelab.pem \
  gitlab-key=@gitlab.anyman.homelab-key.pem \
  root-password='<choose-a-root-password>'

# mkcert root CA
# Already available at k8s/homelab/mkcert in key ca.crt

# Harbor CA (same secret you already use for Harbor)
# Already available at k8s/homelab/harbor in key harbor-ca-cert

# Harbor robot for GitLab CI
vault kv patch k8s/homelab/gitlab \
  harbor-username='robot$gitlab+ci' \
  harbor-password='<harbor robot token from step 1.4>'

# Redis auth
vault kv patch k8s/homelab/gitlab redis-password='<generate-strong-password>'

# Garage S3 credentials
vault kv patch k8s/homelab/gitlab \
  garage-access-key-id='<generated key from step 1.3>' \
  garage-secret-key='<generated secret from step 1.3>'
```

The `remoteRef.key` values below are relative to the path configured in the `vault-backend` ClusterSecretStore. Verify that the synchronized secrets contain every expected key before continuing. The initial root-password Secret is used during initialization; changing it later in Vault does not rotate the GitLab root user's password.

### 1.6 ExternalSecrets

```yaml
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-tls
  namespace: infra
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-tls
    deletionPolicy: Retain
    template:
      type: kubernetes.io/tls
  data:
    - secretKey: tls.crt
      remoteRef:
        key: gitlab
        property: gitlab-cert
    - secretKey: tls.key
      remoteRef:
        key: gitlab
        property: gitlab-key
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-initial-root-password
  namespace: gitlab
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-initial-root-password
    deletionPolicy: Retain
  data:
    - secretKey: password
      remoteRef:
        key: gitlab
        property: root-password
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-ca-cert
  namespace: gitlab
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-ca-cert
    deletionPolicy: Retain
  data:
    - secretKey: mkcert-ca.crt
      remoteRef:
        key: mkcert
        property: ca.crt
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: harbor-ca-cert
  namespace: gitlab
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: harbor-ca-cert
    deletionPolicy: Retain
  data:
    - secretKey: harbor-ca.crt
      remoteRef:
        key: harbor
        property: harbor-ca-cert
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-redis-auth
  namespace: gitlab
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-redis-auth
    deletionPolicy: Retain
  data:
    - secretKey: password
      remoteRef:
        key: gitlab
        property: redis-password
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-harbor-credentials
  namespace: gitlab
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-harbor-credentials
    deletionPolicy: Retain
  data:
    - secretKey: username
      remoteRef:
        key: gitlab
        property: harbor-username
    - secretKey: password
      remoteRef:
        key: gitlab
        property: harbor-password
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-object-storage
  namespace: gitlab
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-object-storage
    deletionPolicy: Retain
    template:
      type: Opaque
      data:
        # Used by GitLab Rails/Workhorse.
        connection: |
          provider: AWS
          region: garage
          endpoint: http://gitlab-garage.gitlab.svc.cluster.local:3900
          path_style: true
          aws_signature_version: 4
          enable_signature_v4_streaming: false
          aws_access_key_id: {{ printf "%q" .garage_access_key_id }}
          aws_secret_access_key: {{ printf "%q" .garage_secret_key }}

        # Used by GitLab Toolbox backup/restore via s3cmd.
        config: |
          [default]
          access_key = {{ .garage_access_key_id }}
          secret_key = {{ .garage_secret_key }}
          host_base = gitlab-garage.gitlab.svc.cluster.local:3900
          host_bucket = gitlab-garage.gitlab.svc.cluster.local:3900
          bucket_location = garage
          use_https = False
          signature_v2 = False

  data:
    - secretKey: garage_access_key_id
      remoteRef:
        key: gitlab
        property: garage-access-key-id
    - secretKey: garage_secret_key
      remoteRef:
        key: gitlab
        property: garage-secret-key
---
apiVersion: generators.external-secrets.io/v1alpha1
kind: VaultDynamicSecret
metadata:
  name: gitlab-db-backup-aws
  namespace: gitlab
spec:
  path: "aws/creds/db-backup-role"
  method: GET
  provider:
    server: https://vault.anyman.homelab:8200
    auth:
      kubernetes:
        mountPath: homelab-k8s
        role: external-secrets
    caBundle: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUVqakNDQXZhZ0F3SUJBZ0lSQUl6UmxpUzNqeGRyZ1IrbXZaMXZBRm93RFFZSktvWklodmNOQVFFTEJRQXcKZ2FreEhqQWNCZ05WQkFvVEZXMXJZMlZ5ZENCa1pYWmxiRzl3YldWdWRDQkRRVEUvTUQwR0ExVUVDd3cyUkVWVApTMVJQVUMwNE5rSk1VVkZOWEU5dGFYTjBZV3BoUUVSRlUwdFVUMUF0T0RaQ1RGRlJUU0FvUVc1emMya2dUbmx0CllXNHBNVVl3UkFZRFZRUURERDF0YTJObGNuUWdSRVZUUzFSUFVDMDROa0pNVVZGTlhFOXRhWE4wWVdwaFFFUkYKVTB0VVQxQXRPRFpDVEZGUlRTQW9RVzV6YzJrZ1RubHRZVzRwTUI0WERUSTJNREl3TlRFek5EVTBObG9YRFRJNApNRFV3TlRFeU5EVTBObG93YWpFbk1DVUdBMVVFQ2hNZWJXdGpaWEowSUdSbGRtVnNiM0J0Wlc1MElHTmxjblJwClptbGpZWFJsTVQ4d1BRWURWUVFMRERaRVJWTkxWRTlRTFRnMlFreFJVVTFjVDIxcGMzUmhhbUZBUkVWVFMxUlAKVUMwNE5rSk1VVkZOSUNoQmJuTnphU0JPZVcxaGJpa3dnZ0VpTUEwR0NTcUdTSWIzRFFFQkFRVUFBNElCRHdBdwpnZ0VLQW9JQkFRRGFuTlBoVDNTNC9GOHhQZW9VQ09wR05LSVJYREhTaUY5SFBhOE1sY1hRZWNyRGtxREF1eHNpCkFGVlc4VVF6WUJwbU9taWFLR3hHd3M5SlA1RUFUZW9JWlJrQjM3bDQ5eUwrbjFIWjN6SzZkTm4rYVgwKzd0bEkKQk85cEVxQ2wwc2NaMkpUT0JJV1FXUVhGS2dKWW0vNkxDM21GaHZJRUpWK3ZEbkFPK1Z5NDRxWWE0REgwSE1ZaQplRW5yR21HK1FNZUhjRXZxTXZrcnZ4c3J3K0NtdVdOdVJFWHhTV2Vwck5JZTVUZzR6UVhFRzc1VUtveC9BTzFqCk9Lc0NhVExUSTlyanZIQ3o3UGJuOTZBZGNZeDRsY0xST0hFeUFqaW5SN0ZjdjFQdlVZSjV6YXZTbHpyTERkNm0KWG94aVF4S1IyS0pocGVNZFJOaWw2RWpXeU5rT0ZkRmpBZ01CQUFHamJ6QnRNQTRHQTFVZER3RUIvd1FFQXdJRgpvREFUQmdOVkhTVUVEREFLQmdnckJnRUZCUWNEQVRBZkJnTlZIU01FR0RBV2dCUlZPRGs0akpuSnovdWwwem9SCkd1a1dwcTVUOWpBbEJnTlZIUkVFSGpBY2doUjJZWFZzZEM1aGJubHRZVzR1YUc5dFpXeGhZb2NFd0tnQmx6QU4KQmdrcWhraUc5dzBCQVFzRkFBT0NBWUVBWnFwU1FaZDJMUmkxQXN3MmgzMTVGVWRyWUNtbVZCenFsM3VNMTVpcgo4Q0czRjhVL2JPZlUvdkF1cGF1T2ZrUmljV2VIRjNwM0pmamRsMHhHenJCamtTR2szMWxWdW5scnBoSlVBZzk2CnVIeWVZU2N3c2pMc3V1YTUrRGFMRjVpQnh6MzdncTczcmFkN2dyUjNuQXBmUUNSQS9yeTZ0Q3prdmo3ZU9VRlQKOXpTYXVXK09mS3FNNjJzcHpFajdtYUVDK3U2eU5lcnRoc3NyTXYrYXAxT1ppb2tpcUNrZjl0dU9YSTRRRFQ1VQpSTCt4a2k4Q1BvUndCeWo0NTZMNzNqMGpUSUtiNFcwMEFSa0JsdUlUTnJ3M2JJU2c0d0pUb3Jvai9QTUN6RVFsClU2WWhrUGhsVS9rK1Z0eStVbVpmcGV2K1plYm1DbFdJZjRQU1ZWWmgzQnE3bzJtVmxLQjQ3UFYrUk9jTUtlY24KNnhMbGpYS0wvS1cwNDNVeEpVN3k4MHhhNGNpVURBdEhNWUVZMjBTY1BISnpKd1ZSNUFxOGtxaDBMRVVLVWpqSQpnMmV4UzlOZnB2bEpsWjRDRFR6KzVTdENZNkJzSDNMSFFZdGE1bVh1Z1hiOGJ3MUVPMTUvK3ZlS1kxeUp3VEIrCklIbzJ0ZDd0S3dSOTE4eFJlTWk5dmRvNAotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-db-backup-credentials
  namespace: gitlab
spec:
  refreshInterval: 60m
  dataFrom:
    - sourceRef:
        generatorRef:
          apiVersion: generators.external-secrets.io/v1alpha1
          kind: VaultDynamicSecret
          name: gitlab-db-backup-aws

  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore

  target:
    name: gitlab-db-backup-credentials
    creationPolicy: Owner
    template:
      engineVersion: v2
      data:
        AWS_ACCESS_KEY_ID: "{{ .access_key }}"
        AWS_SECRET_ACCESS_KEY: "{{ .secret_key }}"
        AWS_SESSION_TOKEN: "{{ .security_token }}"
        AWS_DEFAULT_REGION: "{{ .aws_region }}"

  data:
    - secretKey: aws_region
      remoteRef:
        key: etcd-backup
        property: AWS_REGION
```

### 1.7 PostgreSQL database

```yaml
---
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: gitlab-db
  namespace: gitlab
spec:
  instances: 2
  imageName: ghcr.io/cloudnative-pg/postgresql:18

  plugins:
    - name: barman-cloud.cloudnative-pg.io
      isWALArchiver: true
      parameters:
        barmanObjectName: gitlab-db-garage

  storage:
    storageClass: longhorn-no-replicas
    size: 5Gi

  affinity:
    tolerations:
      - effect: NoSchedule
        key: dedicated
        value: gitlab

    nodeSelector:
      dedicated: gitlab

  postgresql:
    parameters:
      max_connections: "200"
  bootstrap:
    initdb:
      database: gitlabhq_production
      owner: gitlab
      encoding: UTF8
---
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata:
  name: gitlabhq-production-extensions
  namespace: gitlab
spec:
  cluster:
    name: gitlab-db
  name: gitlabhq_production
  owner: gitlab
  extensions:
    - name: amcheck
    - name: btree_gist
    - name: pg_trgm
    - name: plpgsql
    - name: pg_stat_statements
---
apiVersion: barmancloud.cnpg.io/v1
kind: ObjectStore
metadata:
  name: gitlab-db-s3
  namespace: gitlab
spec:
  retentionPolicy: "14d"
  configuration:
    destinationPath: "s3://homelab-db-backup-f334d2a80cb9c603/cnpg/gitlab"
    s3Credentials:
      accessKeyId:
        name: gitlab-db-backup-credentials
        key: AWS_ACCESS_KEY_ID
      secretAccessKey:
        name: gitlab-db-backup-credentials
        key: AWS_SECRET_ACCESS_KEY
      sessionToken:
        name: gitlab-db-backup-credentials
        key: AWS_SESSION_TOKEN
      region:
        name: gitlab-db-backup-credentials
        key: AWS_DEFAULT_REGION
    wal:
      compression: gzip
      maxParallel: 2
    data:
      compression: gzip
      jobs: 2
---
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: gitlab-db-daily
  namespace: gitlab
spec:
  schedule: "0 0 15 * * *"
  cluster:
    name: gitlab-db
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
  immediate: true
  target: prefer-standby
  backupOwnerReference: self
  suspend: false
```

**CNPG creates secret `gitlab-db-app` in `gitlab` namespace with key `password`, which is referenced by the GitLab Helm values in chapter 2.**

### 1.8 Redis cache

```yaml
apiVersion: redis.redis.opstreelabs.in/v1beta2
kind: Redis
metadata:
  name: gitlab-redis
  namespace: gitlab
spec:
  podSecurityContext:
    runAsUser: 1000
    fsGroup: 1000
  kubernetesConfig:
    image: quay.io/opstree/redis:v8.4.2
    imagePullPolicy: IfNotPresent
    redisSecret:
      name: gitlab-redis-auth
      key: password
    resources:
      requests:
        cpu: 250m
        memory: 512Mi
      limits:
        cpu: "1"
        memory: 1Gi
  redisExporter:
    enabled: false
    image: none
  storage:
    volumeClaimTemplate:
      spec:
        storageClassName: longhorn-no-replicas
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi

  nodeSelector:
    dedicated: gitlab

  tolerations:
    - effect: NoSchedule
      key: dedicated
      value: gitlab
```

GitLab uses this single Redis instance for queues, shared state and cache. Verify that its `maxmemory-policy` is `noeviction`; evicting queue or shared-state keys can lose work.

### 1.9 Gateway listeners

Merge these listeners into the existing `Gateway` `cluster-gateway` in `infra` namespace.

```yaml
spec:
  listeners:
    - name: gitlab-web
      protocol: HTTPS
      port: 443
      hostname: gitlab.anyman.homelab
      tls:
        mode: Terminate
        certificateRefs:
          - group: ""
            kind: Secret
            name: gitlab-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              allow-cluster-gateway: "true"

    - name: kas-web
      protocol: HTTPS
      port: 443
      hostname: kas.anyman.homelab
      tls:
        mode: Terminate
        certificateRefs:
          - group: ""
            kind: Secret
            name: gitlab-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              allow-cluster-gateway: "true"

    - name: gitlab-ssh
      protocol: TCP
      port: 22
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              allow-cluster-gateway: "true"
```

### 1.10 Envoy traffic policies

Because the Gateway is in `infra` namespace and the GitLab release is in `gitlab` namespace, the chart cannot render listener-scoped `ClientTrafficPolicy` objects there. Create those manually in `infra` namespace. This configuration also disables chart-managed Envoy policies with `global.gatewayApi.configureEnvoy: false`, so create the KAS `BackendTrafficPolicy` manually in the `gitlab` namespace.

```yaml
---
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: gitlab-web-escaped-slashes
  namespace: infra
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: cluster-gateway
      sectionName: gitlab-web
  path:
    escapedSlashesAction: KeepUnchanged
---
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: kas-alpn
  namespace: infra
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: cluster-gateway
      sectionName: kas-web
  tls:
    alpnProtocols:
      - h2
      - http/1.1
---
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: BackendTrafficPolicy
metadata:
  name: kas-use-client-protocol
  namespace: gitlab
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: gitlab-kas
  useClientProtocol: true
```

The first policy is required for GitLab API paths such as `/api/v4/projects/group%2Fproject`. The second keeps HTTP/2/gRPC working for KAS while still accepting HTTP/1.1. The `BackendTrafficPolicy` preserves the client protocol toward KAS and is required when advertising `grpcs://kas.anyman.homelab`. It intentionally targets only the main KAS route, not the `/k8s-proxy` route.

If you use the manual KAS route fallback in section 2.3, change the backend policy's `targetRefs[0].name` to `gitlab-kas-manual`. If you do not want to manage this backend policy, either enable chart-managed Envoy backend policies with `global.gatewayApi.configureEnvoy: true` while retaining the manual listener policies, or change `global.appConfig.gitlab_kas.externalUrl` to `wss://kas.anyman.homelab`.

### 1.11 Optional HTTP to HTTPS redirect

The chart's `httpToHttpsRedirect` only applies to a chart-managed Gateway. For the external Gateway, if you want port 80 redirects, add an HTTP listener and route.

Gateway listener fragment:

```yaml
    - name: http-default
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              allow-cluster-gateway: "true"
```

Route:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: gitlab-http-redirect
  namespace: gitlab
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: cluster-gateway
      namespace: infra
      sectionName: http-default
  hostnames:
    - gitlab.anyman.homelab
    - kas.anyman.homelab
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
            port: 443
```

## 2. GitLab

### 2.1 GitLab Helm values

```yaml
global:
  hosts:
    domain: anyman.homelab
    https: true
    gitlab: {}
    kas:
      https: true
    ssh: gitlab.anyman.homelab

  initialRootPassword:
    secret: gitlab-initial-root-password
    key: password

  gatewayApi:
    enabled: true
    installEnvoy: false
    configureCertmanager: false
    configureEnvoy: false
    gatewayRef:
      name: cluster-gateway
      namespace: infra

  ingress:
    enabled: false

  nginx-ingress:
    enabled: false

  nodeSelector:
    dedicated: gitlab
  tolerations:
    - key: dedicated
      operator: Equal
      value: gitlab
      effect: NoSchedule

  psql:
    host: gitlab-db-rw.gitlab.svc.cluster.local
    port: 5432
    database: gitlabhq_production
    username: gitlab
    password:
      useSecret: true
      secret: gitlab-db-app
      key: password

  redis:
    host: gitlab-redis.gitlab.svc.cluster.local
    port: 6379
    database: 0
    auth:
      enabled: true
      secret: gitlab-redis-auth
      key: password

  certificates:
    customCAs:
      - secret: gitlab-ca-cert
        keys:
          - mkcert-ca.crt
      - secret: harbor-ca-cert
        keys:
          - harbor-ca.crt

  shell:
    port: 22

  appConfig:
    gitlab_kas:
      externalUrl: grpcs://kas.anyman.homelab
    object_store:
      enabled: true
      # Internal-only S3 endpoint: let Workhorse proxy downloads instead of
      # redirecting browsers/runners to an unreachable cluster DNS name.
      proxy_download: true
      connection:
        secret: gitlab-object-storage
        key: connection
    artifacts:
      bucket: gitlab-artifacts
    lfs:
      bucket: gitlab-lfs
    uploads:
      bucket: gitlab-uploads
    packages:
      bucket: gitlab-packages
    externalDiffs:
      enabled: true
      bucket: gitlab-mr-diffs
    dependencyProxy:
      enabled: true
      bucket: gitlab-dependency-proxy
    ciSecureFiles:
      enabled: true
      bucket: gitlab-ci-secure-files
    terraformState:
      enabled: true
      bucket: gitlab-terraform-state
    backups:
      bucket: gitlab-backups
      tmpBucket: gitlab-backups-tmp

  # Harbor is the registry; fully disable GitLab's registry integration.
  registry:
    enabled: false

# Do not install bundled/external subcharts onto the dedicated node.
installCertmanager: false
prometheus:
  install: false
gitlab-runner:
  install: false
registry:
  enabled: false

gatewayApiResources:
  class:
    enabled: false
    name: envoy

gitlab:
  webservice:
    minReplicas: 1
    maxReplicas: 1
    resources:
      requests:
        cpu: 500m
        memory: 2Gi
      limits:
        cpu: "2"
        memory: 4Gi
    gatewayRoute:
      sectionName: gitlab-web
      timeouts:
        request: 300s
        backendRequest: 300s

  sidekiq:
    minReplicas: 1
    maxReplicas: 1

  gitaly:
    persistence:
      enabled: true
      storageClass: longhorn-no-replicas
      size: 20Gi

  gitlab-shell:
    minReplicas: 1
    gatewayRoute:
      sectionName: gitlab-ssh

  kas:
    minReplicas: 1
    gatewayRoute:
      sectionName: kas-web

  toolbox:
    enabled: true
    backups:
      objectStorage:
        backend: s3
        config:
          secret: gitlab-object-storage
          key: config
      # Enable after the manual backup test in section 4 succeeds:
      # cron:
      #   enabled: true
      #   schedule: "0 1 * * *"
```

Notes:

- `global.nodeSelector`/`global.tolerations` do not reliably cover externally maintained subcharts. That is why cert-manager, Prometheus, Runner and registry are disabled here.
- If you later expose Garage externally with a trusted hostname/certificate, you may set `global.appConfig.object_store.proxy_download: false` to use presigned redirects.
- `global.certificates.customCAs` requires one certificate per key and the key name must end in `.crt`.
- The chart cannot render Gateway-scoped Envoy policies when the Gateway is external and in another namespace; the manual `ClientTrafficPolicy` objects above cover that. With `configureEnvoy: false`, the manual KAS `BackendTrafficPolicy` is also required.
- GitLab backups do not include the Rails secrets. Back up the generated `<release>-rails-secret` securely after installation and whenever it is replaced. Also copy GitLab, PostgreSQL and object-storage backups off the dedicated node; storing them only in this Garage instance is not disaster recovery.
- The `registry`, `gitlab-pages`, `runner-cache`, `gitlab-agent-plan-content`, `gitlab-ci-catalog-bundles` and `gitlab-duo-session-capsules` buckets are unused until their corresponding features are configured. They can be omitted from a minimal installation.
- Outgoing email is not configured by this document. Password-reset and notification emails require separate SMTP settings. Public sign-up should normally be disabled after creating the required users.
- The bundled Prometheus and GitLab Runner are disabled. Configure scraping and alerts in the existing monitoring stack, including pod, PVC, backup-job and certificate-expiry alerts.

### 2.2 Install / upgrade GitLab chart

Chart `10.6.3` installs GitLab `19.6.2`. Before future upgrades, review the chart upgrade notes, back up GitLab and its secrets, and wait for background migrations to finish between required upgrade steps.

```bash
helm repo add gitlab https://charts.gitlab.io
helm repo update

helm upgrade --install gitlab gitlab/gitlab \
  --version 10.6.3 \
  --namespace gitlab \
  --values gitlab-values.yaml \
  --timeout 30m
```

### 2.3 Chart-managed routes vs manual fallback

With the values above, the chart should render these routes automatically:

| Route | Parent listener | Backend |
|---|---|---|
| Webservice `HTTPRoute` | `gitlab-web` | `gitlab-webservice-default:8181` |
| KAS `HTTPRoute` | `kas-web` | `gitlab-kas:8150` |
| KAS k8s-proxy `HTTPRoute` | `kas-web` path `/k8s-proxy` | `gitlab-kas:8154` |
| GitLab Shell `TCPRoute` | `gitlab-ssh` | `gitlab-gitlab-shell:22` |

Prefer chart-managed routes so backend service/port changes stay in sync.

If you need to manage routes manually, disable the chart routes and apply the fallback below:

```yaml
# Add to gitlab-values.yaml if managing routes manually:
# gitlab:
#   webservice:
#     gatewayRoute:
#       enabled: false
#   kas:
#     gatewayRoute:
#       enabled: false
#   gitlab-shell:
#     gatewayRoute:
#       enabled: false
```

```yaml
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: gitlab-web-manual
  namespace: gitlab
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: cluster-gateway
      namespace: infra
      sectionName: gitlab-web
  hostnames:
    - gitlab.anyman.homelab
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: gitlab-webservice-default
          port: 8181
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: gitlab-kas-manual
  namespace: gitlab
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: cluster-gateway
      namespace: infra
      sectionName: kas-web
  hostnames:
    - kas.anyman.homelab
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /k8s-proxy
      backendRefs:
        - name: gitlab-kas
          port: 8154
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: gitlab-kas
          port: 8150
---
apiVersion: gateway.networking.k8s.io/v1
kind: TCPRoute
metadata:
  name: gitlab-ssh-manual
  namespace: gitlab
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: cluster-gateway
      namespace: infra
      sectionName: gitlab-ssh
  rules:
    - backendRefs:
        - name: gitlab-gitlab-shell
          port: 22
```

## 3. Harbor integration

### 3.1 GitLab side

Before creating the integration you must addd harbor hostname to list of local IP addresses and domain names that hooks and integrations can access in Gitlab. Otherwise
SSRF protection blocks harbor because `harbor.anyman.homelab` resolves to a local/private address. 

1. Sign in to GitLab as an administrator.
2. In the upper-right corner, select Admin.
3. In the left sidebar, select Settings → Network.
4. Expand Outbound requests.
5. Find Local IP addresses and domain names that hooks and integrations can access.
6. Add `harbor.anyman.homelab:443`. Use only the hostname and port—not https:// and no trailing path. If Harbor uses a different HTTPS port, replace 443 accordingly. You can also use harbor.anyman.homelab without a port, but that permits all ports on that hostname.
7. Select Save changes.

```bash
PRIVATE_TOKEN='<gitlab-root-token>'
GROUP='<group-id-or-path>'   # URL-encode nested paths, e.g. platform%2Fteam
HARBOR_ROBOT_TOKEN='<robot-token>'

payload="$(
  jq -n \
    --arg username 'robot$gitlab+ci' \
    --arg password "$HARBOR_ROBOT_TOKEN" \
    '{
      active: true,
      url: "https://harbor.anyman.homelab",
      project_name: "gitlab",
      username: $username,
      password: $password
    }'
)"

curl --silent --show-error --fail-with-body \
  --request PUT \
  --header "PRIVATE-TOKEN: $PRIVATE_TOKEN" \
  --header "Content-Type: application/json" \
  --url "https://gitlab.anyman.homelab/api/v4/groups/$GROUP/integrations/harbor" \
  --data "$payload"
```

For a single project instead:

```bash
PROJECT='<project-id-or-url-encoded-path>'

curl --fail --request PUT \
  -H "PRIVATE-TOKEN: $PRIVATE_TOKEN" \
  -H "Content-Type: application/json" \
  "https://gitlab.anyman.homelab/api/v4/projects/$PROJECT/integrations/harbor" \
  --data '{
    "active": true,
    "url": "https://harbor.anyman.homelab",
    "project_name": "gitlab",
    "username": "robot$gitlab+ci",
    "password": "<robot-token>"
  }'
```

After activation, GitLab CI automatically exposes:

- `$HARBOR_USERNAME`
- `$HARBOR_HOST`
- `$HARBOR_OCI`
- `$HARBOR_PASSWORD`
- `$HARBOR_URL`
- `$HARBOR_PROJECT`

Do not expect `$CI_REGISTRY` to point at Harbor. The built-in registry is disabled; pipelines use the `$HARBOR_*` variables.

### 3.2 Example pipeline jobs

The following Docker-in-Docker example requires a runner with privileged mode enabled, a `Dockerfile` in the project root and access to the Docker Hub images (or equivalent images mirrored to Harbor). Both the job container and the DinD daemon must trust the Harbor CA. Privileged DinD weakens container isolation; use a dedicated, appropriately trusted runner or a rootless image-build alternative where possible.

Use `HARBOR_HOST`, not `HARBOR_URL`, in Docker image references because `HARBOR_URL` includes the URL scheme.

```yaml
build-image:
  stage: build
  image: docker:27-cli
  services:
    - name: docker:27-dind
      alias: docker
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: /certs
    DOCKER_TLS_VERIFY: "1"
    DOCKER_CERT_PATH: "$DOCKER_TLS_CERTDIR/client"
  script:
    - echo "$HARBOR_PASSWORD" | docker login "$HARBOR_HOST" -u "$HARBOR_USERNAME" --password-stdin
    - docker build -t "$HARBOR_HOST/$HARBOR_PROJECT/$CI_PROJECT_NAME:$CI_COMMIT_SHA" .
    - docker push "$HARBOR_HOST/$HARBOR_PROJECT/$CI_PROJECT_NAME:$CI_COMMIT_SHA"
```

OCI Helm chart push, assuming a chart exists in `./chart`:

```yaml
helm-push:
  stage: deploy
  image:
    name: dtzar/helm-kubectl:3.19.0
    entrypoint: [""]
  script:
    - echo "$HARBOR_PASSWORD" | helm registry login "$HARBOR_HOST" -u "$HARBOR_USERNAME" --password-stdin
    - helm package ./chart
    - helm push ./*.tgz "$HARBOR_OCI/$HARBOR_PROJECT"
```

The Harbor project must exist before the first push. Rotate the non-expiring robot token periodically, or create the robot with a finite lifetime and a documented renewal process.

## 4. Post-install validation and feature tests

Run these tests in order. Stop and investigate failed prerequisite checks before continuing to feature tests. Use a dedicated test project and non-admin user rather than testing against production data.

### 4.1 Installation health and initial security

Check that all dependencies, secrets, routes and claims are ready:

```bash
helm status gitlab -n gitlab
kubectl -n gitlab get externalsecrets
kubectl -n infra get externalsecret gitlab-tls
kubectl -n gitlab get clusters.postgresql.cnpg.io
kubectl -n gitlab get objectstores.barmancloud.cnpg.io
kubectl -n gitlab get scheduledbackups.postgresql.cnpg.io
kubectl -n gitlab get redis.redis.opstreelabs.in
kubectl -n gitlab get pods,pvc
kubectl -n gitlab get httproutes,tcproutes
kubectl -n infra get clienttrafficpolicies
kubectl -n gitlab get backendtrafficpolicies
```

Expected results:

- ExternalSecrets report `SecretSynced` and all expected keys exist in their target Secrets.
- The CNPG cluster is healthy, its plugin sidecars are running and the Garage ObjectStore is ready.
- Pods are `Running` and ready, completed migration jobs are `Completed`, and PVCs are `Bound`.
- Routes are accepted and programmed. If not, inspect their `status` and the matching Gateway listener and policies.

Check HTTPS and GitLab readiness from a client that trusts the mkcert CA:

```bash
curl --fail --silent --show-error https://gitlab.anyman.homelab/-/liveness
curl --fail --silent --show-error https://gitlab.anyman.homelab/-/readiness
```

Run GitLab's built-in configuration check from the Toolbox pod:

```bash
TOOLBOX=$(kubectl -n gitlab get pods \
  -l app=toolbox,release=gitlab \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n gitlab exec "$TOOLBOX" -- gitlab-rake gitlab:check SANITIZE=true
```

Retrieve the initial password only if needed, then sign in as `root`:

```bash
kubectl -n gitlab get secret gitlab-initial-root-password \
  -o jsonpath='{.data.password}' | base64 --decode; echo
```

After the first sign-in:

1. Rotate the root password in GitLab. Updating only the Vault initial-password value does not rotate the account password.
2. Create a named administrator and avoid using root for routine work.
3. Disable public sign-up unless it is required.
4. Create a non-admin test user, a test group and a project named `gitlab-smoke-test` with an initial README.
5. Create a personal access token for the test user with the `api`, `read_repository`, `write_repository` and `read_registry` scopes. Do not commit it or paste it into GitLab CI logs.

Set variables used by the remaining API examples:

```bash
GITLAB_URL="https://gitlab.anyman.homelab"
PROJECT_PATH="<group>/gitlab-smoke-test"
PROJECT_ID="<numeric-project-id>"
GITLAB_USERNAME="<test-user>"
read -rsp "GitLab token: " GITLAB_TOKEN; echo
```

### 4.2 API and escaped-slash routing

Query the project by its URL-encoded path:

```bash
ENCODED_PROJECT_PATH=${PROJECT_PATH//\//%2F}
curl --fail --silent --show-error \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "$GITLAB_URL/api/v4/projects/$ENCODED_PROJECT_PATH"
```

Expected result: HTTP 200 and JSON for `gitlab-smoke-test`. A 404 or a gateway parsing error here indicates that the `gitlab-web-escaped-slashes` policy is missing or not accepted.

### 4.3 Repository access over HTTPS and SSH

For HTTPS, clone using the test username and personal access token when prompted:

```bash
git clone "$GITLAB_URL/$PROJECT_PATH.git"
cd gitlab-smoke-test
git config user.name "$GITLAB_USERNAME"
git config user.email "<test-user-email>"
printf '\nHTTPS smoke test\n' >> README.md
git add README.md
git commit -m "Test HTTPS repository access"
git push origin HEAD:main
```

Expected result: the commit is visible in the GitLab UI.

For SSH, add the test user's SSH public key in GitLab, verify the presented host key through a trusted channel, and run:

```bash
ssh -T -p 22 git@gitlab.anyman.homelab
```

Expected result: `Welcome to GitLab, @<username>!` or the equivalent successful authentication message. Then test a complete clone and push:

```bash
cd ..
git clone "git@gitlab.anyman.homelab:$PROJECT_PATH.git" gitlab-smoke-test-ssh
cd gitlab-smoke-test-ssh
git config user.name "$GITLAB_USERNAME"
git config user.email "<test-user-email>"
printf '\nSSH smoke test\n' >> README.md
git add README.md
git commit -m "Test SSH repository access"
git push origin HEAD:main
```

If TCP/22 fails before SSH authentication, check the external load balancer, the `gitlab-ssh` listener and the `TCPRoute`, rather than GitLab user permissions.

### 4.4 Issues, uploads, merge requests and Git LFS

In the test project:

1. Create an issue, attach a small file to its description, save it and download the attachment. This tests the `gitlab-uploads` bucket.
2. Create a `feature/smoke-test` branch, change a file and open a merge request.
3. Confirm that the diff renders, add a comment and merge the request. This exercises Git, Sidekiq, PostgreSQL, Redis and the `gitlab-mr-diffs` bucket.

Test LFS upload and download with a fresh clone:

```bash
cd ../gitlab-smoke-test
git lfs install
git lfs track "*.bin"
dd if=/dev/urandom of=lfs-smoke.bin bs=1M count=1
sha256sum lfs-smoke.bin > /tmp/lfs-smoke.sha256
git add .gitattributes lfs-smoke.bin
git commit -m "Test Git LFS storage"
git push origin HEAD:main

cd ..
git clone "$GITLAB_URL/$PROJECT_PATH.git" gitlab-smoke-test-lfs
cd gitlab-smoke-test-lfs
git lfs pull
sha256sum -c /tmp/lfs-smoke.sha256
```

Expected result: the checksum is `OK`. Also confirm that the UI shows `lfs-smoke.bin` as an LFS file.

### 4.5 CI/CD, job artifacts and the package registry

**Prerequisite:** Register at least one runner and confirm that it is online and permitted to run jobs for this project. The chart installed above deliberately does not install a runner. Configure the runner and its helper image to trust the mkcert CA. Without a runner, the expected result is a pipeline that remains `pending`, not a completed test.

Add the following `.gitlab-ci.yml` to the test project:

```yaml
stages: [test, publish]

smoke-test:
  stage: test
  image: alpine:3.22
  script:
    - echo "GitLab CI smoke test for $CI_PROJECT_PATH" | tee smoke-result.txt
  artifacts:
    paths:
      - smoke-result.txt
    expire_in: 1 day

publish-package:
  stage: publish
  image: curlimages/curl:8.16.0
  script:
    - echo "Generic package smoke test" > package.txt
    - >
      curl --fail --location
      --header "JOB-TOKEN: ${CI_JOB_TOKEN}"
      --upload-file package.txt
      "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/generic/gitlab-smoke/${CI_PIPELINE_ID}/package.txt"
```

Commit and push it to `main`. Expected results:

- Both jobs succeed and the log contains the smoke-test text.
- `smoke-result.txt` can be downloaded from the `smoke-test` job, validating the `gitlab-artifacts` bucket.
- A `gitlab-smoke` generic package appears in the project's package registry with the pipeline ID as its version, validating the `gitlab-packages` bucket.

Runner caching is not configured by this document; creating `runner-cache` alone does not enable it.

### 4.6 Harbor image build and pull

Use the runner prerequisites and corrected Docker-in-Docker job from section 3.2. Change the pipeline's stage list to `stages: [test, build, publish]`, append the `build-image` job and commit this `Dockerfile`:

```dockerfile
FROM alpine:3.22
CMD ["sh", "-c", "echo GitLab Harbor smoke test"]
```

Expected results:

- `build-image` logs in, builds and pushes successfully.
- Harbor contains repository `$HARBOR_PROJECT/gitlab-smoke-test` with the commit SHA tag.
- From a Docker client that trusts the Harbor CA, the image can be pulled:
  ```bash
  docker pull harbor.anyman.homelab/gitlab/gitlab-smoke-test:<commit-sha>
  docker run --rm harbor.anyman.homelab/gitlab/gitlab-smoke-test:<commit-sha>
  ```

If Docker reports `x509`, install the CA in both the Docker client/daemon and the CI DinD service. If the job cannot start DinD, check the runner's privileged-mode and service configuration.

### 4.7 CI Secure Files

Upload a small Secure File using the API:

```bash
printf 'secure file smoke test\n' > secure-smoke.txt
curl --fail --silent --show-error --request POST \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --form "name=secure-smoke.txt" \
  --form "file=@secure-smoke.txt" \
  "$GITLAB_URL/api/v4/projects/$PROJECT_ID/secure_files"
```

Copy the returned numeric `id`, then download and compare it:

```bash
SECURE_FILE_ID="<returned-id>"
curl --fail --silent --show-error \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  --output secure-smoke-downloaded.txt \
  "$GITLAB_URL/api/v4/projects/$PROJECT_ID/secure_files/$SECURE_FILE_ID/download"
cmp secure-smoke.txt secure-smoke-downloaded.txt
```

Expected result: `cmp` produces no output and returns zero, validating the `gitlab-ci-secure-files` bucket.

### 4.8 Optional configured-feature tests

Run only the tests for features you intend to use.

#### Terraform/OpenTofu state

With OpenTofu installed, create a temporary directory containing this `main.tf`:

```hcl
terraform {
  backend "http" {}
}

output "smoke_test" {
  value = "GitLab Terraform state is working"
}
```

Initialize and apply the GitLab backend:

```bash
TF_ADDRESS="$GITLAB_URL/api/v4/projects/$PROJECT_ID/terraform/state/smoke-test"
tofu init \
  -backend-config="address=$TF_ADDRESS" \
  -backend-config="lock_address=$TF_ADDRESS/lock" \
  -backend-config="unlock_address=$TF_ADDRESS/lock" \
  -backend-config="username=$GITLAB_USERNAME" \
  -backend-config="password=$GITLAB_TOKEN" \
  -backend-config="lock_method=POST" \
  -backend-config="unlock_method=DELETE" \
  -backend-config="retry_wait_min=1"
tofu apply -auto-approve
curl --fail --silent --show-error \
  --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "$TF_ADDRESS"
```

Expected result: the apply succeeds and the final command returns state JSON containing `smoke_test`, validating the `gitlab-terraform-state` bucket.

#### Dependency Proxy

Enable Dependency Proxy for the test group, then use a token with the `read_registry` scope:

```bash
echo "$GITLAB_TOKEN" | docker login gitlab.anyman.homelab \
  -u "$GITLAB_USERNAME" --password-stdin
docker pull gitlab.anyman.homelab/<group>/dependency_proxy/containers/library/alpine:3.22
```

Expected result: Docker pulls the image through GitLab and cached content is written to `gitlab-dependency-proxy`.

#### Kubernetes agent and KAS

Register a test agent in the project, install it with the manifest or command provided by GitLab, and check it:

```bash
kubectl -n gitlab-agent get pods
kubectl -n gitlab-agent logs \
  -l app.kubernetes.io/name=gitlab-agent --tail=50
```

Expected result: the agent is running, its logs show a successful connection, and GitLab reports it as connected. This validates the KAS TLS certificate, listener ALPN policy and `BackendTrafficPolicy`. If native gRPC fails, temporarily testing `wss://kas.anyman.homelab` can help distinguish an HTTP/2 forwarding problem from an authentication problem.

GitLab Pages, the built-in container registry, AI/Duo storage, agent plan content, CI catalog bundles and runner caching are not configured by this installation and should not be treated as failed smoke tests.

### 4.9 Backup verification

Run a GitLab backup only after confirming that the Toolbox backup settings from section 2.1 are present:

```bash
TOOLBOX=$(kubectl -n gitlab get pods \
  -l app=toolbox,release=gitlab \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n gitlab exec "$TOOLBOX" -- backup-utility
kubectl -n gitlab exec "$TOOLBOX" -- s3cmd ls s3://gitlab-backups/
```

Expected result: the command succeeds and a new `<backup_ID>_gitlab_backup.tar` object appears. Enable the commented Toolbox cron settings only after this manual test succeeds, then monitor the resulting CronJob.

If the `kubectl cnpg` plugin is installed, also request an on-demand PostgreSQL backup:

```bash
kubectl cnpg backup -n gitlab gitlab-db \
  --method=plugin \
  --plugin-name=barman-cloud.cloudnative-pg.io
kubectl -n gitlab get backups.postgresql.cnpg.io
```

Expected result: the backup reaches `Completed` and WAL archiving remains healthy. Check the Garage bucket and CNPG/ObjectStore status if it does not.

Back up the Rails secrets separately; they are not included in the GitLab backup archive:

```bash
kubectl -n gitlab get secrets | grep rails-secret
kubectl -n gitlab get secret <rails-secret-name> \
  -o jsonpath="{.data['secrets\.yml']}" | base64 --decode > gitlab-secrets.yaml
```

Store `gitlab-secrets.yaml` in Vault or another secure, off-node location and remove the local copy after verifying it. GitLab backup archives also do not back up every object in the artifacts, uploads, LFS and package buckets, so protect Garage bucket data separately. Keep off-node copies of all backup classes and perform periodic restore drills in an isolated namespace or cluster; do not test a restore by overwriting the live installation.

### 4.10 Cleanup

After recording the results:

1. Delete the smoke-test project, or remove its test branches, artifacts, packages, Secure Files and Terraform states.
2. Delete the test Harbor image tags and any test Kubernetes agent registration and namespace.
3. Run `docker logout gitlab.anyman.homelab` and `docker logout harbor.anyman.homelab` where test credentials were used.
4. Remove local test tokens and files:
   ```bash
   unset GITLAB_TOKEN
   rm -f secure-smoke.txt secure-smoke-downloaded.txt /tmp/lfs-smoke.sha256
   ```
5. Revoke the test personal access token if it is no longer needed, and remove temporary test users or groups.
