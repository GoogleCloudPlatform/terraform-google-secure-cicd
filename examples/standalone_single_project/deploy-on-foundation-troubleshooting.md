<!--
Copyright 2026 Google LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Troubleshooting Guide: Secure CI/CD Pipeline on Google Cloud Foundation

This guide provides diagnostic procedures, verification checks, and operational troubleshooting steps for common issues encountered when operating the [Secure CI/CD Pipeline](https://github.com/GoogleCloudPlatform/terraform-google-secure-cicd) deployed on top of [Terraform Example Foundation](https://cloud.google.com/architecture/security-foundations/using-example-terraform) following the instructions in [Deploying Standalone Example on Terraform Example Foundation](./deploy-standalone-example-on-foundation.md).

---

## Common Environment Setup

Run the following from your Foundation workspace root to export the project IDs, region, and least-privilege application pipeline service account impersonation used across all diagnostic commands below:

```bash
export BUSINESS_CODE="${BUSINESS_CODE:-bu1}"
export REGION=$(terraform -chdir="gcp-projects/business_unit_1/shared" output -raw default_region)
export INFRA_PIPELINE_PROJECT_ID=$(terraform -chdir="gcp-projects/business_unit_1/shared" output -raw cloudbuild_project_id)
export APP_INFRA_SA=$(terraform -chdir="gcp-projects/business_unit_1/shared" output -json terraform_service_accounts | jq -r '.["bu1-example-app"]')
export SERVICE_PROJECT_ID=$(terraform -chdir="gcp-projects/business_unit_1/production" output -raw secure_cicd_project_id)

export CLOUDSDK_AUTH_IMPERSONATE_SERVICE_ACCOUNT="${APP_INFRA_SA}"
```

---

## 1. Cloud Deploy Promotion Rejection (`Images not authorized by Binary Authorization`)

### Symptoms
When promoting a release from Development to QA, or from QA to Production, Cloud Deploy rollout fails with:
```text
admission webhook "imagepolicywebhook.image-policy.k8s.io" denied the request:
Image ... denied by Binary Authorization: Image was not signed by required attestor: projects/.../attestors/security-attestor
```

### Cause
In this architecture, promotion across environments is gated by cryptographic Binary Authorization attestations:
- **Dev Target**: Requires `build-attestor` (signed automatically by the CI build).
- **QA Target**: Requires `build-attestor` **and** `security-attestor`.
- **Prod Target**: Requires `build-attestor`, `security-attestor`, **and** `quality-attestor`.

If a release is promoted in Cloud Deploy before executing and completing the corresponding post-deployment verification trigger, the container image will lack the required signature.

### Diagnostic Procedure
1. Check the existing attestations on the release image:
   ```bash
   gcloud container binauthz attestations list \
     --artifact-url="<IMAGE_URL_WITH_SHA256_DIGEST>" \
     --project="${SERVICE_PROJECT_ID}"
   ```
2. Verify the status of the post-deployment Cloud Build triggers:
   ```bash
   gcloud builds list --project="${SERVICE_PROJECT_ID}" --region="${REGION}" --limit=5
   ```

### Operational Resolution
Run the post-deployment trigger corresponding to the current environment before promoting:

- **If promoting to QA**: Execute the Dev post-deployment verification trigger (runs OWASP ZAP security scan and signs `security-attestor`):
  ```bash
  DEV_TRIGGER_ID=$(gcloud builds triggers list \
    --project=${SERVICE_PROJECT_ID} \
    --region=${REGION} \
    --filter="name:deploy-trigger-secure-app-cluster-dev-membership" \
    --format="value(id)")

  gcloud builds triggers run ${DEV_TRIGGER_ID} --project=${SERVICE_PROJECT_ID} --region=${REGION} --branch=main
  ```
  Wait until the build finishes with `SUCCESS`, then retry the QA rollout.

- **If promoting to Production**: Execute the QA post-deployment verification trigger (verifies quality metrics and signs `quality-attestor`):
  ```bash
  QA_TRIGGER_ID=$(gcloud builds triggers list \
    --project=${SERVICE_PROJECT_ID} \
    --region=${REGION} \
    --filter="name:deploy-trigger-secure-app-cluster-qa-membership" \
    --format="value(id)")

  gcloud builds triggers run ${QA_TRIGGER_ID} --project=${SERVICE_PROJECT_ID} --region=${REGION} --branch=main
  ```
  Wait until the build finishes with `SUCCESS`, then proceed with the production rollout.

---

## 2. Cloud Deploy Rollout Timeouts: Slow Cold-Starts vs Network Blocks

### Symptoms
Cloud Deploy rollout fails during the `deploy` job with:
```text
timed out waiting for the condition on deployments/balancereader
```

### Diagnostic Procedure
Determine whether the timeout is caused by normal cold-start delays or an underlying connectivity issue:

1. Connect to the target cluster via Connect Gateway:
   ```bash
   gcloud container fleet memberships get-credentials secure-app-cluster-<ENV>-membership \
     --project=${SERVICE_PROJECT_ID} \
     --billing-project=${SERVICE_PROJECT_ID}
   ```
2. Inspect the pod and node statuses:
   ```bash
   kubectl get pods,nodes -o wide
   ```

3. **Scenario A: Pods are `ContainerCreating` or `Pending` (Cold-Start Delay)**
   - **Reason**: 9 large microservice container images (Java Spring Boot, PostgreSQL) are being pulled simultaneously onto newly provisioned nodes.
   - **Remediation**: Re-run or advance the rollout once image layers are cached, or increase `progressDeadlineSeconds: 600` on the deployment manifests.

4. **Scenario B: Pods are in `CrashLoopBackOff` or Nodes are `NotReady`**
   - **Reason**: Firewall rules were not applied or were modified. Verify that the egress firewall rules defined in Step 1 (`4-projects`) of the deployment guide exist on `fp-${BUSINESS_CODE}-firewalls`:
     ```bash
     gcloud compute network-firewall-policies rules describe 1100 \
       --firewall-policy="fp-${BUSINESS_CODE}-firewalls" \
       --global-firewall-policy \
       --project="${SERVICE_PROJECT_ID}"

     gcloud compute network-firewall-policies rules describe 1200 \
       --firewall-policy="fp-${BUSINESS_CODE}-firewalls" \
       --global-firewall-policy \
       --project="${SERVICE_PROJECT_ID}"
     ```
   - **Check for Dropped Egress**:
     ```bash
     gcloud logging read 'logName="projects/'"${SERVICE_PROJECT_ID}"'/logs/compute.googleapis.com%2Ffirewall" AND jsonPayload.disposition="DENIED"' \
       --project="${SERVICE_PROJECT_ID}" \
       --billing-project="${SERVICE_PROJECT_ID}" \
       --limit=10
     ```

---

## 3. Terraform State Lock Contention (`Error acquiring the state lock`)

### Symptoms
Cloud Build fails during infrastructure deployment with:
```text
Error: Error acquiring the state lock
Lock Info:
  ID:        1732628492019482
  Path:      gs://bkt-prj-c-bu1-infra-pipeline-.../default.tflock
```

### Cause
Pushing changes to both the `plan` and `production` branches in close succession triggers two simultaneous Cloud Build executions against the same environment state file.

### Diagnostic & Resolution
1. Check for active running builds in the pipeline project:
   ```bash
   gcloud builds list --project=${INFRA_PIPELINE_PROJECT_ID} --region=${REGION} --filter="status=WORKING"
   ```
2. If a previous build was canceled or failed unexpectedly while holding the lock:
   ```bash
   terraform -chdir="bu1-example-app/business_unit_1/production" force-unlock <LOCK_ID>
   ```
3. **Best Practice**: In GitOps pipelines, always wait for the `plan` build to finish before merging and pushing to `production`.

---

## 4. Connect Gateway Authentication / Permission Issues

### Symptoms
Running `kubectl` commands against GKE Fleet memberships fails with:
```text
Error from server (Forbidden): user cannot get resource ...
```
or
```text
API [connectgateway.googleapis.com] not enabled on project ...
```

### Diagnostic & Resolution
1. Ensure credentials are requested using the `--billing-project` flag:
   ```bash
   gcloud container fleet memberships get-credentials secure-app-cluster-<ENV>-membership \
     --project=${SERVICE_PROJECT_ID} \
     --billing-project=${SERVICE_PROJECT_ID}
   ```
2. Ensure your user identity or Cloud Build service account has the following IAM roles on the workload project:
   - `roles/gkehub.viewer`
   - `roles/gkehub.gatewayAdmin` (or `roles/gkehub.gatewayEditor`)
   - `roles/container.admin` (or RBAC `cluster-admin` binding on the cluster)

---

## 5. Network Connectivity Center (NCC) Spoke Routing Checks

### Symptoms
Traffic between the workload spoke VPC and other enterprise networks or the Hub is not routing.

### Diagnostic Procedure
1. Check the NCC spoke state:
   ```bash
   gcloud network-connectivity spokes list --project=${SERVICE_PROJECT_ID}
   ```
   Ensure the spoke state is `ACTIVE` (or check if it is `PENDING_REVIEW` if hub auto-accept is not enabled).

2. Inspect routes received from the NCC Hub:
   ```bash
   gcloud compute routes list \
     --project="${SERVICE_PROJECT_ID}" \
     --filter="network:vpc-${BUSINESS_CODE}-secure-cicd-spoke"
   ```

---

## 6. VPC Service Controls Violations (`403 VPC_SERVICE_CONTROLS`)

### Symptoms
Terraform applies, Cloud Build triggers, Secret Manager lookups, or `gcloud` commands fail with:
```text
Error 403: Request is prohibited by organization's policy. vpcServiceControlsUniqueIdentifier: ...
```

### Diagnostic & Resolution
1. Query the VPC-SC policy audit logs on the workload project (using `--billing-project` inside the perimeter) to identify the blocked caller, source project, target project, and API method:
   ```bash
   gcloud logging read 'protoPayload.metadata.@type="type.googleapis.com/google.cloud.audit.VpcServiceControlAuditMetadata"' \
     --project="${SERVICE_PROJECT_ID}" \
     --billing-project="${SERVICE_PROJECT_ID}" \
     --limit=10 \
     --format="yaml(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.serviceName,protoPayload.methodName,protoPayload.metadata.violationReason,protoPayload.metadata.ingressViolations,protoPayload.metadata.egressViolations)"
   ```
2. Verify that all participating project numbers (`WORKLOAD`, `INFRA_PIPELINE`, `SECRETS`, `KMS`, `NCC_HUB`, `SHARED_CICD`) are present in `app_infra_target_project_numbers` and `ingress_policies_map` in `gcp-org/envs/shared/terraform.tfvars` (Step 2 of the deployment guide), and that local `gcloud` commands are impersonating `APP_INFRA_SA` with `--billing-project="${SERVICE_PROJECT_ID}"`.

---

## 7. GKE Node Pools Created in `ERROR` State (`NO_KCP_CONNECTIVITY`)

### Symptoms
During Step 3 (`5-app-infra` / `bu1-example-app`), `terraform apply` hangs for ~25 minutes while creating `default-node-pool` and fails with:
```text
Error: NodePool default-node-pool was created in the error state "ERROR"
  with module.secure_cicd.module.gke_cluster["dev"].google_container_node_pool.pools["default-node-pool"]
```
Inspecting the node pool status shows `0 nodes out of 1 have registered` or `NO_KCP_CONNECTIVITY`.

### Cause
The Foundation spoke VPC module (`foundation/network`) attaches `fp-${BUSINESS_CODE}-firewalls` with a catch-all deny egress rule (`priority 65530 DENY 0.0.0.0/0`). If Rule `1100` (`allow_gke_master_egress` to `172.16.1.0/28`, `172.16.2.0/28`, `172.16.3.0/28` on TCP `443` and `10250`) is not present **before** GKE creates the node pools, Kubelet egress to the private control plane is dropped and nodes cannot register.

### Diagnostic & Resolution
1. Verify Rules `1100` and `1200` exist on `fp-${BUSINESS_CODE}-firewalls` (using the `gcloud compute network-firewall-policies rules describe` commands in Section 2).
2. Ensure both `google_compute_network_firewall_policy_rule` resources (`allow_gke_master_egress` and `allow_gke_cluster_internal_egress`) are applied in **Step 1 (`4-projects` / `gcp-projects`)**—not deferred behind `module.secure_cicd`—before running `bu1-example-app`.
3. Re-run the `bu1-example-app` apply. Terraform will replace the tainted `default-node-pool` resources, and Kubelet will register cleanly with Rule `1100` in place.

---

## 8. Orphaned Cloud Build Private Worker Pool (`Resource already exists`)

### Symptoms
When re-running `bu1-example-app` (`5-app-infra`) after a previously failed or interrupted apply, Terraform fails with:
```text
Error: Error creating WorkerPool: Resource already exists - apply blocked by lifecycle params
  with module.secure_cicd.module.cloudbuild_private_pool[0].google_cloudbuild_worker_pool.pool
```

### Cause
During an earlier `bu1-example-app` apply, GCP created `cloudbuild-workerpool` in the workload project, but the apply aborted (for example, due to a GKE node pool failure) before Terraform saved the worker pool to remote state. On retry, the Google provider refuses to overwrite an existing worker pool during `Create`.

### Resolution
Choose either option:

- **Option A (Recommended — Import into Terraform state):**
  Add a temporary `import` block to `bu1-example-app/business_unit_1/production/secure_cicd.tf`, apply via your normal `plan` → `production` GitOps flow, then remove the block in a follow-up commit:
  ```hcl
  import {
    to = module.secure_cicd.module.cloudbuild_private_pool[0].google_cloudbuild_worker_pool.pool
    id = "projects/<WORKLOAD_PROJECT_ID>/locations/<REGION>/workerPools/cloudbuild-workerpool"
  }
  ```
  *(Alternatively, if running Terraform locally with `GOOGLE_IMPERSONATE_SERVICE_ACCOUNT="${APP_INFRA_SA}"`, run `terraform -chdir="bu1-example-app/business_unit_1/production" import 'module.secure_cicd.module.cloudbuild_private_pool[0].google_cloudbuild_worker_pool.pool' "projects/${SERVICE_PROJECT_ID}/locations/${REGION}/workerPools/cloudbuild-workerpool"`.)*

- **Option B (Delete the orphaned pool and re-run apply):**
  ```bash
  gcloud builds worker-pools delete cloudbuild-workerpool \
    --project="${SERVICE_PROJECT_ID}" \
    --region="${REGION}"
  ```
  Wait until deletion completes (~1–2 minutes), then re-run the `bu1-example-app` apply.
