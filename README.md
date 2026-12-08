# Kubernetes GitOps Configuration

Declarative Kubernetes configuration managed through ArgoCD.

## Components
- Helm charts for microservices
- ArgoCD Application manifests
- Staging and production environments
- Kubernetes namespaces and RBAC
- Prometheus and Grafana configuration
- Alertmanager configuration

## Deployment Strategy
Git is the source of truth for Kubernetes deployments.

## Security and live verification

The repository contains nine restricted Argo CD AppProjects.
The default project is restricted to managing Applications and
AppProjects in the `argocd` namespace. Development, staging,
production, storage, monitoring and Grafana dashboard Applications
use dedicated source, destination and resource allow-lists.

On 8 December 2026, the root Application and 11 child Applications
were observed Synced and Healthy on EKS. The monitoring project's
additional exact chart resource permissions were added in commit
`6cd0442`, after which the monitoring Application returned to
Synced/Healthy.

The EKS API server accepted the rendered security configuration
during a server-side dry-run before rollout. The dry-run itself
did not mutate live cluster resources.

## Staging and production RBAC verification

Live EKS verification on 8 December 2026 confirmed both restricted
IAM roles could be assumed successfully through AWS STS.

- Staging role `k8s-capstone-staging-developer` maps to
  `mbeautycakes-staging-developers`. It can read Pods, list and
  patch Deployments, and create Jobs. Deployment deletion and
  Secret access are denied.
- Production role `k8s-capstone-production-readonly` maps to
  `mbeautycakes-production-readonly`. It can read Pods and list
  Deployments. Deployment patching, Job creation, Pod deletion
  and Secret access are denied.

Both namespaces, Roles, RoleBindings and EKS access entries were
present in the live cluster. All 12 `kubectl auth can-i` decisions
matched their expected allow/deny outcomes.

## Project Status

Implemented and deployed through Argo CD as part of the mBeautyCakes Kubernetes GitOps Platform.

On 8 December 2026, all 12 Applications listed by `kubectl get applications -n argocd` (the root Application and 11 child Applications) were observed Synced and Healthy. The repository provides the GitOps Application definitions, environment foundations, namespaces and RBAC configuration; application and monitoring Helm values are maintained in the separate `k8s-gitops-platform` repository.
