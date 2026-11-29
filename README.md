# Kubernetes deployment lab

Deploy a small nginx workload using Helm, verify readiness and perform a rolling update in a disposable kind cluster.

## Usage

Requires Docker, kind, kubectl and Helm.

    kind create cluster --name delivery
    helm upgrade --install web ./chart --wait --timeout 120s
    kubectl rollout status deployment/web
    kubectl port-forward svc/web 8080:80

Open http://localhost:8080. Run `helm upgrade web ./chart --set replicaCount=3 --wait` to scale; use `helm history web` and `helm rollback web 1 --wait` to restore the previous revision.

CI validates the chart, creates a cluster, installs the release, tests HTTP connectivity, scales the deployment and verifies rollback. This is a local lab; ingress, TLS, autoscaling and persistent workloads are outside its scope.

Cleanup: `kind delete cluster --name delivery`.
