# Kubernetes & DevOps — Hands-On Exercise Book

A practical, build-it-yourself path from first cluster to a production-style multi-tier deployment with CI/CD. Every exercise runs on a local kind cluster. Work top to bottom; each module assumes the previous one. Companion repo: github.com/kushwaha001/k8s-learn

How to use this book: read the Concept, type the commands yourself (don't copy-paste blindly — predict the output first), then attempt the Pro Challenge without looking at hints. The challenges are where real understanding is forged.

| Symbol | Meaning |
|---|---|
| Concept | The idea you must understand before doing |
| Do it | Exact commands / manifests to run |
| Verify | How to confirm it worked |
| Pro Challenge | Open-ended task a strong engineer should be able to solve |


## Module 0 — Environment & Cluster Anatomy

Concept: kind runs each Kubernetes node as a Docker container. The 'control plane' (api-server, etcd, scheduler, controller-manager) and add-ons (CoreDNS, CNI) themselves run as Pods. kubectl is a REST client talking to the api-server; a 'context' binds kubectl to one cluster + user + namespace.

### Do it — recreate and dissect the cluster

```bash
kind create cluster --name learn
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A                       # control plane as pods
kubectl config get-contexts               # kubectl knows which clusters
kubectl config current-context            # -> kind-learn
docker ps                                 # the 'node' is a container
docker exec -it learn-control-plane crictl ps   # containers INSIDE the node
```

### Verify

- `kubectl get nodes` shows STATUS=Ready
- `kubectl get pods -A` shows api-server/etcd/scheduler/coredns all Running

> 🔥 **PRO CHALLENGE:** Find the etcd data directory inside the control-plane container, and explain in one sentence what would happen to your cluster state if it were deleted. Then describe (don't run) how you would back etcd up with `etcdctl snapshot save`.


## Module 1 — Pods, Multi-Container Patterns & Ephemeral Debug

Concept: a Pod is one or more containers sharing a network namespace (same localhost/IP) and optional volumes. You rarely create bare Pods in production, but understanding them is the foundation. Key patterns: init containers (run-to-completion before app starts), sidecars (run alongside, e.g. log shipper), and ephemeral containers (attach a debug shell to a running Pod with no shell of its own).

### Do it — bare pod, then a sidecar pattern

```bash
# 1) simplest pod
kubectl run hello --image=nginx:1.27 --restart=Never
kubectl get pod hello -o wide
kubectl describe pod hello | sed -n '1,30p'

# 2) two containers sharing a volume (init writes, web serves)
kubectl apply -f exercises/m1-sidecar.yaml   # you will author this (see below)
kubectl exec -it web-with-sidecar -c app -- cat /usr/share/nginx/html/index.html
```

Author exercises/m1-sidecar.yaml as a Pod with: an initContainer that writes an index.html into an emptyDir volume, and a main nginx container that mounts the same volume at /usr/share/nginx/html.

### Do it — ephemeral debug container

```bash
# nginx image has no shell tools; attach a debug container that does
kubectl debug -it hello --image=busybox:1.36 --target=hello -- sh
#   inside: wget -qO- localhost:80 ; nslookup kubernetes.default ; exit
```

> 🔥 **PRO CHALLENGE:** Build a Pod with an initContainer that BLOCKS startup until a TCP port on a Service named `db` is reachable (a real-world 'wait-for-dependency' pattern). Hint: a busybox init container running `until nc -z db 5432; do sleep 2; done`. Prove it stays in Init state until you create the db Service+Pod.


## Module 2 — Deployments, Rolling Updates, Rollbacks & Self-Healing

Concept: a Deployment manages a ReplicaSet which keeps N identical Pods alive. It is the reconciliation loop in action — declare desired state, the controller makes reality match. Updating the Pod template triggers a rolling update (new ReplicaSet scales up while old scales down) governed by maxSurge/maxUnavailable. You can pause, resume, and roll back.

### Do it

```bash
kubectl apply -f manifests/             # the web Deployment + Service from the repo
kubectl get deploy,rs,pods -l app=web

# self-healing: delete a pod, watch it return
kubectl delete pod -l app=web --wait=false
kubectl get pods -l app=web -w          # Ctrl-C when a new one is Running

# rolling update + watch the rollout
kubectl set image deploy/web nginx=nginx:1.27-alpine
kubectl rollout status deploy/web
kubectl rollout history deploy/web

# break it on purpose, then roll back
kubectl set image deploy/web nginx=nginx:does-not-exist
kubectl rollout status deploy/web --timeout=30s    # will fail
kubectl rollout undo deploy/web
```

### Verify

- After delete, replica count returns to 3 automatically
- `kubectl rollout history` shows multiple revisions
- After undo, Pods are Running on the last good image

> 🔥 **PRO CHALLENGE:** Configure the Deployment for a ZERO-downtime update under load: set maxUnavailable=0, maxSurge=1, add a readinessProbe, then run a tight curl loop via `kubectl port-forward` in one terminal while you trigger an image update in another. Capture whether any request failed. Then deliberately set maxUnavailable=100% and show the difference.


## Module 3 — Services, Cluster DNS & Service Discovery

Concept: Pods are mortal and get new IPs. A Service is a stable virtual IP + DNS name that load-balances across Pods matching a label selector. Types: ClusterIP (internal), NodePort (opens a port on every node), LoadBalancer (cloud LB). CoreDNS gives every Service a name like `web.default.svc.cluster.local`. A 'headless' Service (clusterIP: None) returns Pod IPs directly — used by StatefulSets.

### Do it

```bash
kubectl get svc web
# resolve + hit the service from inside the cluster
kubectl run tester --image=curlimages/curl:8.10.1 -it --rm --restart=Never -- \
  sh -c "nslookup web; curl -s http://web/ | head -n5"

# NodePort + kind port mapping
kubectl patch svc web -p '{"spec":{"type":"NodePort"}}'
kubectl get svc web -o wide              # note the 3xxxx nodePort
```

> 🔥 **PRO CHALLENGE:** Run TWO Deployments (web-v1 and web-v2) and a SINGLE Service whose selector matches BOTH (shared label). Curl the Service ~20 times and prove traffic is load-balanced across both versions (hint: customize each version's index.html, or read the responding Pod via `hostname`). This is the primitive behind canary releases.


## Module 4 — ConfigMaps, Secrets & the 12-Factor Config

Concept: never bake config into images. ConfigMaps hold non-sensitive key/values; Secrets hold sensitive ones (base64-encoded at rest, not encrypted by default). Both can be injected as environment variables or mounted as files. Mounted ConfigMaps update live; env vars do not (require a Pod restart).

### Do it

```bash
kubectl create configmap app-config \
  --from-literal=GREETING="Hello from K8s" --from-literal=TIER=backend
kubectl create secret generic app-secret \
  --from-literal=API_KEY="s3cr3t-123"

kubectl get cm app-config -o yaml
kubectl get secret app-secret -o jsonpath='{.data.API_KEY}' | base64 -d ; echo
```

Then author a Deployment that consumes app-config as env vars (envFrom) and mounts app-secret as files under /etc/secret. Exec in and print both.

> 🔥 **PRO CHALLENGE:** Demonstrate the live-reload difference: mount the ConfigMap as a volume, exec in and `cat` a value, then `kubectl edit cm app-config`, wait ~60s, and `cat` again from the SAME running Pod — show the file changed WITHOUT a restart. Explain why an env-var injection would NOT have updated.


## Module 5 — Volumes, PersistentVolumeClaims & StatefulSets

Concept: container filesystems are ephemeral. PersistentVolumes (PV) are cluster storage; a PersistentVolumeClaim (PVC) is a request for storage that binds to a PV (dynamically provisioned via a StorageClass — kind ships `standard`). StatefulSets give Pods stable names (web-0, web-1), stable storage (one PVC each), and ordered rollout — needed for databases.

### Do it — prove persistence survives a Pod delete

```bash
# PVC + a pod that writes to it
kubectl apply -f exercises/m5-pvc-pod.yaml      # author: 1Gi PVC + busybox writing a file
kubectl exec data-writer -- sh -c 'echo hi-$(date +%s) >> /data/log.txt; cat /data/log.txt'
kubectl delete pod data-writer
kubectl apply -f exercises/m5-pvc-pod.yaml      # recreate
kubectl exec data-writer -- cat /data/log.txt   # old data still there
```

### Do it — a StatefulSet

```bash
kubectl apply -f exercises/m5-statefulset.yaml  # 3 replicas, volumeClaimTemplates
kubectl get pods -l app=stateful -o wide        # web-0, web-1, web-2 in order
kubectl get pvc                                 # one PVC per pod, stable
```

> 🔥 **PRO CHALLENGE:** Deploy a single-node PostgreSQL as a StatefulSet with a PVC, create a table and insert a row via `kubectl exec ... psql`, delete the Pod, and prove the row survived. Bonus: explain why you used a headless Service and what `postgres-0.pg.default.svc` resolves to.


## Module 6 — Probes, Resources, QoS & Pod Disruption

Concept: liveness probe (restart a hung container), readiness probe (remove from Service endpoints until ready), startup probe (protect slow starters). resources.requests drive scheduling; limits cap usage (CPU throttled, memory OOM-killed). The request/limit ratio determines QoS class: Guaranteed, Burstable, BestEffort — which decides eviction order.

### Do it

```bash
# watch a liveness probe restart a deliberately-broken container
kubectl apply -f exercises/m6-liveness.yaml   # probe hits /healthz; app deletes it after 20s
kubectl get pod liveness-demo -w              # RESTARTS climbs

# see QoS class
kubectl get pod <name> -o jsonpath='{.status.qosClass}{"\n"}'

# trigger an OOM kill
kubectl apply -f exercises/m6-oom.yaml        # limit 32Mi, container allocates 100Mi
kubectl describe pod oom-demo | grep -A2 'Last State'   # OOMKilled
```

> 🔥 **PRO CHALLENGE:** Create three Pods that land in each QoS class (Guaranteed, Burstable, BestEffort) by varying requests/limits. Then add a PodDisruptionBudget to your `web` Deployment that guarantees at least 2 Pods stay up, and prove `kubectl drain` on a (multi-node cluster) respects it.


## Module 7 — Scheduling: Labels, Affinity, Taints & Topology Spread

Concept: the scheduler places Pods on nodes by filtering (does it fit? tolerations?) and scoring (affinity, spread). Tools: nodeSelector (simple), node/pod affinity & anti-affinity (complex 'near'/'far' rules), taints+tolerations (repel Pods unless they tolerate), and topologySpreadConstraints (even spread across zones/nodes for HA). Requires the multi-node cluster: `kind create cluster --name multi --config kind-config.yaml`.

### Do it

```bash
kubectl get nodes
kubectl label node multi-worker disktype=ssd
# pin a pod to ssd nodes via nodeSelector, then via nodeAffinity (required vs preferred)

# taint a node and watch pods avoid it
kubectl taint nodes multi-worker2 dedicated=batch:NoSchedule
# only pods with a matching toleration will schedule there
```

> 🔥 **PRO CHALLENGE:** Use podAntiAffinity to guarantee no two `web` replicas ever share a node, then scale to MORE replicas than you have nodes and explain why some Pods stay Pending. Then add a topologySpreadConstraint with maxSkew=1 and contrast the behavior.


## Module 8 — Ingress & External Access

Concept: a Service of type LoadBalancer per app is wasteful. An Ingress is an L7 router (host/path based) fronted by one Ingress Controller (nginx, traefik). You define rules like `app.local/api -> api-svc` and `app.local/ -> web-svc`. kind needs the controller installed and ports mapped (your kind-config.yaml already maps a host port).

### Do it

```bash
# install the nginx ingress controller for kind
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml
kubectl -n ingress-nginx wait --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=120s

# author exercises/m8-ingress.yaml: host demo.local, path / -> web, /v2 -> web-v2
kubectl apply -f exercises/m8-ingress.yaml
curl -H 'Host: demo.local' http://localhost:8080/
curl -H 'Host: demo.local' http://localhost:8080/v2
```

> 🔥 **PRO CHALLENGE:** Expose two apps under one host using path-based routing AND a second host using host-based routing in a single Ingress. Add a default backend that returns a custom 404. Bonus: terminate TLS with a self-signed cert stored in a Secret.


## Module 9 — Jobs, CronJobs & DaemonSets

Concept: not everything is a long-running server. A Job runs a Pod to completion (with retries/parallelism); a CronJob schedules Jobs on a cron expression; a DaemonSet runs exactly one Pod per node (log/metrics agents). 

### Do it

```bash
# a Job that computes pi and exits
kubectl create job pi --image=perl:5.40 -- perl -Mbignum=bpi -wle 'print bpi(200)'
kubectl wait --for=condition=complete job/pi --timeout=60s
kubectl logs job/pi

# a CronJob every minute
kubectl create cronjob heartbeat --image=busybox:1.36 --schedule='*/1 * * * *' \
  -- /bin/sh -c 'date; echo alive'
kubectl get cronjob,jobs

# a DaemonSet (author exercises/m9-daemonset.yaml) -> one pod per node
kubectl apply -f exercises/m9-daemonset.yaml
kubectl get pods -o wide -l app=node-agent
```

> 🔥 **PRO CHALLENGE:** Build a Job with completions=6 and parallelism=2 that processes 'work items' (each Pod sleeps a random time and prints an index), and observe the queue drain two at a time. Add backoffLimit and force a failure to watch the retry behavior.


## Module 10 — Horizontal Pod Autoscaling

Concept: an HPA watches a metric (CPU by default) and scales replicas between min and max to hit a target. Requires metrics-server (kind doesn't ship it). The control loop samples every ~15s and scales up fast / down slow.

### Do it

```bash
# install metrics-server (with kind's self-signed kubelet certs, add --kubelet-insecure-tls)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deploy metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl top nodes ; kubectl top pods

kubectl autoscale deploy/web --cpu-percent=50 --min=2 --max=10
# generate load
kubectl run load --image=busybox:1.36 -it --rm --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://web/ >/dev/null; done"
kubectl get hpa web -w
```

> 🔥 **PRO CHALLENGE:** Drive the HPA from 2 up to its max under load, then remove the load and time how long the scale-DOWN takes. Explain the stabilization window. Bonus: write an HPA v2 that scales on a custom metric or memory instead of CPU.


## Module 11 — RBAC, ServiceAccounts, SecurityContext & NetworkPolicy

Concept: every request to the api-server is authenticated (as a user or ServiceAccount) and authorized via RBAC (Role/ClusterRole + RoleBinding/ClusterRoleBinding). SecurityContext hardens Pods (runAsNonRoot, readOnlyRootFilesystem, drop capabilities). NetworkPolicies are firewall rules between Pods (default-deny then allow).

### Do it — least-privilege ServiceAccount

```bash
kubectl create serviceaccount viewer
# Role: read-only on pods in this namespace
kubectl create role pod-reader --verb=get,list,watch --resource=pods
kubectl create rolebinding viewer-binds --role=pod-reader --serviceaccount=default:viewer
# test what that SA can/can't do:
kubectl auth can-i list pods --as=system:serviceaccount:default:viewer       # yes
kubectl auth can-i delete pods --as=system:serviceaccount:default:viewer     # no
```

### Do it — harden a Pod

```bash
# author exercises/m11-hardened.yaml with securityContext:
#   runAsNonRoot: true, runAsUser: 1000, readOnlyRootFilesystem: true,
#   allowPrivilegeEscalation: false, capabilities.drop: ["ALL"]
kubectl apply -f exercises/m11-hardened.yaml
kubectl exec hardened -- id          # uid=1000, not root
kubectl exec hardened -- touch /foo  # should FAIL (read-only fs)
```

> 🔥 **PRO CHALLENGE:** Implement a default-deny NetworkPolicy in a namespace, then write a policy that allows ONLY the `web` Pods to reach the `db` Pods on port 5432 and nothing else. Prove it: a curl from web->db succeeds, an unrelated Pod->db fails. (Note: kindnet doesn't enforce NetworkPolicy — recreate the cluster with Calico to actually test enforcement, and explain why the CNI matters.)


## Module 12 — Observability, Events & Debugging

Concept: when things break you read logs, events, and describe output before anything else. Master `kubectl logs` (--previous for crashed containers), `kubectl get events --sort-by=.lastTimestamp`, `kubectl describe`, and `kubectl debug` for nodes and Pods.

### Do it — a debugging gauntlet

```bash
# deliberately break things, then diagnose using ONLY kubectl:
kubectl run crasher --image=busybox:1.36 --restart=Never -- /bin/sh -c 'exit 1'
kubectl get pod crasher                      # CrashLoopBackOff
kubectl describe pod crasher | tail -n15     # events explain why
kubectl logs crasher --previous              # last crash output

# a bad image
kubectl run typo --image=nginx:doesnotexist --restart=Never
kubectl describe pod typo | grep -i -A2 events   # ImagePullBackOff

# events stream
kubectl get events --sort-by=.lastTimestamp | tail -n20
```

> 🔥 **PRO CHALLENGE:** Create a 'mystery' broken Deployment (wrong label selector so the Service has zero endpoints) and debug it end-to-end using only kubectl: identify that `kubectl get endpoints web` is empty, trace it to the selector mismatch, and fix it. Write down the exact 4-command diagnosis path you'd reuse.


## Module 13 — Packaging with Kustomize & Helm

Concept: copying YAML per environment doesn't scale. Kustomize (built into kubectl) layers patches over a base for dev/staging/prod with no templating. Helm packages an app as a versioned 'chart' with templated values and release lifecycle (install/upgrade/rollback).

### Do it — Kustomize overlays

```bash
# structure: base/ (deployment+service) and overlays/dev, overlays/prod
#   prod patch: replicas=5, different image tag, resource limits
kubectl kustomize exercises/kustomize/overlays/prod    # render, don't apply
kubectl apply -k exercises/kustomize/overlays/dev
```

### Do it — Helm

```bash
# (install helm separately) then:
helm create mychart
helm template mychart                         # render locally
helm install web ./mychart --set replicaCount=3
helm upgrade web ./mychart --set image.tag=1.27-alpine
helm rollback web 1
helm history web
```

> 🔥 **PRO CHALLENGE:** Convert the repo's manifests/ into a Helm chart with values for image, tag, replicaCount, and resource limits. Then create a Kustomize equivalent. Write 3 sentences on when you'd choose Kustomize vs Helm.


## Module 14 — CI/CD & GitOps

Concept: the repo already has a GitHub Actions workflow that spins up kind, applies the manifests, and gates the merge on a healthy rollout. The next maturity step is GitOps: a controller (Argo CD / Flux) running IN the cluster continuously syncs the cluster to the Git repo — Git becomes the single source of truth, and `kubectl apply` by humans is banned.

### Do it — extend the pipeline

- Add a job that runs `kubeconform` or `kubectl apply --dry-run=server` to validate manifests before deploy
- Build a real app image in CI, push to GHCR, and have the deploy step reference the new tag
- Add a `helm lint` / `kustomize build` validation step

### Do it — try GitOps locally

```bash
# install Argo CD into the kind cluster
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd port-forward svc/argocd-server 8443:443
# point an Argo CD Application at github.com/kushwaha001/k8s-learn path=manifests
# then change replicas in Git and watch Argo CD sync the cluster automatically
```

> 🔥 **PRO CHALLENGE:** Wire Argo CD to your repo's manifests/ folder, change replicas from 3 to 4 in Git, push, and watch the cluster reconcile WITHOUT running kubectl apply. Then manually `kubectl scale` to 10 and watch Argo CD revert it (self-heal to Git). Explain what 'drift detection' means.


## Capstone — Ship a Real Multi-Tier Application

Bring it all together. Build and deploy a 3-tier app on the multi-node kind cluster, production-style. This is the exercise that proves you can actually operate Kubernetes.

### Requirements

- Tier 1 — Frontend: a stateless web Deployment (>=3 replicas), HPA on CPU, podAntiAffinity to spread across nodes
- Tier 2 — Backend API: Deployment reading config from a ConfigMap and credentials from a Secret, with readiness+liveness probes
- Tier 3 — Database: a StatefulSet with a PVC (data must survive Pod deletion), headless Service
- Networking: one Ingress routing `/` -> frontend and `/api` -> backend; NetworkPolicy so only backend may reach the DB
- Security: every Pod runs as non-root with a hardened securityContext; backend uses a least-privilege ServiceAccount
- Ops: a PodDisruptionBudget on the frontend; a CronJob that runs a nightly DB 'backup' (dump to a volume)
- Delivery: all manifests in Git, packaged with Kustomize (dev/prod overlays), deployed/validated by the GitHub Actions pipeline

### Acceptance tests (must all pass)

- Killing any single frontend Pod causes zero failed requests during a curl load loop
- Deleting the DB Pod and recreating it preserves previously written data
- A Pod that is NOT the backend cannot open a connection to the DB
- Scaling the cluster down (drain a node) never drops the frontend below the PDB minimum
- Pushing a manifest change to Git results in the cluster updating with no manual kubectl

> 🔥 **PRO CHALLENGE:** Write a one-page runbook: how you would diagnose 'the site is down', listing the exact kubectl commands in order (ingress -> service endpoints -> pod status -> logs -> events -> node health). A strong on-call engineer can do this from memory.


## Appendix — kubectl Muscle-Memory Cheat Sheet

| Task | Command |
|---|---|
| Everything in all namespaces | kubectl get all -A |
| Wide / more detail | kubectl get pods -o wide |
| Why is it broken | kubectl describe pod <name> |
| Logs (follow / previous crash) | kubectl logs <pod> -f   \|   --previous |
| Shell into a container | kubectl exec -it <pod> -- sh |
| Debug a distroless pod | kubectl debug -it <pod> --image=busybox --target=<c> |
| Events, newest last | kubectl get events --sort-by=.lastTimestamp |
| Service endpoints (empty = bad selector) | kubectl get endpoints <svc> |
| Dry-run server validation | kubectl apply -f x.yaml --dry-run=server |
| Explain any field | kubectl explain deployment.spec.strategy |
| Temporary throwaway pod | kubectl run tmp --image=curlimages/curl -it --rm --restart=Never -- sh |
| What can this SA do | kubectl auth can-i --list --as=system:serviceaccount:default:viewer |
| Watch a rollout | kubectl rollout status deploy/<name> |
| Undo a rollout | kubectl rollout undo deploy/<name> |
| Resource usage | kubectl top nodes ; kubectl top pods |
| Delete the lab cluster | kind delete cluster --name learn |
