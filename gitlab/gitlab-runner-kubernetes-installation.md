# Install GitLab Runner on the Existing Kubernetes Cluster

This runbook installs the official `gitlab/gitlab-runner` Helm chart into the same Kubernetes cluster that hosts GitLab, using the **Kubernetes executor**. The runner manager polls GitLab for jobs and creates a separate Kubernetes pod for each CI/CD job.

The examples assume:

| Setting | Value |
| --- | --- |
| GitLab URL | `https://gitlab.anyman.homelab` |
| GitLab installation namespace | `gitlab` |
| Runner and job namespace | `gitlab-runner` |
| Helm release | `gitlab-runner` |
| Recommended runner scope | Group runner, in the same group as the Harbor integration |
| Runner tag used by the smoke test | `kubernetes` |
| Harbor hostname | `harbor.anyman.homelab` |

A dedicated `gitlab-runner` namespace is recommended. Installing into the existing cluster does **not** require installing into GitLab's namespace and keeps CI workloads separated from GitLab's database, Redis, and application pods.

> **Token distinction:** this installation uses a **runner authentication token**, normally prefixed with `glrt-`. It is not the root password, a personal access token (PAT), or the Harbor robot token. The older runner *registration token* workflow is deprecated and is not used here.

## 1. Architecture and prerequisites

The installation creates:

- One GitLab Runner manager Deployment.
- A ServiceAccount, Role, and RoleBinding limited to namespace `gitlab-runner`.
- A Secret containing the runner authentication token.
- One temporary pod per CI/CD job, removed after the job finishes.

Before starting, ensure you have:

- Administrator access to GitLab, or the Owner role on the target group.
- `kubectl` configured for the intended cluster.
- Permission to create namespaces, Deployments, Secrets, Roles, and RoleBindings.
- Helm 3 or later.
- Cluster egress to:
  - `https://gitlab.anyman.homelab`.
  - `registry.gitlab.com`, for the runner and helper images.
  - Any registry used by job images, such as Docker Hub or Harbor.
- DNS resolution and HTTPS connectivity from both the runner manager and job pods to GitLab.

Check the local tools and cluster:

```bash
kubectl version
helm version
kubectl get nodes
```

Check which cluster and user `kubectl` is using before making changes:

```bash
kubectl config current-context
kubectl auth can-i create namespaces
kubectl auth can-i create rolebindings --namespace gitlab-runner
```

Expected answers for the last two commands are `yes`.

### Optional: test GitLab connectivity from inside the cluster

This checks DNS, routing, and TLS from a pod rather than from your workstation:

```bash
kubectl run gitlab-connectivity-check \
  --rm -i --restart=Never \
  --image=curlimages/curl:8.12.1 \
  -- \
  curl --silent --show-error \
  --output /dev/null \
  --write-out 'GitLab connectivity returned HTTP %{http_code}\n' \
  https://gitlab.anyman.homelab/users/sign_in
```

An HTTP response such as `200` confirms basic connectivity. A DNS, timeout, or certificate error must be resolved before installing the runner.

## 2. Select the runner scope

Create the runner in GitLab **before** installing the Helm chart. A group runner is recommended because it is available to the group and its subgroups/projects without making it available to the entire instance.

Choose one of the following scopes:

| Scope | Availability | Where to create it |
| --- | --- | --- |
| **Group (recommended)** | Projects in the selected group and its subgroups | Group → **Build → Runners** |
| Project | Only selected projects | Project → **Settings → CI/CD → Runners** |
| Instance | All projects where instance runners are enabled | **Admin → CI/CD → Runners** |

## 3. Create a group runner in the GitLab GUI

1. Sign in to GitLab.
2. Select **Search or go to** and open the group that contains the projects which will use this runner.
3. In the left sidebar, select **Build → Runners**.
4. Select **Create group runner**.
5. Configure the runner:
   - **Tags:** enter `kubernetes`.
   - **Description:** enter `Kubernetes homelab runner`.
   - Leave **Run untagged jobs** cleared if all jobs will explicitly use the `kubernetes` tag. The smoke test later in this runbook uses that tag.
   - Leave **Protected** disabled initially unless you intentionally want the runner to accept jobs only from protected branches and tags.
   - Set a maximum job timeout if desired; `3600` seconds is a reasonable starting value.
6. Select **Create runner**.
7. Follow the on-screen registration instructions until GitLab displays the **runner authentication token**.
8. Copy the token, which normally starts with `glrt-`. Store it temporarily in a password manager.

The token is displayed for only a limited period. If it is lost, create a new runner or follow GitLab's current token rotation workflow.

> Do not paste the token into `values.yaml`, Git, CI/CD variables visible to developers, or shell history. The next section loads it through a hidden terminal prompt and stores it in a Kubernetes Secret.

## 4. Add the GitLab Helm repository and select a chart version

Add and update the repository:

```bash
helm repo add gitlab https://charts.gitlab.io
helm repo update gitlab
```

List chart and application versions:

```bash
helm search repo gitlab/gitlab-runner --versions
```

The output contains both:

- **CHART VERSION**: the Helm chart release.
- **APP VERSION**: the GitLab Runner binary release.

GitLab recommends keeping the runner on the same major and minor version as the GitLab instance and applying current patch releases. Select a chart whose `APP VERSION` is compatible with your GitLab server, then pin the chart version rather than installing an unversioned future latest release:

```bash
export CHART_VERSION='<chart-version>'
```

For example, use the chart version string shown by `helm search`, not the runner's `v…` application version.

Confirm the selected mapping:

```bash
helm show chart gitlab/gitlab-runner --version "$CHART_VERSION"
```

## 5. Create the runner namespace

Create a dedicated namespace for the manager and job pods:

```bash
kubectl create namespace gitlab-runner \
  --dry-run=client -o yaml | kubectl apply -f -
```

Verify it:

```bash
kubectl get namespace gitlab-runner
```

All following Kubernetes commands explicitly use this namespace where appropriate.

## 6. Store the runner authentication token securely

Load the `glrt-` token without placing it in shell history:

```bash
read -rsp 'Runner authentication token (glrt-...): ' RUNNER_TOKEN
echo
```

Create the Secret expected by the chart:

```bash
kubectl --namespace gitlab-runner create secret generic gitlab-runner-auth \
  --from-literal=runner-registration-token='' \
  --from-literal=runner-token="$RUNNER_TOKEN" \
  --dry-run=client -o yaml | kubectl apply -f -
```

The empty `runner-registration-token` key is retained only for chart compatibility. The deprecated registration-token workflow is not being used.

Remove the token from the current shell environment:

```bash
unset RUNNER_TOKEN
```

Check that the Secret exists without printing its contents:

```bash
kubectl --namespace gitlab-runner get secret gitlab-runner-auth
```

## 7. Optional: configure a private CA for GitLab

Skip this section if `gitlab.anyman.homelab` uses a certificate from a CA already trusted by the runner image.

If GitLab uses an internal CA or self-signed certificate, create a PEM file containing the appropriate CA certificate and any required intermediate chain. Do not disable TLS verification.

The Secret key must be named exactly after the GitLab hostname, including the `.crt` suffix:

```yaml
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: gitlab-runner-gitlab-ca
  namespace: gitlab-runner
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: gitlab-tls
    deletionPolicy: Retain
  data:
    - secretKey: gitlab.anyman.homelab.crt
      remoteRef:
        key: gitlab
        property: gitlab-cert
```

Then uncomment this line in `values.yaml` in the next section:

```yaml
certsSecretName: gitlab-runner-gitlab-ca
```

Important TLS distinctions:

- This Secret allows the runner manager and Git clone/artifact operations to trust GitLab.
- A Secret in the `gitlab` namespace cannot be referenced cross-namespace; create the required Secret in `gitlab-runner`.
- User scripts that contact other internal HTTPS services must also trust their issuing CA.
- Kubernetes nodes must trust Harbor's certificate when pulling private Harbor images. Configuring the runner's GitLab CA does not configure the nodes' container runtime trust stores.

## 8. Create the Helm values file

Create a working directory and save the following as `values.yaml`:

```yaml
# values.yaml
gitlabUrl: https://gitlab.anyman.homelab

# Use the external Secret created earlier instead of placing runnerToken here.
runners:
  secret: gitlab-runner-auth
  executor: kubernetes

  config: |
    [[runners]]
      [runners.kubernetes]
        namespace = "{{.Release.Namespace}}"
        image = "alpine:3.22"

        # Safe baseline for ordinary CI jobs.
        privileged = false
        allow_privilege_escalation = false

        # Build-container defaults. Adjust for your workloads and node capacity.
        cpu_request = "100m"
        cpu_limit = "2"
        memory_request = "256Mi"
        memory_limit = "2Gi"

        # The helper handles Git, artifacts, and cache operations.
        helper_cpu_request = "100m"
        helper_cpu_limit = "500m"
        helper_memory_request = "256Mi"
        helper_memory_limit = "512Mi"

        # Allow time for image pulls and scheduling on a small cluster.
        poll_timeout = 600

# Maximum jobs this runner manager may execute simultaneously.
concurrent: 4
checkInterval: 3
logLevel: info

# Create a namespaced ServiceAccount and only the permissions required by
# the default Kubernetes executor configuration.
serviceAccount:
  create: true
  name: gitlab-runner

rbac:
  create: true
  clusterWideAccess: false
  rules:
    - apiGroups: [""]
      resources: ["events"]
      verbs: ["list"]
    - apiGroups: [""]
      resources: ["pods"]
      verbs: ["create", "delete", "get", "list", "watch"]
    - apiGroups: [""]
      resources: ["pods/attach", "pods/exec"]
      verbs: ["create", "delete", "get", "patch"]
    - apiGroups: [""]
      resources: ["pods/log"]
      verbs: ["get", "list"]
    - apiGroups: [""]
      resources: ["secrets"]
      verbs: ["create", "delete", "get", "update"]
    - apiGroups: [""]
      resources: ["serviceaccounts"]
      verbs: ["get"]
    - apiGroups: [""]
      resources: ["services"]
      verbs: ["create", "get"]

# Resources for the runner manager, not individual CI job containers.
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 512Mi

# Remove completed runner-manager registrations cleanly during termination.
unregisterRunners: true

# Uncomment only if you configured the private-CA Secret in section 7.
# certsSecretName: gitlab-runner-gitlab-ca
```

Configuration notes:

- `concurrent: 4` permits up to four simultaneous jobs, subject to cluster capacity.
- The runner manager and job pods both use the release namespace because of `{{.Release.Namespace}}`.
- `rbac.clusterWideAccess: false` creates namespaced permissions rather than cluster-wide access.
- `privileged = false` means Docker-in-Docker and host Docker socket builds are not enabled.
- The resource settings are starting points, not universal production values. Ensure jobs can override resources only if you explicitly configure the corresponding overwrite settings.
- The chart supplies the runner name, URL, token, and executor around the `[[runners]]` configuration template. Do not add a PAT to this TOML.

## 9. Review and install the chart

Render the chart locally to validate values and inspect the generated resources:

```bash
helm template gitlab-runner gitlab/gitlab-runner \
  --namespace gitlab-runner \
  --version "$CHART_VERSION" \
  --values values.yaml > rendered-gitlab-runner.yaml
```

Review the rendered file if desired. It should not contain the plaintext `glrt-` token because the token is referenced through the external Secret.

Install using an idempotent Helm command:

```bash
helm upgrade --install gitlab-runner gitlab/gitlab-runner \
  --namespace gitlab-runner \
  --create-namespace \
  --version "$CHART_VERSION" \
  --values values.yaml \
  --wait \
  --timeout 10m
```

Check the release:

```bash
helm list --namespace gitlab-runner
helm status gitlab-runner --namespace gitlab-runner
```

## 10. Verify the installation

Inspect the Kubernetes resources:

```bash
kubectl --namespace gitlab-runner get deployments,pods,serviceaccounts,roles,rolebindings
```

The runner manager pod should reach `Running` and `Ready`.

Inspect recent logs:

```bash
kubectl --namespace gitlab-runner logs deployment/gitlab-runner --tail=100
```

Follow the logs while troubleshooting initial registration:

```bash
kubectl --namespace gitlab-runner logs deployment/gitlab-runner --follow
```

In GitLab:

1. Return to the group.
2. Select **Build → Runners**.
3. Find `Kubernetes homelab runner`.
4. Confirm that its status becomes **online**.
5. If it is hidden by filtering, turn off **Show only inherited**.

The manager may take a minute to start, pull images, and contact GitLab.

## 11. Run a smoke-test pipeline

In a project belonging to the same group as the runner, create or update `.gitlab-ci.yml`:

```yaml
stages:
  - test

runner-smoke-test:
  stage: test
  tags:
    - kubernetes
  image: alpine:3.22
  script:
    - echo "Kubernetes executor smoke test started"
    - echo "GitLab server: $CI_SERVER_URL"
    - echo "Runner: $CI_RUNNER_DESCRIPTION"
    - echo "Commit: $CI_COMMIT_SHORT_SHA"
    - |
      if [ -n "${HARBOR_URL:-}" ]; then
        echo "Harbor integration variables are available: ${HARBOR_URL}"
      else
        echo "Harbor variables are not available in this project"
      fi
    - echo "Kubernetes executor smoke test passed"
```

Commit the file to a branch and open **Build → Pipelines** in the project to watch the job.

While the job runs, observe temporary job pods:

```bash
kubectl --namespace gitlab-runner get pods --watch
```

A successful test confirms:

- The runner token works.
- The runner can poll GitLab.
- RBAC permits job-pod creation.
- Job images can be pulled.
- The job can clone the repository and return its status/logs to GitLab.

The Harbor check is informational and does not print `HARBOR_PASSWORD`. Harbor variables are expected only when the project inherits the previously configured group Harbor integration.

## 12. Harbor considerations

The Harbor integration and the runner have separate responsibilities:

- The integration exposes variables such as `HARBOR_USERNAME`, `HARBOR_PASSWORD`, `HARBOR_HOST`, `HARBOR_OCI`, `HARBOR_URL`, and `HARBOR_PROJECT` to eligible jobs.
- The runner executes the jobs and creates their pods.
- Harbor credentials do not replace the runner authentication token.
- GitLab's outbound-request allowlist used when saving the integration does not replace DNS, network, TLS, or registry permissions required by runner/job pods.

For registry login inside a job, use `--password-stdin` and do not echo the password:

```yaml
script:
  - |
    printf '%s' "$HARBOR_PASSWORD" | \
      docker login "$HARBOR_HOST" \
        --username "$HARBOR_USERNAME" \
        --password-stdin
```

That example requires a working Docker client and daemon. It does **not** work in the default non-privileged Alpine job unless you deliberately configure a Docker build strategy.

For building container images, prefer a non-privileged builder such as Kaniko or Buildah where practical. Alternatively, Docker-in-Docker requires additional configuration and `privileged = true`; enable that only for a runner restricted to trusted projects. Never mount the host's Docker socket into untrusted CI jobs.

Using a private Harbor image in a job's top-level `image:` field is also different from logging in during `script:`. Configure a Kubernetes `docker-registry` Secret and the executor's `image_pull_secrets`, or use GitLab's supported registry credential mechanism. Ensure the Harbor pull secret exists in the `gitlab-runner` job namespace.

## 13. Existing S3 storage and runner cache

GitLab's existing S3 configuration handles GitLab artifacts according to the server configuration. It does **not** automatically configure distributed cache for this runner.

No runner cache configuration is required for the initial installation. Start without it, verify jobs, and add cache later if needed. If enabling S3-compatible runner cache:

- Prefer a dedicated runner-cache bucket or a dedicated prefix and credentials.
- Do not assume the GitLab server bucket or credentials can be reused without reviewing access and lifecycle policies.
- Create the cache Secret in `gitlab-runner`.
- Configure `[runners.cache]` and `[runners.cache.s3]` in `runners.config`, plus `runners.cache.secretName`, following the official chart documentation.

## 14. Change configuration or upgrade

Before an upgrade:

1. Open the group runner in GitLab and pause it so it stops accepting new jobs.
2. Wait for active jobs to finish.
3. Review the chart's release notes and current default `values.yaml` for changed settings or RBAC requirements.
4. Select a `CHART_VERSION` compatible with the GitLab server.
5. Update the Helm repository:

   ```bash
   helm repo update gitlab
   ```

Apply configuration changes or upgrade with the same explicit values file:

```bash
helm upgrade gitlab-runner gitlab/gitlab-runner \
  --namespace gitlab-runner \
  --version "$CHART_VERSION" \
  --values values.yaml \
  --wait \
  --timeout 10m
```

Check logs and status, then resume the runner in GitLab:

```bash
kubectl --namespace gitlab-runner rollout status deployment/gitlab-runner
kubectl --namespace gitlab-runner logs deployment/gitlab-runner --tail=100
```

Keep `values.yaml` in version control, but do not commit tokens, CA private keys, registry passwords, or S3 secret keys. Public CA certificates are not private keys and may be stored according to your configuration-management policy.

## 15. Troubleshooting

### Runner remains `never_contacted`, `stale`, or offline

Check manager logs and connectivity:

```bash
kubectl --namespace gitlab-runner get pods
kubectl --namespace gitlab-runner logs deployment/gitlab-runner --tail=200
```

Verify:

- `gitlabUrl` is exactly `https://gitlab.anyman.homelab`, with no `/ci` suffix.
- The cluster can resolve and reach GitLab.
- The token is the runner's `glrt-` authentication token, not a PAT or registration token.
- The Secret keys are `runner-token` and `runner-registration-token`.
- The runner has not been deleted or paused in GitLab.

### `x509: certificate signed by unknown authority`

- Configure section 7 using the correct CA or chain.
- Ensure the Secret key is `gitlab.anyman.homelab.crt`.
- Set `certsSecretName: gitlab-runner-gitlab-ca` and run `helm upgrade`.
- Do not work around the problem by disabling TLS verification.

### `Forbidden`, `unauthorized`, or RBAC errors when creating job pods

Check the namespaced RBAC resources:

```bash
kubectl --namespace gitlab-runner describe role gitlab-runner
kubectl --namespace gitlab-runner describe rolebinding gitlab-runner
kubectl --namespace gitlab-runner auth can-i create pods \
  --as=system:serviceaccount:gitlab-runner:gitlab-runner
```

The last command should return `yes`. Confirm that no NetworkPolicy or admission policy is independently denying pod creation.

### Job remains pending without creating a pod

Check:

- The job tag exactly matches `kubernetes`.
- The project belongs to the runner's group.
- The runner is online and not paused.
- If the job has no tags, **Run untagged jobs** must be enabled.
- A protected-only runner requires a protected branch or tag.
- `concurrent` has not been exhausted by other jobs.

### Job pod is `Pending`

Inspect the pod and events:

```bash
kubectl --namespace gitlab-runner get pods
kubectl --namespace gitlab-runner describe pod <job-pod-name>
kubectl --namespace gitlab-runner get events --sort-by=.lastTimestamp
```

Common causes are insufficient CPU/memory, node taints, missing tolerations, PVC problems, or admission controls.

### `ImagePullBackOff` or `ErrImagePull`

Verify:

- The node can reach the image registry.
- The image name and tag exist.
- Registry credentials exist in the job namespace when required.
- For Harbor with a private CA, the Kubernetes node/container runtime trusts that CA.

### Harbor variables are absent

- Use a new pipeline after configuring the integration.
- Confirm the project belongs to the group where Harbor is enabled.
- Check whether a project-level integration overrides the group integration.
- Do not expect integration-provided variables to appear as manually defined variables under **Settings → CI/CD → Variables**.

### Docker commands fail in jobs

The baseline configuration is intentionally non-privileged and does not provide a Docker daemon. Use a non-privileged image builder or deliberately configure Docker-in-Docker on a trusted runner. Do not enable privileged mode merely to resolve unrelated image-pull or DNS errors.

## 16. Uninstall

1. Pause the runner in GitLab.
2. Wait for active jobs to finish.
3. Uninstall the release:

   ```bash
   helm uninstall gitlab-runner --namespace gitlab-runner
   ```

4. Remove the authentication Secret:

   ```bash
   kubectl --namespace gitlab-runner delete secret gitlab-runner-auth
   ```

5. If you created a CA Secret only for this runner, remove it too:

   ```bash
   kubectl --namespace gitlab-runner delete secret gitlab-runner-gitlab-ca
   ```

6. Delete the runner record in GitLab if it will not be reused.
7. Optionally delete the namespace. This also deletes any remaining job pods and other resources in it:

   ```bash
   kubectl delete namespace gitlab-runner
   ```

Do not delete the namespace until you have confirmed that no unrelated workloads or required Secrets are present.

## 17. Security checklist for ongoing use

- Keep the runner scoped to the smallest appropriate group or project.
- Keep `rbac.clusterWideAccess` set to `false`.
- Keep job pods non-privileged unless a reviewed workload requires otherwise.
- Do not expose the host Docker socket to untrusted jobs.
- Use dedicated namespaces and consider ResourceQuota, LimitRange, NetworkPolicy, and Pod Security Admission for production workloads.
- Protect the `glrt-` token and Harbor/S3 credentials as secrets.
- Rotate credentials according to your homelab or organizational policy.
- Keep GitLab Runner compatible with the GitLab server and apply patch updates.
- Review new chart defaults and required RBAC permissions during upgrades.

## Official references

- [Install GitLab Runner with the Helm chart](https://docs.gitlab.com/runner/install/kubernetes/)
- [Configure the GitLab Runner Helm chart](https://docs.gitlab.com/runner/install/kubernetes_helm_chart_configuration/)
- [Create instance, group, and project runners](https://docs.gitlab.com/ci/runners/runners_scope/)
- [Kubernetes executor](https://docs.gitlab.com/runner/executors/kubernetes/)
- [Runner chart default values](https://gitlab.com/gitlab-org/charts/gitlab-runner/-/blob/main/values.yaml)
- [Self-signed certificates and custom CAs](https://docs.gitlab.com/runner/configuration/tls-self-signed/)
- [Harbor integration](https://docs.gitlab.com/user/project/integrations/harbor/)
