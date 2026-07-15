# Running VProfile on a kubeadm Kubernetes Cluster

This guide replaces the Docker Compose / AWS EC2+ALB deployment in the
project's original README with a deployment on your own **kubeadm**
cluster. It's written step by step, on purpose — no all-in-one script —
so you understand what each command does and can adapt it to your
cluster.

**Related repositories:**

- **Source code (this app):**
  [`Multi-Stage-`](https://github.com/mennatallahkhaled513-cloud/Multi-Stage-) —
  the Spring MVC app, Dockerfile, and docker-compose stack this guide
  deploys onto Kubernetes.
- **Building the kubeadm cluster itself:** if you don't already have a
  kubeadm cluster to deploy onto, use
  [`Kubeadm-3controlplane`](https://github.com/mennatallahkhaled513-cloud/Kubeadm-3controlplane) —
  a step-by-step guide to standing up a 3 control-plane / 1 worker HA
  kubeadm cluster on AWS EC2 (VPC, security groups, Network Load
  Balancer in front of the API server, containerd, Flannel CNI). Once
  that cluster is `Ready`, come back here and start at Step 0 below.

Stack being deployed (same as docker-compose.yml):

| Service     | Runs as                    | K8s Service name | Port(s)      |
| ----------- | --------------------------- | ----------------- | ------------ |
| app         | Deployment (1 replica)       | `app`              | 8080         |
| db          | Deployment (1 replica, MySQL 5.7) | `db`         | 3306         |
| memcached   | Deployment (1 replica)       | `memcached`        | 11211        |
| rabbitmq    | Deployment (1 replica)       | `rabbitmq`         | 5672 / 15672 |

The service names (`db`, `memcached`, `rabbitmq`) are chosen to exactly
match the hostnames already hardcoded in
`src/main/resources/application.properties` (`jdbc.url`,
`memcached.active.host`, `rabbitmq.address`) — so **no code or config
change is needed**, only Kubernetes DNS resolving those names correctly.

---

## Architecture: manifest files and how they connect

Everything lives in the `manifests/` directory of this guide. The
diagram shows which manifest creates which object, and how objects
depend on each other (namespace and secret first, then the StatefulSet
that owns MySQL's storage, then the other two backing services, then
the app that talks to all three).

```
manifests/
│
├── namespace.yaml ──────────────────────────────────────────────────┐
│     Namespace: vprofile                                            │
│     Everything below is created inside this namespace.             │
│                                                                     │
├── mysql-secret.yaml                                                 │
│     Secret: mysql-secret                                           │
│       MYSQL_ROOT_PASSWORD = vprodbpass                             │
│       MYSQL_DATABASE      = accounts                                │
│     ConfigMap: mysql-initdb-config (created via `kubectl create     │
│       configmap`, not a file) — 01-db_backup.sql mounted at         │
│       /docker-entrypoint-initdb.d/ inside the mysql pod             │
│                                                                     │
├── mysql-statefulset.yaml ─────────┐                                 │
│     StatefulSet: db (1 replica)   │  reads Secret + ConfigMap       │
│       image: mysql:5.7 (local,    │  volumeClaimTemplates auto-      │
│       imported into containerd,   │  provisions its own PVC via the  │
│       imagePullPolicy: Never)     │  "local-path" StorageClass       │
│                                    │  (installed once, Step 0)       │
│                                    │                                 │
├── mysql-service.yaml               │                                 │
│     Service: db   ClusterIP :3306 ┘  DNS name "db" used by app      │
│                                                                     │
├── memcached.yaml                                                    │
│     Deployment: memcached (1 replica)                               │
│     Service:    memcached   ClusterIP :11211                       │
│       DNS name "memcached" used by app                             │
│                                                                     │
├── rabbitmq.yaml                                                      │
│     Deployment: rabbitmq (1 replica)                                │
│     Service:    rabbitmq    ClusterIP :5672 / :15672                │
│       DNS name "rabbitmq" used by app                              │
│                                                                     │
└── app.yaml ◄───────────────────────────────────────────────────────┘
      Deployment: app (1 replica)
        initContainers wait for db:3306, memcached:11211,
        rabbitmq:5672 to accept TCP connections before Tomcat starts
        image: vprofile-app:latest — built with docker on your build
        machine, `docker save`d to a tar, `scp`'d to every node, then
        `ctr -n k8s.io images import`ed into containerd on each node
        (no registry, no `docker push`/`docker pull`). imagePullPolicy: Never
      Service: app   NodePort :30080 → :8080
```

**Request flow once everything is up:**

```
Browser
  │  http://<NODE_IP>:30080
  ▼
Service "app" (NodePort)
  │
  ▼
Pod "app" (Tomcat, port 8080)
  │
  ├──► Service "db"        (ClusterIP :3306)  ──► Pod "db-0"      (StatefulSet, MySQL 5.7, PVC via local-path)
  ├──► Service "memcached" (ClusterIP :11211) ──► Pod "memcached" (Deployment)
  └──► Service "rabbitmq"  (ClusterIP :5672)  ──► Pod "rabbitmq"  (Deployment)
```

The app pod never needs an IP address for `db`, `memcached`, or
`rabbitmq` — it resolves them by Service name via Kubernetes' internal
DNS (CoreDNS), which is why `application.properties` doesn't need to
change between docker-compose and Kubernetes.

> **Why a StatefulSet for MySQL instead of a Deployment + separate PVC:**
> a StatefulSet gives the pod a stable identity (`db-0`) and provisions
> its own PVC automatically via `volumeClaimTemplates`, so the PVC
> survives pod restarts/rescheduling without a separate PVC manifest to
> manage.
>
> **Why a StorageClass (local-path) instead of a manual PV:** it's the
> simplest option — install `local-path-provisioner` once (Step 0), mark
> it as the default StorageClass, and every PVC (including the
> StatefulSet's) gets its storage created and bound automatically. No
> hostPath, no `nodeAffinity` to manage by hand.
>
> **Why no registry:** you're building the image yourself and moving it
> node-to-node directly — `docker save` → `scp` → `ctr images import`
> into containerd's own image store (containerd doesn't share Docker's
> local image cache, so this manual import step replaces `docker push`/`docker pull`).

---

## 0. Prerequisites

Before starting, make sure your kubeadm cluster already has:

1. **A working kubeadm cluster** — `kubectl get nodes` shows all nodes as `Ready`.
   (If you need to build one first, see
   [`Kubeadm-3controlplane`](https://github.com/mennatallahkhaled513-cloud/Kubeadm-3controlplane)
   above.) This guide assumes **containerd** as the container runtime
   (the default for kubeadm), since the image-loading steps below use
   `ctr`/`crictl` directly.
2. **A CNI plugin installed** (Calico, Flannel, Cilium, etc.) — pods can't
   get IPs without this.
3. **A default StorageClass** — MySQL needs persistent storage, and this
   guide uses dynamic provisioning instead of a manual PV. Check if you
   already have one:
   ```
   kubectl get storageclass
   ```
   If you have none, the simplest option for a lab/small cluster is the
   [local-path-provisioner](https://github.com/rancher/local-path-provisioner):
   ```
   kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.30/deploy/local-path-storage.yaml
   kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
   ```
   Confirm it's marked default:
   ```
   kubectl get storageclass
   # local-path should show (default) next to its name
   ```
4. **`git` and `docker` installed** on the machine you'll use to build
   the app image. This can be one of the cluster nodes or any other
   machine — it only needs to be able to reach the cluster nodes over
   `scp`/SSH afterward.
5. **No container registry needed.** Since you're building the image
   yourself, it's moved to every node with `docker save` + `scp` +
   `ctr images import` directly into containerd — no Docker Hub account,
   no `docker push`/`docker pull`. Step 2 covers this.

---

## 1. Install git + docker, then get the project source

On the machine you'll build the image on (Amazon Linux / RHEL-style example — adjust for your distro):

```
sudo dnf install -y git docker
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

Log out and back in so your user can run `docker` without `sudo`, then clone the repo:

```
git clone https://github.com/mennatallahkhaled513-cloud/Multi-Stage-
cd sourcecodeseniorwr
```

Confirm you have these files (they're what the Dockerfile needs):

```
ls
# Dockerfile  docker-compose.yml  docker/  pom.xml  src/
```

---

## 2. Build the image and load it into containerd on every node (no registry)

Since you're not using a registry, the image has to be built once and
manually moved onto **every node that will run the `app` pod** —
containerd on each node needs its own local copy in its own image
store (it doesn't share Docker's image cache, and it doesn't share
images between nodes automatically the way `docker compose` does on a
single machine).

1. Build the image locally with Docker:
   ```
   docker build -t vprofile-app:latest .
   ```

2. Save it to a tar file:
   ```
   docker save vprofile-app:latest -o vprofile-app.tar
   ```

3. Copy the tar to every node that can run the `app` pod (repeat for each node):
   ```
   scp vprofile-app.tar <user>@<NODE_IP>:~/
   ```

4. On **each** node, import the tar directly into containerd's image
   store — this must go into the `k8s.io` namespace, since that's the
   namespace kubelet/containerd use when starting pods:
   ```
   sudo ctr -n k8s.io images import ~/vprofile-app.tar
   ```

5. Verify the image landed correctly on each node:
   ```
   sudo crictl images | grep vprofile-app
   ```

6. `manifests/app.yaml` should reference the image with **no
   registry prefix** and `imagePullPolicy: Never` (so kubelet uses the
   locally imported image instead of trying to pull one):
   ```yaml
   image: vprofile-app:latest
   imagePullPolicy: Never
   ```

> **Rebuilding later?** Repeat steps 1–5 with a new tag (e.g.
> `vprofile-app:v2`), update the tag in `app.yaml`, then
> `kubectl rollout restart deployment/app` — or delete the app pod so it
> gets recreated and picks up the new local image.

---

## 3. Create the namespace

Keeps all VProfile resources grouped together and easy to clean up later.

```
kubectl apply -f manifests/namespace.yaml
kubectl config set-context --current --namespace=vprofile
```

The second command just makes `kubectl` default to this namespace for
the rest of the steps, so you don't need `-n vprofile` on every command.

---

## 4. Create the MySQL secret

```
kubectl apply -f manifests/mysql-secret.yaml
```

This stores `MYSQL_ROOT_PASSWORD` (`vprodbpass`, same default as the
docker-compose file) and `MYSQL_DATABASE` (`accounts`) as a Secret
instead of plain environment variables.

---

## 5. Load the database seed file as a ConfigMap

The project ships a SQL dump (`docker/db/01-db_backup.sql`) that
docker-compose auto-imports into MySQL on first start. In Kubernetes we
do the same thing by mounting it into MySQL's
`/docker-entrypoint-initdb.d/` directory via a ConfigMap:

```
kubectl create configmap mysql-initdb-config \
  --from-file=docker/db/01-db_backup.sql \
  --namespace=vprofile
```

> If this file is larger than ~1 MB, `ConfigMap` will reject it — in that
> case let me know and I'll switch this step to an init container that
> loads the dump from a mounted volume instead.

---

## 6. Create the MySQL StatefulSet and Service

```
kubectl apply -f manifests/mysql-statefulset.yaml
kubectl apply -f manifests/mysql-service.yaml
```

The StatefulSet's `volumeClaimTemplates` provisions its own PVC
automatically through the `local-path` StorageClass installed in Step 0
— no manual PV, no `nodeAffinity` to manage by hand.

Wait until the pod is ready:

```
kubectl get pods -w
```

Press `Ctrl+C` once the `db-0` pod shows `1/1 Running`.

Confirm the PVC was created and bound automatically:

```
kubectl get pvc
# should show something like: data-db-0   Bound   pvc-xxxxxxxx
```

---

## 7. Deploy Memcached and RabbitMQ

```
kubectl apply -f manifests/memcached.yaml
kubectl apply -f manifests/rabbitmq.yaml
```

Check both come up:

```
kubectl get pods
```

---

## 8. Deploy the app

```
kubectl apply -f manifests/app.yaml
```

This Deployment includes three `initContainers` that wait for `db`,
`memcached`, and `rabbitmq` to accept TCP connections before Tomcat
starts — this prevents the classic "app crashes because MySQL wasn't
ready yet" problem.

Watch it come up:

```
kubectl get pods -w
kubectl logs -f deployment/app
```

---

## 9. Access the app

The Service in `app.yaml` is type `NodePort`, exposed on port
**30080** on every node. Get a node's IP:

```
kubectl get nodes -o wide
```

Then open in a browser:

```
http://<ANY_NODE_IP>:30080/
```

RabbitMQ's management UI is reachable inside the cluster on
`rabbitmq:15672`. To view it from your own machine, port-forward it:

```
kubectl port-forward svc/rabbitmq 15672:15672
```

Then open `http://localhost:15672` (guest/guest).

---

## 10. Verify everything

```
kubectl get all -n vprofile
```

You should see 3 Deployments (`app`, `memcached`, `rabbitmq`), 1
StatefulSet (`db`), 4 Pods all `Running`, and 4 Services.

Quick health check from inside the cluster:

```
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \
  curl -I http://app:8080/
```

Expect `HTTP/1.1 200`.

---

## 11. Troubleshooting

| Symptom | Likely cause | Check |
| --- | --- | --- |
| `app` pod stuck in `Init:0/3` | db/memcached/rabbitmq not ready yet, or wrong service name | `kubectl logs <app-pod> -c wait-for-db` |
| `app` pod `CrashLoopBackOff` | DB not reachable, or wrong credentials | `kubectl logs <app-pod>` |
| `db-0` pod `Pending` | No default StorageClass, or provisioner pod not running | `kubectl get storageclass`, `kubectl describe pvc data-db-0` |
| `ImagePullBackOff` / `ErrImageNeverPull` on `app` | Image wasn't imported into containerd on the node the pod landed on, or `imagePullPolicy` isn't `Never` | `sudo crictl images \| grep vprofile-app` on that node, `kubectl describe pod <app-pod>` |
| Can't reach `:30080` | Firewall blocking NodePort range, or wrong node IP | `kubectl get svc app -o wide`, check node's security group / firewall rules |

---

## 12. Cleaning up

To remove everything you deployed:

```
kubectl delete namespace vprofile
```

This deletes every resource in this guide, including the MySQL data
volume (the PVC dynamically provisioned by the StatefulSet, and the
underlying disk the `local-path` provisioner created for it). If you
want to keep the data, delete individual resources instead of the whole
namespace — note that deleting the StatefulSet itself does **not**
delete its PVC by default, so the data survives unless you also run
`kubectl delete pvc data-db-0`.

---

