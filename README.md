# k8s-learn 🚢

My hands-on journey learning Kubernetes locally with [kind](https://kind.sigs.k8s.io/)
(**K**ubernetes **IN** **D**ocker). Companion to my CI/CD learning repo
[ci-demo](https://github.com/kushwaha001/ci-demo).

> A real Kubernetes control plane, running on my laptop, inside a Docker container.

---

## 1. What I installed

| Tool | What it is | Why |
|------|-----------|-----|
| **Docker** | Container engine | kind runs each cluster *node* as a Docker container |
| **kubectl** | The Kubernetes CLI | Talks to the cluster's API server |
| **kind** | Kubernetes-in-Docker | Spins up throwaway clusters in seconds — great for learning & CI |

kind is a single `~10 MB` binary — no installer magic. On Windows:

```powershell
curl.exe -Lo "$env:USERPROFILE\bin\kind.exe" https://kind.sigs.k8s.io/dl/v0.24.0/kind-windows-amd64
# then add %USERPROFILE%\bin to PATH
```

## 2. Creating a cluster

```bash
kind create cluster --name learn
```

This pulls a node image, starts it as a container, then bootstraps the control plane
(API server, etcd, scheduler, controller-manager), installs a CNI (pod network) and a
default StorageClass. It also points `kubectl` at the new cluster (context `kind-learn`).

```bash
kubectl get nodes        # the cluster's machines (here: 1 container)
kubectl get pods -A      # every pod, including the control plane itself
```

## 3. The big idea: Kubernetes runs *itself* as pods

`kubectl get pods -A` reveals the control plane running as ordinary pods in the
`kube-system` namespace:

| Pod | Role | Analogy |
|-----|------|---------|
| `kube-apiserver` | Front door for every request | The receptionist |
| `etcd` | Key-value DB = source of truth | The filing cabinet |
| `kube-scheduler` | Picks which node runs a new pod | The seating host |
| `kube-controller-manager` | Control loops keeping reality = desired state | The manager |
| `coredns` | In-cluster DNS | The phone book |
| `kindnet` / `kube-proxy` | Pod networking & routing | The wiring |
| `local-path-provisioner` | Hands out storage volumes | The storage clerk |

## 4. Core concepts (cheat sheet)

- **Pod** — smallest deployable unit; one or more containers sharing network/storage.
- **Deployment** — declares *desired* replicas; self-heals & supports rolling updates.
- **ReplicaSet** — created by a Deployment; keeps N pod copies alive.
- **Service** — stable virtual IP + DNS name load-balancing across matching pods.
- **Namespace** — virtual cluster for grouping/isolating resources.
- **Reconciliation loop** — controllers constantly drive *actual* state → *desired* state.
  Delete a pod and Kubernetes recreates it. This is the heart of K8s.

## 5. Deploy something (hands-on)

```bash
kubectl apply -f manifests/
kubectl get pods -l app=web -o wide
kubectl get svc web

# Self-healing demo: kill a pod, watch it come back
kubectl delete pod -l app=web --field-selector=status.phase=Running
kubectl get pods -l app=web -w

# Scaling
kubectl scale deployment/web --replicas=5

# Reach the app locally
kubectl port-forward svc/web 8080:80
# open http://localhost:8080
```

## Exercise Book 📘

A full hands-on curriculum lives in this repo — 15 modules from cluster anatomy to a
multi-tier capstone, each with concepts, exact commands, verification steps, and an
open-ended **Pro Challenge**:

- [`exercises/EXERCISES.md`](exercises/EXERCISES.md) — the versioned, readable version
- `Kubernetes-Hands-On-Exercises.docx` — polished, shareable version
- [`exercises/`](exercises/) — ready-to-apply solution manifests for each module
- `generate_exercises.py` — regenerates both docs from one source (`python generate_exercises.py`)

Covers: Pods & sidecars, Deployments/rollouts, Services & DNS, ConfigMaps/Secrets,
PV/PVC & StatefulSets, probes/QoS/OOM, scheduling (affinity/taints/spread), Ingress,
Jobs/CronJobs/DaemonSets, HPA, RBAC/SecurityContext/NetworkPolicy, debugging,
Kustomize & Helm, and CI/CD + GitOps with Argo CD.

## 6. Going further (advanced)

- **Multi-node cluster** — see [`kind-config.yaml`](kind-config.yaml):
  ```bash
  kind create cluster --name multi --config kind-config.yaml
  kubectl get nodes      # now 1 control-plane + 2 workers
  ```
- **CI for manifests** — [`.github/workflows/ci.yml`](.github/workflows/ci.yml) spins up
  a kind cluster *inside GitHub Actions*, applies the manifests, and waits for the
  rollout to succeed. This is exactly how you'd gate a real GitOps pipeline.

## 7. Cleanup

```bash
kind delete cluster --name learn
kind get clusters        # confirm it's gone
```

---

### Useful one-liners

```bash
kubectl get all -A                      # everything, every namespace
kubectl describe pod <name>             # events + why a pod is unhealthy
kubectl logs <pod> [-f]                 # container logs (follow)
kubectl exec -it <pod> -- sh            # shell into a container
kubectl config get-contexts             # which clusters kubectl knows
```
