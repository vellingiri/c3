# Highly available Kubernetes control plane (prod and cka: three control-plane nodes behind a load balancer)

Built and drilled 2026-10-20. Before this, every cluster had **one** control-plane node (`c1`): if it died, the API (kubectl, deploys, scheduling, Argo CD) was gone until it was rebuilt
(running pods kept serving). `prod` had three control-plane nodes behind one stable API address from 2026-10-20 until **2026-11-30, when it went back to one (`controller1`)**, still behind the `prod-api` load balancer (re-grow: uncomment `controller2`/`controller3` in `environments/prod/nodes.yaml`); `cka` was HA for the rehearsal and is back to one control plane behind the same kind of load balancer (recreated 2026-10-21, `cka-cluster.md`); `qa` has one (spare cluster; the same steps apply).

## The pieces
| Piece | What / where |
|---|---|
| API address | `https://api.<env>.rdulinux.com:6443` (DNS in `infra/infra.yaml`, keys `api-prod`, `api-cka`) = floating IP of an Octavia **TCP** load balancer `<env>-api` (listener `<env>-api-6443`, pool `<env>-api-pool`, TCP health monitor 3 s / 2 retries). `prod-api` is ACTIVE_STANDBY (two amphorae), `cka-api` SINGLE. TCP passthrough: clients see the API server's own certificate |
| Certificates | the API server certificate lists the API name, its floating IP, the old first-controller floating IP and the node IP, so old kubeconfigs keep working |
| Control-plane nodes | `c1` (kubeadm init), `c2`, `c3` (role `controller_join` in `nodes.yaml`, m1.small): stacked etcd on each (3 members, one failure tolerated), API server, controller-manager and scheduler (leader election) on each |
| Join commands | every control-plane node runs `k8s-publish-join.timer` (hourly): it writes `/nfsshare/join-<env>.sh` (workers) and `/nfsshare/join-cp-<env>.sh` (control plane, with a fresh certificate key) so **a node created later joins by itself**. `cloud-init/files/k8s-publish-join.sh` (serialised with a lock) |
| Load balancer members | `c3` runs `k8s-api-lb.timer` (every 30 s, `scripts/k8s-api-lb-reconciler.py`, installed by `scripts/install-k8s-api-lb-reconciler.sh`): members of `<env>-api-pool` = the ACTIVE servers tagged env=<env>, role=controller/controller_join. A new control-plane VM is added by itself, a deleted one removed (never the last member) |
| OVN VIP fix | the OVN VIP reconciler (`scripts/ovn-vip-binding-reconciler.py`) probes port 80 **and 6443**, so the API load balancers get the same stale-MAC protection as the app ones |

## Look at it
```bash
ssh c3 'openstack loadbalancer member list prod-api-pool -c name -c address -c operating_status'   # who is behind the VIP (ONLINE = gets traffic)
kubectl --kubeconfig ~/.kube/prod get endpoints kubernetes                                         # the real API servers inside the cluster
kubectl --kubeconfig ~/.kube/prod get nodes                                                        # controller1 control-plane, worker1..3 (was 3 control planes until 2026-11-30)
```
etcd members of a cluster (from a control-plane node): `crictl exec $(crictl ps --name '^etcd$' -q) etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key member list -w table`.
Your kubeconfigs point at the API name (`~/.kube/prod`, `~/.kube/cka`, and the CI runner's `/home/runner/.kube/config`; backup `config.bak-20261020-ha`).

## Convert a running single-controller cluster (what was done)
1. `ssh c3 'bash /root/octavia-k8s-api-lb.sh <env> <single|ha> <c1 private ip>'` (`scripts/octavia-k8s-api-lb.sh`): creates the load balancer and prints its floating IP.
2. Put the floating IP in `infra/infra.yaml` (`api-<env>`), `terraform apply` in `infra`.
3. `scripts/k8s-ha-convert.sh <env>` from your Mac: backups (tarball of `/etc/kubernetes`, an etcd snapshot), `kubeadm-config` controlPlaneEndpoint and certSANs, **new API server certificate** and a restart of the API server (about 30 to 60 s without the API, running pods keep running), every node's `kubelet.conf`, `kube-proxy` and `cluster-info` point at the API name, the join publisher installed on `c1`. Re-runnable.
4. Point your kubeconfig (`server:`) and the runner's at `https://api.<env>.rdulinux.com:6443`.
5. In `environments/<env>/nodes.yaml` set `api_endpoint` and add `c2`/`c3` (`role: controller_join`, `vars: { join_delay: "300" }` on the last so etcd takes one member at a time); `terraform apply`. They join, `c3` adds itself to the load balancer by the reconciler.
A **new** cluster built from nothing: create the load balancer first (step 1, with the floating IP of the first controller as the only member, or none), set `api_endpoint` in `nodes.yaml`; `kubeadm init` then uses the API name as its endpoint from the start.

## Drill results (cka, 2026-10-20)
| Test | Result |
|---|---|
| Conversion of the running cluster | API restart once, all nodes Ready afterwards, certificate with the new SANs, `kubectl` through the load balancer works |
| `c2`, `c3` joined | etcd 3 of 3 members, three apiservers listed by `kubectl get endpoints kubernetes`, load balancer members ONLINE |
| **First control plane `c1` powered off** (power cut) | the API stayed available through the load balancer: 5 failed requests out of 51 (one probe per second) during the 25 s until the load balancer marked the dead member (health monitor then 5 s x 3; tightened to 3 s x 2 afterwards), writes (a ConfigMap create) worked at once, controller-manager and scheduler leadership moved to `c2`; `c1` started again and rejoined etcd by itself (3 of 3 healthy), member back ONLINE |
| Prod conversion | front door 200, Argo 200, 12 of 12 pods, Argo `Synced Healthy` before and after |
| **Prod `c2`, `c3` created by Terraform** | both joined by themselves through `api.prod` (cloud-init only; after their kube-proxy and calico pods were restarted for the resolver, see below), etcd 3 of 3, three API servers behind the VIP (`kubectl -n default get endpoints kubernetes`), `prod-api-pool` 3 members `ONLINE`, 6 of 6 nodes Ready |
| **Prod first control plane `c1` powered off during live traffic** | the front door answered 200 on all 68 probes (one per second), the API failed 3 of 68 requests while the load balancer noticed (then 3 s x 2 monitor), a ConfigMap write worked at once, controller-manager and scheduler leadership moved to `c2`/`c3`; `c1` started again, rejoined, etcd 3 of 3. Found: CoreDNS stuck `Unknown` (below) |

## Things found while building it (all fixed)
- **Two overlapping runs of the join publisher** (the timer firing while an explicit run was going) wrote a key file that did not match the secret: `error decoding secret data with provided key: cipher: message authentication failed` and both new controllers failed to join in cloud-init. Fix: the publisher takes a lock (`flock`); the join in cloud-init retries and re-reads the file each time.
- **New nodes never became Ready: kubelet used systemd-resolved's resolver file, which on a fresh VM lists only the subnet's `8.8.8.8`**, so host-network pods (kube-proxy, calico) could not resolve `api.<env>.rdulinux.com` ("lookup ... on 8.8.8.8:53: no such host"). Fix: `KUBELET_EXTRA_ARGS=--resolv-conf=/etc/resolv.conf` in `/etc/default/kubelet`, written by `cloud-init/k8s-common.yaml.tftpl` **before** kubeadm runs (and `resolvConf` in the kubelet config at the end of each join template). Setting it only at the end was not enough: **pods keep the resolver file they started with**, so on prod `c2`/`c3` (which got the end-of-join fix only) kube-proxy and calico had to be restarted by hand (`kubectl -n kube-system delete pod` of the ones on those nodes) before the nodes went Ready; the by-hand fix on cka needed the same restart.
- **Side effect of that fix (found 2026-10-22): pods could no longer resolve outside names.** CoreDNS forwards to the node's `/etc/resolv.conf`, i.e. `192.168.2.2`, which lies inside the pod network `192.168.0.0/16`; Calico does not masquerade pod traffic whose destination is inside its pool, so the queries left with a pod source address and OpenStack dropped them (`i/o timeout` in the CoreDNS log; Argo CD could not reach github.com). Fix: `pod-dns-masq.service` on every node (a MASQUERADE for `192.168.0.0/16 -> 192.168.2.2`), in `cloud-init/k8s-common.yaml.tftpl`. Check: `kubectl -n kube-system logs -l k8s-app=kube-dns --tail=20` has no `i/o timeout`.
- The OVN VIP reconciler assumed port 80; for the API load balancers it would have "repaired" VIPs that were fine. It now probes 80 and 6443.
- **CoreDNS had both replicas on `c1`.** In the prod drill `c1` was powered off and started again, and after it came back both CoreDNS pods and the calico controller stayed `Unknown`: cluster DNS was down (the front door kept answering 200, apps use the database by address) until the pods were force-deleted and recreated. Fix, live on prod and cka: CoreDNS **3 replicas with a topology spread over nodes** (`maxSkew 1`, `kubernetes.io/hostname`), and the same patch at the end of `k8s-controller.yaml.tftpl` for new clusters. After a hard power-off of any node, look at `kubectl -n kube-system get pods | grep -v Running`: pods stuck `Unknown` on a node that is back are deleted with `--force --grace-period=0`.
- `kubeadm join` of two control planes at the same moment is fragile (etcd adds one member at a time): `join_delay` staggers them.

## Removing a node (do this BEFORE the VM is destroyed)
`scripts/k8s-retire-node.sh <env> <node>` drains the node, removes a control-plane node's **etcd member** while etcd still has its majority, and deletes the node object; then comment the node out in `environments/<env>/nodes.yaml` and `terraform apply` (the API load balancer member goes by itself). 
**What happens if the VM is just destroyed (2026-10-21, cka):** `c2` and `c3` were commented out in `nodes.yaml` and applied without that. Their etcd members stayed in the cluster, so etcd (3 members) had 1 of 3 left, **no majority: the API on `c1` hung** (`TLS handshake timeout` / `EOF` through `api.cka.rdulinux.com`), and the dead nodes would have stayed `NotReady`. The same applies to a dead worker (`qa` `w3`): its node object stays `NotReady` until `kubectl delete node`.
Recovery when etcd has lost its majority and the missing members are never coming back (on the surviving control-plane node, here `c1`; the cluster is read-only/dead until this is done):
1. Keep copies: the newest snapshot from `/var/backups/etcd` and a tarball of `/var/lib/etcd`.
2. Add `- --force-new-cluster` after `- --name=<node>` in `/etc/kubernetes/manifests/etcd.yaml` (kubelet restarts the etcd pod); wait until `etcdctl endpoint health` answers; `etcdctl member list` now shows only this member.
3. Put the manifest back **without** the flag (it must not stay: it would reset membership at every restart).
4. `kubectl delete node <dead nodes>`; check `kubectl get endpoints kubernetes -n default` lists only the live API servers; the load balancer members of deleted VMs are removed by the reconciler.
5. To grow back to three control planes: create the VMs again (`controller_join`), they join and are added to etcd by `kubeadm join`.
The cause is always the same: a node removed from the cluster by deleting its VM instead of by `k8s-retire-node.sh`.

## Limits and care
- **Prod has one control plane since 2026-11-30** (no etcd fault tolerance: if `controller1` dies the API is down until it is back or restored from `/nfsshare/etcd-backups/prod`; running pods keep serving). The text below that says three applies to the HA layout.
- Three control-plane nodes tolerate **one** failure (etcd majority). Two at once, and the API is read-only/unavailable until one is back (workloads keep running).
- Everything still runs on one host (`c3`). The load balancer, the control planes and the workers go down together with it.
- The certificate key published for control-plane joins is valid 2 hours and refreshed hourly; the files are on the NFS share (the control-plane one is mode 0700, root).
- Capacity: each control-plane VM is 4 GB (m1.small); `prod-api` costs two amphorae (4 GB), `cka-api` one. RAM allocation limit on `c3`: `ram_allocation_ratio` 1.5, `disk_allocation_ratio` 2.5 (`CHANGELOG.md`).
- etcd backups: every control-plane node snapshots its own etcd every 6 hours (`/var/backups/etcd`, copied to `/nfsshare/etcd-backups/<env>`). Restore: `etcd-restore-rehearsal.md`.

## Shrinking prod from 3 to 1 (2026-11-30): lessons
Done by hand with the `k8s-retire-node.sh` steps (cordon, drain, `etcdctl member remove`, `kubectl delete node`), controller3 first, then controller2, checking etcd health between them.
- **Right after the last member removal all nodes went NotReady** for a few minutes. Cause: the VMs were still ACTIVE, so the reconciler kept them in `prod-api-pool`, and their apiservers (no etcd any more) answered the workers' kubelets badly. It recovered by itself once the load balancer marked them ERROR, but do not wait for that: **right after removing the etcd member, move `/etc/kubernetes/manifests/*.yaml` away on the removed controller** (this stops its apiserver; `mv` back to undo), or remove it from `prod-api-pool` straight away.
- The first `kubectl delete node` after a member removal can time out once; repeat it.
- Order for the VM removal: node out of the cluster, manifests stopped, then comment the node in `nodes.yaml` and `terraform apply`.
