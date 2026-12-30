# Voting App on Kubernetes (Pods and Services)

Kubernetes manifests that deploy the Docker sample
[Example Voting App](https://github.com/dockersamples/example-voting-app) as plain
Pods and Services. The repository is a learning and demo resource for core
Kubernetes objects. It is not intended for production use.

## Architecture

| Component  | Manifest(s)                                        | Image                                   | Service name     | Service type | Port             |
|------------|----------------------------------------------------|-----------------------------------------|------------------|--------------|------------------|
| Voting UI  | `voting-app-pod.yaml`, `voting-app-service.yaml`   | `dockersamples/examplevotingapp_vote`   | `voting-service` | NodePort     | 80 (node 30010)  |
| Redis      | `redis-pod.yaml`, `redis-service.yaml`             | `redis`                                 | `redis`          | ClusterIP    | 6379             |
| Worker     | `worker-app-pod.yaml`                              | `dockersamples/examplevotingapp_worker` | none             | none         | none             |
| PostgreSQL | `postgres-pod.yaml`, `postgres-service.yaml`       | `postgres`                              | `db`             | ClusterIP    | 5432             |
| Result UI  | `result-app-pod.yaml`, `result-app-service.yaml`   | `dockersamples/examplevotingapp_result` | `result-service` | NodePort     | 80 (node 30011)  |

Data flow: the voting UI writes votes to Redis, the worker moves them from Redis
to PostgreSQL, and the result UI reads the totals from PostgreSQL.

The Service names `redis` and `db` are the hostnames the sample application
images connect to, so they must not be renamed.

## Repository layout

```text
.
├── manifests/        Kubernetes Pod and Service manifests
├── .editorconfig     Editor formatting rules
├── .yamllint         YAML lint configuration
└── README.md
```

## Prerequisites

- A Kubernetes cluster, for example [minikube](https://minikube.sigs.k8s.io/),
  [kind](https://kind.sigs.k8s.io/), or Docker Desktop
- [kubectl](https://kubernetes.io/docs/tasks/tools/) configured for that cluster
- Optional: [yamllint](https://yamllint.readthedocs.io/) and
  [kubeconform](https://github.com/yannh/kubeconform) for validation

## Setup and run

1. Clone the repository.

   ```bash
   git clone https://github.com/RaunakHighflier/voting-app-kube-pod.git
   cd voting-app-kube-pod
   ```

2. Start a cluster if you do not have one (minikube shown).

   ```bash
   minikube start
   ```

3. Deploy all manifests.

   ```bash
   kubectl apply -f manifests/
   ```

4. Wait until every Pod is ready.

   ```bash
   kubectl wait --for=condition=Ready pod -l app=demo-voting-app --timeout=180s
   kubectl get pods,services -l app=demo-voting-app
   ```

5. Open the applications.

   | Application | minikube                              | Other clusters              |
   |-------------|---------------------------------------|-----------------------------|
   | Voting UI   | `minikube service voting-service --url` | `http://<node-ip>:30010`  |
   | Result UI   | `minikube service result-service --url` | `http://<node-ip>:30011`  |

   Replace `<node-ip>` with the address of any cluster node
   (`kubectl get nodes -o wide`). On kind or Docker Desktop, port forwarding is
   the simplest option:

   ```bash
   kubectl port-forward service/voting-service 8080:80
   kubectl port-forward service/result-service 8081:80
   ```

## Configuration

No `.env` file is required. The only configuration is set in the manifests:

| Setting                     | Location                              | Value   | Notes                                                        |
|-----------------------------|---------------------------------------|---------|--------------------------------------------------------------|
| `POSTGRES_HOST_AUTH_METHOD` | `manifests/postgres-pod.yaml`         | `trust` | Disables password checks. Acceptable for local demos only.   |
| Voting UI node port         | `manifests/voting-app-service.yaml`   | `30010` | Must be within the cluster NodePort range (30000 to 32767).  |
| Result UI node port         | `manifests/result-app-service.yaml`   | `30011` | Must be within the cluster NodePort range (30000 to 32767).  |

## Validation

There is no application code in this repository. Validate the manifests with:

```bash
yamllint .
kubeconform -strict -summary manifests/
kubectl apply --dry-run=client -f manifests/
```

## Cleanup

```bash
kubectl delete -f manifests/
```

## Troubleshooting

| Symptom                                   | Likely cause and fix                                                                                     |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Pod stuck in `ImagePullBackOff`           | The node cannot reach Docker Hub. Check network access and `kubectl describe pod <pod-name>`.            |
| Worker Pod in `CrashLoopBackOff`          | Redis or PostgreSQL is not ready yet. Check `kubectl logs worker-app-pod`; it recovers once they start.  |
| Result UI shows no votes                  | Confirm the `db` and `redis` Services exist and the worker Pod is running.                               |
| NodePort URL does not respond             | On minikube use `minikube service <service-name> --url`; on kind use `kubectl port-forward`.             |
| `provided port is already allocated`      | Another Service uses node port 30010 or 30011. Change `nodePort` in the Service manifest.                |

## Known limitations

- Bare Pods are not rescheduled if they fail or a node is lost. Use Deployments
  for anything beyond a demo.
- Images are not pinned to a version, so behavior can change when upstream
  publishes new images.
- PostgreSQL and Redis have no persistent storage and no authentication.
