# Kubernetes Network Policies

Network policies for controlling traffic within the application namespace.

## Policies

### Default Deny

default-deny.yaml

Denies ingress and egress traffic for all Pods in the application namespace unless explicitly allowed by another policy.

### DNS Access

allow-dns.yaml

Allows Pods to communicate with Kubernetes DNS on TCP and UDP port 53.

### Frontend to Backend

allow-frontend-egress.yaml

Allows frontend Pods to connect to backend Pods on TCP port 8080.

allow-app-traffic.yaml

Allows backend Pods to receive TCP traffic on port 8080 from frontend Pods.

### Ingress Controller Access

allow-ingress-controller.yaml

Allows traffic from the NGINX Ingress Controller to frontend Pods on TCP port 8080.

## Traffic Flow

Ingress Controller
       |
       v
Frontend Pods
       |
       v
Backend Pods

## Security Considerations

- Default-deny ingress and egress
- Explicitly allowed application traffic
- Namespace-scoped network policies
- DNS access restricted to designated DNS Pods
- No unrestricted application egress

## Requirements

- Kubernetes cluster with NetworkPolicy-capable CNI
- Matching namespace and Pod labels
- NGINX Ingress Controller for external traffic
