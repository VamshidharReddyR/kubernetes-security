# Kubernetes Security Hardening

A collection of Kubernetes security configurations demonstrating practical approaches to securing containerized workloads.

This repository focuses on implementing defense-in-depth security controls using Kubernetes-native resources, including Pod Security Admission, NetworkPolicies, RBAC, resource governance, and container security contexts.

## Project Overview

The project demonstrates how security controls can be organized for a frontend and backend application running within a dedicated Kubernetes namespace.

The configurations follow security principles such as:

- Least-privilege access
- Default-deny network communication
- Non-root container execution
- Restricted Pod Security Standards
- Resource consumption limits
- Secure Secret references
- Reduced container privileges

## Architecture

The example application follows this traffic flow:

```text
             External Traffic
                    |
                    v
          NGINX Ingress Controller
                    |
                    | TCP 8080
                    v
             Frontend Pods
                    |
                    | TCP 8080
                    v
              Backend Pods
```

All application workloads are defined within the `application` namespace.

NetworkPolicies restrict communication between application components.

The diagram represents the intended traffic flow. Application Services and Ingress resources are not included in this repository.

## Repository Structure

```text
kubernetes-security/
|
|-- namespaces/
|   |-- application.yaml
|
|-- network-policies/
|   |-- README.md
|   |-- default-deny.yaml
|   |-- allow-dns.yaml
|   |-- allow-app-traffic.yaml
|   |-- allow-frontend-egress.yaml
|   |-- allow-ingress-controller.yaml
|
|-- rbac/
|   |-- role.yaml
|   |-- rolebinding.yaml
|
|-- resource-quotas/
|   |-- application-quota.yaml
|   |-- application-limitrange.yaml
|
|-- secrets/
|   |-- backend-secret-reference.yaml
|
|-- security-contexts/
|   |-- frontend-deployment.yaml
|   |-- backend-deployment.yaml
|
|-- service-accounts/
|   |-- application-reader.yaml
|
|-- .gitignore
|-- README.md
```

## 1. Namespace Security

**Configuration:** `namespaces/application.yaml`

Creates the `application` namespace with Pod Security Admission labels.

The following security modes are configured:

| Mode | Policy | Version |
|------|--------|---------|
| Enforce | restricted | v1.30 |
| Audit | restricted | v1.30 |
| Warn | restricted | v1.30 |

The Restricted Pod Security Standard helps prevent insecure workload configurations.

Explicit policy version labels provide predictable security requirements across compatible Kubernetes versions.

## 2. Network Security

**Directory:** `network-policies/`

NetworkPolicies implement a default-deny approach.

### Default-Deny Policy

`default-deny.yaml`

Blocks incoming and outgoing Pod traffic unless another NetworkPolicy explicitly permits it.

### DNS Access

`allow-dns.yaml`

Allows DNS communication with selected Kubernetes DNS Pods in the `kube-system` namespace.

Supported protocols:

- UDP 53
- TCP 53

### Frontend-to-Backend Communication

`allow-frontend-egress.yaml`

Allows frontend Pods to send traffic to backend Pods on TCP port 8080.

`allow-app-traffic.yaml`

Allows backend Pods to receive traffic from frontend Pods on TCP port 8080.

### Ingress Controller Access

`allow-ingress-controller.yaml`

Allows selected NGINX Ingress Controller Pods to communicate with frontend Pods on TCP port 8080.

These policies assume the configured namespace and Pod labels match the target Kubernetes environment.

A NetworkPolicy-capable CNI is required for enforcement.

## 3. Role-Based Access Control

**Directory:** `rbac/`

The repository includes a namespace-scoped, read-only Role.

### Role

`role.yaml`

Grants the following permissions:

| Resource | Permissions |
|----------|-------------|
| Pods | get, list, watch |
| Deployments | get, list, watch |

The Role does not grant create, update, patch, or delete permissions.

### RoleBinding

`rolebinding.yaml`

Associates the `application-readonly` Role with the `application-reader` ServiceAccount.

This demonstrates least-privilege access within the application namespace.

## 4. ServiceAccount Security

**Configuration:** `service-accounts/application-reader.yaml`

Defines a dedicated ServiceAccount.

Security configuration:

```yaml
automountServiceAccountToken: false
```

This prevents automatic mounting of ServiceAccount credentials into Pods using the account.

Workloads requiring Kubernetes API access must have appropriate authentication configured.

## 5. Resource Governance

**Directory:** `resource-quotas/`

ResourceQuota and LimitRange configurations help control resource consumption.

### ResourceQuota

`application-quota.yaml`

Defines namespace-level quotas:

| Resource | Quota |
|----------|-------|
| CPU requests | 2 cores |
| Memory requests | 2Gi |
| CPU limits | 4 cores |
| Memory limits | 4Gi |
| Pods | 10 |
| Services | 5 |
| ConfigMaps | 10 |
| Secrets | 5 |
| PersistentVolumeClaims | 5 |

### LimitRange

`application-limitrange.yaml`

Defines container-level resource defaults and boundaries.

| Setting | CPU | Memory |
|---------|-----|--------|
| Default limit | 500m | 256Mi |
| Default request | 100m | 128Mi |
| Minimum | 50m | 64Mi |
| Maximum | 1 core | 1Gi |
| Maximum limit/request ratio | 10 | 4 |

These configurations help reduce resource contention and prevent excessive resource allocation.

## 6. Container Security Hardening

**Directory:** `security-contexts/`

The frontend and backend Deployments use the unprivileged NGINX container image.

```text
nginxinc/nginx-unprivileged:1.27-alpine
```

Each Deployment defines two replicas.

### Security Controls

Both workloads demonstrate:

- Non-root execution
- Explicit user and group IDs
- Disabled privilege escalation
- Read-only root filesystems
- Dropped Linux capabilities
- RuntimeDefault seccomp profile
- Disabled automatic ServiceAccount token mounting
- CPU and memory requests and limits

### Temporary Storage Controls

Writable temporary volumes support NGINX runtime requirements while preserving read-only root filesystems.

| Volume | Mount Path | Size Limit |
|--------|------------|------------|
| nginx-cache | /var/cache/nginx | 100Mi |
| nginx-run | /var/run | 20Mi |

The storage limits are example values and should be reviewed against workload requirements.

## 7. Secret Management

**Configuration:** `secrets/backend-secret-reference.yaml`

Demonstrates referencing an existing Kubernetes Secret through an environment variable.

```yaml
env:
  - name: APP_API_TOKEN
    valueFrom:
      secretKeyRef:
        name: backend-api-credentials
        key: api-token
```

The example avoids storing an actual API token in the manifest.

The referenced Secret must exist in the `application` namespace before the example Pod can start successfully.

The example also uses:

- Non-root user and group
- Disabled privilege escalation
- Read-only root filesystem
- Dropped Linux capabilities
- RuntimeDefault seccomp profile

Production environments should use appropriate Secret management, access controls, and rotation practices.

## 8. Deployment Considerations

Before using these configurations in a Kubernetes environment:

1. Verify Kubernetes version compatibility.
2. Confirm Pod Security Admission is available.
3. Verify the network plugin supports NetworkPolicies.
4. Confirm namespace and Pod labels match the environment.
5. Review resource requests, limits, and storage requirements.
6. Ensure required Secrets exist.
7. Validate container image compatibility with security contexts.
8. Test workload admission and connectivity in a non-production environment.

These manifests demonstrate security controls rather than a complete deployable application.

Application Services, Ingress resources, and a functional frontend-to-backend application implementation are outside the current repository scope.

## 9. Validation Examples

The following commands can be used when a compatible Kubernetes environment is available.

Inspect namespace labels:

```bash
kubectl get namespace application --show-labels
```

Inspect NetworkPolicies:

```bash
kubectl get networkpolicies -n application
```

Inspect RBAC resources:

```bash
kubectl get roles,rolebindings -n application
```

Inspect resource governance:

```bash
kubectl get resourcequota,limitrange -n application
```

Inspect Deployments:

```bash
kubectl get deployments -n application
```

These commands inspect resources already present in a cluster. They do not deploy the manifests.

## 10. Project Scope

This repository demonstrates Kubernetes security configuration practices through declarative YAML manifests.

The focus is on:

- Security configuration design
- Least-privilege access
- Network traffic restrictions
- Workload hardening
- Namespace resource governance
- Secure handling of Secret references

The configurations have not been validated against a running Kubernetes cluster.

## Future Improvements

Potential enhancements include:

- Automated YAML validation
- Kubernetes manifest security scanning
- Policy-as-code checks
- Admission policy testing
- NetworkPolicy connectivity tests
- Automated security checks through CI/CD

## Conclusion

This repository provides a structured collection of Kubernetes security manifests demonstrating defense-in-depth security principles.

The configurations illustrate how Kubernetes-native security controls can be combined to reduce workload privileges, restrict network communication, manage resource consumption, and improve application isolation.
