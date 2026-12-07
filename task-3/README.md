# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy & Helm

This task grows the Task 2 stack:

- MySQL is split into **`mysql-write`** (1 replica, the replication source) and **`mysql-read`** (2 read-only replicas that copy every change through GTID replication).
- The app (`webapp-api:task3`) sends writes to `mysql-write` and reads to `mysql-read`.
- Everything is deployed as the cluster user **`dev-user`**, who has rights only in `webapp-stack` (plus PVs).
- A NetworkPolicy lets only the app and the MySQL Pods reach port 3306.
- All app objects are packaged as one Helm chart, **`webapp-stack`**, installed as release **`webapp`**.

![Architecture](images/architecture.png)

Browser → Ingress `webapp-ingress` → Service `webapp-api` → 2 app Pods → writes go to Service `mysql-write` (1 Pod), reads go to Service `mysql-read` (2 Pods). All 3 MySQL Pods use `mysql-pvc` → `mysql-pv` (`/data/webapp-mysql` on `minikube-m02`), each in its own folder: `write/` and `read/<pod-name>/`.

## Files

| Path | Content |
|------|---------|
| `mysql/` | `webapp-mysql:task3` image: `MYSQL_ROLE=source` or `replica`, GTID replication config |
| `webapp/` | `webapp-api:task3` image: reads `MYSQL_WRITE_HOST` and `MYSQL_READ_HOST` |
| `user/dev-user.csr` | Certificate signing request for `CN=dev-user`, `O=webapp-devs` (the private key is not committed) |
| `rbac/01-csr.yaml` | `CertificateSigningRequest` `dev-user` |
| `rbac/02-role.yaml` | Role `webapp-developer` + RoleBinding `webapp-developer-binding` (namespace `webapp-stack`) |
| `rbac/03-clusterrole.yaml` | ClusterRole `pv-manager` + ClusterRoleBinding `pv-manager-binding` |
| `webapp-stack/` | Helm chart |
| `webapp-stack/values.yaml` | Replicas, images, passwords, storage sizes, Ingress class |
| `webapp-stack/templates/secret.yaml` | Secret `mysql-secret` (+ `replication-password`) |
| `webapp-stack/templates/configmap.yaml` | ConfigMap `webapp-config` (`MYSQL_WRITE_HOST`, `MYSQL_READ_HOST`, no `MYSQL_HOST`) |
| `webapp-stack/templates/storage.yaml` | PV `mysql-pv` and PVC `mysql-pvc` |
| `webapp-stack/templates/mysql-write.yaml` | Deployment + Service `mysql-write` |
| `webapp-stack/templates/mysql-read.yaml` | Deployment + Service `mysql-read` |
| `webapp-stack/templates/webapp.yaml` | Deployment + Service `webapp-api` |
| `webapp-stack/templates/networkpolicy.yaml` | NetworkPolicy `mysql-allow-app` |
| `webapp-stack/templates/ingress.yaml` | Ingress `webapp-ingress` |

## Steps

Commands are for Git Bash, run from the `task-3` folder.

### 1. Prepare the cluster (admin)

```bash
minikube start
kubectl config use-context minikube
kubectl get pods -n kube-system -l k8s-app=calico-node

# Remove the Task 2 objects and the old MySQL data (Helm can't adopt objects it didn't create)
kubectl delete -n webapp-stack ingress/webapp-ingress \
  deploy/webapp-api deploy/mysql svc/webapp-api svc/mysql \
  configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
kubectl delete pv mysql-pv
minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
```

### 2. Build and load the `task3` images

```bash
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image ls | grep -E "webapp-(api|mysql)"
```

### 3. Create the user `dev-user` (admin)

```bash
openssl genrsa -out user/dev-user.key 2048
MSYS_NO_PATHCONV=1 openssl req -new -key user/dev-user.key -out user/dev-user.csr \
  -subj "/CN=dev-user/O=webapp-devs"
base64 < user/dev-user.csr | tr -d '\n'        # -> spec.request in rbac/01-csr.yaml

kubectl apply -f rbac/01-csr.yaml
kubectl certificate approve dev-user
kubectl get csr dev-user                       # Approved,Issued
kubectl get csr dev-user -o jsonpath='{.status.certificate}' | base64 -d > user/dev-user.crt
```

### 4. Give the user rights (admin)

```bash
kubectl apply -f rbac/02-role.yaml -f rbac/03-clusterrole.yaml
kubectl auth can-i create deployments -n webapp-stack --as dev-user   # yes
kubectl auth can-i create persistentvolumes --as dev-user              # yes
kubectl auth can-i get nodes --as dev-user                             # no
```

### 5. Add the user to the kubeconfig

```bash
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl config set-cluster k8s-lab --server="$SERVER" \
  --certificate-authority="$HOME/.minikube/ca.crt" --embed-certs=true
kubectl config set-credentials dev-user \
  --client-certificate=user/dev-user.crt --client-key=user/dev-user.key --embed-certs=true
kubectl config set-context dev-user@k8s-lab --cluster=k8s-lab --user=dev-user --namespace=webapp-stack
kubectl config use-context dev-user@k8s-lab
kubectl auth whoami
```

### 6. Install the chart as `dev-user`

```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack
helm install webapp ./webapp-stack -n webapp-stack
kubectl get pods -n webapp-stack -w
```

Open the app (admin context, second terminal):

```bash
kubectl --context minikube port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

## Design notes

- **One PVC, three servers:** `mysql-write` mounts the volume with `subPath: write`. `mysql-read` uses `subPathExpr: read/$(POD_NAME)`, so each replica Pod gets its own data folder even though all Pods of a Deployment share one spec. The PV's `nodeAffinity` keeps all 3 MySQL Pods on `minikube-m02`, where the `hostPath` folder lives.
- **Replication:** the source creates the database, the app user and the replication user `repl`. Each replica builds a unique `server_id` from its Pod IP, connects to the Service `mysql-write` with GTID auto-positioning, and then switches itself to `super_read_only`.
- **Service selectors:** `mysql-write` and `mysql-read` select on `app: mysql` **and** `role`. Without `role`, the write Service would also send traffic to the read-only servers.
- **RBAC:** a Role only works in its own namespace, and PVs have no namespace, so `persistentvolumes` are granted by the ClusterRole `pv-manager`. Helm stores each release as a Secret, so the Role includes `secrets`.
- **NetworkPolicy:** `mysql-allow-app` selects `app: mysql` with `policyTypes: [Ingress]`. This blocks all incoming traffic except TCP 3306 from `app: webapp-api` or `app: mysql` (two `from` items = OR). The second one is needed for replication.
- **Config changes:** the `webapp-api` Pod template has a `checksum/config` annotation, so `helm upgrade` restarts the app when the ConfigMap changes.
- **Windows notes:**
  - `mysql/Dockerfile` ends with `RUN chmod -x` on the init script, as in Task 2. Otherwise the entrypoint runs it instead of sourcing it, and the replica is never set up.
  - With the minikube Docker driver, the API server port changes after every `minikube start`. Re-run the `set-cluster k8s-lab` command from Step 5 after a restart.
  - If `openssl req` fails with `Can't open ...openssl.cnf`, point `OPENSSL_CONF` to an empty file first.

## Verification

Run as `dev-user` unless marked **admin**.

### 1–3. Identity and rights

```bash
kubectl auth whoami
kubectl auth can-i create ingresses -n webapp-stack
kubectl auth can-i create persistentvolumes
kubectl get nodes
```

Expected: `dev-user` in group `webapp-devs`, then `yes`, `yes`, then `Forbidden`.

<!-- screenshot: images/rbac.png -->

### 4–6. Helm release, objects, replicas

```bash
helm list -n webapp-stack
kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack
kubectl get deploy -n webapp-stack -o wide
```

Expected: release `webapp` `deployed`; `webapp-api 2/2`, `mysql-write 1/1`, `mysql-read 2/2`, all with tag `task3`.

<!-- screenshot: images/helm-objects.png -->

### 7. Data folders (admin)

```bash
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql /data/webapp-mysql/read
```

Expected: `read write`, plus one folder per `mysql-read` Pod.

<!-- screenshot: images/folders.png -->

### 8–9. Replication and read-only replica

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"'
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE test"'
```

Expected: `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`; then `ERROR 1290 ... --super-read-only`.

> Windows PowerShell 5.1 drops the inner `"` when calling `kubectl`, so MySQL only receives `SHOW` (`ERROR 1064`). Escape them there: `sh -c 'mysql -uroot -p$MYSQL_ROOT_PASSWORD -e \"SHOW REPLICA STATUS\G\"'`.

<!-- screenshot: images/replication.png -->

### 10–12. App config and API

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- env | grep MYSQL
curl.exe http://localhost:8080/api/info
curl.exe -X POST http://localhost:8080/api/messages -H "Content-Type: application/json" -d '{\"author\":\"student\",\"content\":\"hello\"}'
curl.exe http://localhost:8080/api/messages
```

Expected: `MYSQL_WRITE_HOST` and `MYSQL_READ_HOST`, no `MYSQL_HOST`; `"version": "task3"`, `write_db` with `read_only: 0` and `read_db` with `read_only: 1`; `written_to: mysql-write-...`, then the new message with `served_by: mysql-read-...`.

<!-- screenshot: images/app.png -->

### 13–14. NetworkPolicy

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"
kubectl run nettest -n webapp-stack --rm -it --restart=Never --image=busybox:1.36 -- nc -zv -w 3 mysql-write 3306
```

Expected: `connected` from the app; timeout from the `nettest` Pod.

<!-- screenshot: images/networkpolicy.png -->

### 15. Helm values

```bash
helm upgrade webapp ./webapp-stack -n webapp-stack --set app.replicaCount=3
kubectl get deploy webapp-api -n webapp-stack
helm rollback webapp 1 -n webapp-stack
```

Expected: `webapp-api` `3/3` after the upgrade, `2/2` after the rollback.

<!-- screenshot: images/helm-upgrade.png -->
