# Changelog (infrastructure release notes)

What changed in the lab infrastructure, newest first. One entry per day that mattered, with **breaking changes** called out because they are
what bites later. The matching app-side changes are in the finance repo (`docs/RELEASE_NOTES.md`, [PR 309](https://github.com/yourassets/finance/pull/309)). Design background: `docs/`.
Update this file in the same commit as any change, and list anything done **by hand** (not in Terraform) under "Not in Terraform".

## 2026-12-01 — `tailscale` VM (subnet router for remote access) defined in prod

- New node `tailscale` in `environments/prod/nodes.yaml` (role `tailscale`, `m1.tiny` = 2 GB, default security group; tags `prod`, `tailscale`), cloud-init part `cloud-init/tailscale.yaml.tftpl`, runbook `docs/tailscale.md`. `scripts/env-vms.py` never stops it. **Not applied yet.** It takes 2 GB of the RAM Nova can still allocate.

**Not in Terraform (to be done by hand):** Tailscale sign-in and the admin console settings (`docs/tailscale.md`).

## 2026-11-30 — c3: `reserved_host_memory_mb` 512 -> 4096

- `/etc/nova/nova.conf` `reserved_host_memory_mb = 4096` (nova-compute restarted; `scripts/c3-rebuild-all.sh` expects it): Nova keeps 4 GB for the host OS, MariaDB, RabbitMQ, OVN and Nova itself, so VMs can no longer be promised all of c3's RAM. With ratio 1.0 and the 12 GB freed by the smaller flavors (see the entry below) about 12.5 GB stays allocatable for new VMs and load-balancer failovers.

**Not in Terraform (done by hand on c3):** the nova.conf edit and restart.

## 2026-11-30 — c3 RAM: runner, rancher, finance (DR) and s3 get smaller flavors

- `environments/prod/nodes.yaml`: `runner` m1.medium-20g -> **m1.small-20g** (8 -> 4 GB, 4 -> 2 vCPU), `rancher` m1.medium-20g -> **m1.small-20g** (8 -> 4 GB), `finance` m1.small-20g -> **m1.small-2g-20g** (4 -> 2 GB), `s3` m1.small-20g -> **m1.small-2g-20g** (4 -> 2 GB). Frees 12 GB of the 74 GB promised to VMs on c3 (host: 78 GB), after the host ran out of memory on 2026-11-30 and the kernel killed the `rancher` VM.
- Done by hand, one VM at a time, with `openstack server resize --flavor <f> <vm>`, check, `openstack server resize confirm <vm>` (about 70 s each, disk stays 20 GB). **Order: finance, s3, rancher, runner**: a same-host resize holds the old and the new size at once, and with `ram_allocation_ratio` 1.0 only about 3.8 GB was free on paper, so the bigger savings go last. **Do not run Terraform while `s3` is resizing:** it holds every Terraform state (`docs/s3-state-store.md`).
- **Risk:** rancher at 4 GB may be too small (it used about 6.9 GB resident before the kill); watch `free -h` inside it and the Rancher UI; go to 6 GB (new flavor) or back to m1.medium-20g if it swaps or the agents flap.

## 2026-11-30 — c3: `ram_allocation_ratio` 1.2 -> 1.0 (hard RAM cap)

- `/etc/nova/nova.conf` `ram_allocation_ratio = 1.0` (backup `/root/nova.conf.bak-20261130`, `nova-compute` restarted); `scripts/c3-rebuild-all.sh` expects the same value. Why: at 1.2 Nova offered about 96 GB of VM RAM on an 80 GB host; the kernel OOM-killed the `rancher` VM at 20:31 IST (6.9 GB resident) with 72 of 78 GB in use and no swap.
- Nova's view at the time: total 80,142 MB, promised to VMs 76,288 MB, free on paper 3,854 MB. **Breaking:** only about 3.8 GB is left for new VMs and load-balancer failovers (an amphora is built before the old one is deleted). Free RAM (for example by keeping the cka cluster off) before starting big VMs.
- Not done yet: `reserved_host_memory_mb = 4096` (the default is 512): it would leave about 270 MB, so it needs 4 GB or more of VM RAM freed first. Swap on c3 is also still open.

**Not in Terraform (done by hand on c3):** the nova.conf edit and restart above.

## 2026-11-30 — prod Kubernetes control plane shrinks from 3 to 1

- `environments/prod/nodes.yaml`: `controller2` and `controller3` are commented out; `controller1` stays. Workers untouched.
- **Order matters and was followed:** both nodes left the cluster first (drain, etcd member removed, node deleted), then this change. **`terraform apply` has NOT been run for this change**; it destroys the two VMs, their floating IPs and DNS records, and needs the owner's explicit instruction.
- **Breaking:** prod no longer tolerates a control-plane failure. If `controller1` dies the API is down until it is back or restored from `/nfsshare/etcd-backups/prod` (`docs/etcd-restore-rehearsal.md`).
- Found: after the last etcd member removal all nodes were NotReady for a few minutes because the removed controllers stayed in `prod-api-pool`; see `docs/k8s-ha-control-plane.md` "Shrinking prod from 3 to 1".

**Not in Terraform (done by hand):** drain/etcd member removal/node delete, and `mv /etc/kubernetes/manifests/*.yaml /root/manifests-bak/` on controller2 and controller3.

## 2026-11-20 — `finance` (DR replica) moves into the prod stack; the dr environment is gone

- `environments/dr` is **deleted**; the VM `finance` (role `app`) is a node of `environments/prod/nodes.yaml` and carries `env=prod`. Same VM, port and floating IP: they are **imported** into the prod state by the `import` blocks in `environments/prod/moved.tf` (nothing is recreated).
- **Not applied yet.** Order: (1) `terraform apply` in environments/prod (adds the six objects to the prod state, sets env/tags to prod; the plan also powers `finance` on); (2) then, from a checkout of the commit before this change, `terraform state rm 'module.node["finance"]'` in environments/dr so the old state (key `openstack/dr/nodes/terraform.tfstate`) stops owning them. Never `destroy` the old stack. Until the apply, Nova still says `env=dr`, so `prod start` does not list `finance`.
- `scripts/env-vms.py`: `prod start --all` starts `finance` in the last tier (after the databases). A plain `prod stop` leaves it running (`SPARE_ON_PLAIN_STOP_ROLES = {"app"}`); stop it by name (`prod stop finance`). Docs: `docs/env-vms-maintenance.md`, `docs/dr-replica.md`.

**Not in Terraform:** nothing new; the state hand-over in step (2) is a manual state edit.

## 2026-11-20 — DR VM renamed `dr` -> `finance`

**Breaking changes**
- **`dr.rdulinux.com` is gone** (A record deleted, no alias). The DR VM is `finance` (192.168.2.80), reachable as `finance.rdulinux.com`; the PTR of .80 is `finance.rdulinux.com.`. Anything that used `ssh dr` / `dr.rdulinux.com` must use `finance.rdulinux.com` (finance repo: CI `DR_HOST` default).
- **DR is plain http again: `http://finance.rdulinux.com`, no TLS** (owner decision: no SSL on-prem). Apache serves :80 only (no redirect, no HSTS), mod_ssl disabled, certs and keys under /etc/ssl/finance-dr removed (tarball `/root/finance-dr-tls-retired-20261120.tgz` on the VM), `.env` `APP_BASE_URL`/`CORS_ORIGINS` are http, `COOKIE_SECURE=0`. A browser that opened https://finance.rdulinux.com (or dr) while the cert was installed, 2026-11-20 morning, may hold HSTS for up to a year (Apache sent `Strict-Transport-Security: max-age=31536000` on :443): clear it at chrome://net-internals/#hsts.
- The VM was **not** recreated: same instance id, floating IP and disk. Hostname, Apache `ServerName`, `CORS_ORIGINS` and the cloud-init hosts template now say `finance`.

**Terraform:** `environments/dr/nodes.yaml` node key `dr` -> `finance` (state moved with `terraform state mv`, no destroy). The `finance` A record moved from `infra/infra.yaml` (infra stack, `state rm`) to the node module (dr stack, `import`), so the node record and the service name are the same record.

**Not in Terraform (done by hand on the VM):** TLS removed (above), `hostnamectl set-hostname finance`, `/etc/hosts` and `/etc/cloud/templates/hosts.debian.tmpl`, `finance-dr.conf` (no `ServerAlias`), `/opt/finance/.env` `CORS_ORIGINS`.

## 2026-11-20 — QA is qa.rdulinux.com, finance.rdulinux.com is the DR replica

**Breaking changes**
- **`finance.rdulinux.com` no longer points at the QA load balancer.** It now resolves to 192.168.2.80 (the DR replica, VM `dr`). QA (`finance-lb`, 192.168.2.5) is **`qa.rdulinux.com`** (apex record of the `qa.rdulinux.com.` zone; the PTR of .5 follows it). Anything that still calls `http://finance.rdulinux.com/health` for QA now hits DR (HTTPS only, HTTP 301s). CI uses the IP and is unaffected.
- `dr.rdulinux.com` is kept as an extra name for the DR replica until the owner agrees to remove it.
- DR serves plain http://finance.rdulinux.com (no TLS, see 2026-11-20 DR rename); Chrome may hold HSTS for finance.rdulinux.com from QA days: clear it at chrome://net-internals/#hsts.

**Terraform:** `infra/infra.yaml` (`qa` record, `finance` ip), `modules/dns` (PTR target for an apex record, `moved` ptr[finance] -> ptr[qa]).

**Not in Terraform (done by hand on dr):** new cert from the private CA (~/finance-dr-ca on the admin Mac) with SANs finance.rdulinux.com, dr.rdulinux.com, 192.168.2.80 in /etc/ssl/finance-dr/finance.{crt,key}; Apache finance-dr.conf (ServerName finance, ServerAlias dr); /opt/finance/.env APP_BASE_URL=https://finance.rdulinux.com, CORS_ORIGINS=finance and dr origins. Backups: *.bak-20261120 next to each.

## 2026-11-19 — prod rebuilt with plain names, Rancher added, state store and runner recreated

**Breaking changes**
- **Prod VM names lose the `-prod` suffix.** Kubernetes nodes are `controller1..3` and `worker1..3`; `db1`, `db2`, `dbw1`, `runner`, `s3`, `rancher`. cka and qa keep `<role><n>-<env>` (`c1-cka`, `w1-qa`). The OpenStack host stays `c3`; never rename it (`controller3` exists because `c3.rdulinux.com` is the host).
- **The Terraform state store is `s3` (`s3.rdulinux.com`, 192.168.2.98), not `s3-prod`.** All four backends and remote-state blocks, the backup jobs on the backup box and the monitor were switched; `s3-prod` was deleted.
- **Prod pod network is `10.244.0.0/16`** (was `192.168.0.0/16`, which overlapped the floating network: pods could not reach 192.168.2.x). cka still has the old range.
- Control-plane flavor is `k8s.controller` (2 vCPU, 4 GB, 20 GB); `m1.small-20g` stays for the state store.

**What was done**
- `environments/prod/nodes.yaml`: the VMs above, new role `mgmt` (Rancher), `moved.tf` blocks for the old keys removed. Replacement was by `terraform state mv` + `apply -replace`, one VM at a time: `dbw1`, `db2`, `db1` (switchover first), the six Kubernetes nodes (with new pod network; database dumps, etcd snapshot and secrets saved first), then `s3`, `runner`, with every old VM deleted afterwards.
- Rancher v2.15.3 (single-node K3s on `rancher`, `rancher.rdulinux.com`) manages prod and cka. cka's agent still carries one hosts entry (pod range overlap) until cka is rebuilt.
- Load-balancer members are named after their VMs (`worker1`, `controller1`); the API reconciler on c3 names and renames members by VM name.
- `s3` runs RustFS from `/opt/rustfs/compose.yaml`; `s3-vm-restore.sh` installs the compose plugin and sets `RUSTFS_BIND_IP` to the VM's address; the kit on the backup box has the compose file.
- Scripts that order VMs (`env-vms.py`, `c3-vms-start.sh`, `c3-vms-stop.sh`) know the new names; docs updated.

**Not in Terraform (done by hand)**: K3s and Rancher installation (Helm), importing the clusters into Rancher, Patroni switchovers, restoring ArgoCD and the finance secrets on the new cluster, kubeconfigs (c3, the runner VM, the laptop), the GitHub runner registration and its copied ssh key, an Octavia database reset of `argo-lb`'s stuck `PENDING_UPDATE` and a failover of `prod-api`.
- Lesson: OpenStack counts stopped VMs against its RAM limit, and c3 ran out of real memory while a VM was being configured (cka `c1`/`w1` were stopped to relieve it).

---



## 2026-11-18: QA renamed to the prod/cka scheme and rebuilt

- `environments/qa`: VMs are now `c1-qa`, `w1-qa`, `w2-qa`, `w3-qa` (`<role><n>-<env>`), fqdn `c1-qa.rdulinux.com` etc. in the main zone (was `c1`..`w3`, `c1.qa.rdulinux.com`). env tag stays `qa`, so `scripts/env-vms.py qa` is unchanged.
- QA was destroyed and rebuilt (a rename in place would keep the old hostnames baked into cloud-init). **Breaking:** all QA IPs changed (c1-qa 10.0.1.101 / 192.168.2.107, w1-qa .207 / .56, w2-qa .222 / .118, w3-qa .51 / .120); the cluster has a new CA, so `~/.kube/qa` was replaced (context `qa`). State backup before: `/root/qa-rebuild-backup` on c3.
- `w3-qa` is now in nodes.yaml (it was running but commented out).

## 2026-11-21: incident: the end-to-end test VM pushed c3 into memory exhaustion (rancher killed, restarted)

- **What happened (21:14 to 21:21 IST):** while preparing an isolated end-to-end test of `c3-rebuild-all.sh` (a 10 GB VM `e2etest`, plus a 4 GB relay of the capture bundle and images through c3), c3 ran out of physical memory: load average 374, memory pressure 83 %, ssh nearly unusable, nothing responding for a few minutes. The kernel OOM killer killed the qemu process of **`rancher`** (8.4 GB) and some desktop-session processes (pipewire, wireplumber). The finance database pair, the finance app, the state store and the other VMs stayed up; Patroni never changed.
- **Fixed by:** stopping the relay, deleting `e2etest`, and `openstack server start rancher` (ACTIVE again). The flavor `e2e-test` and security group `e2e-isolated` made for the test were deleted. Nothing in Terraform changed.
- **Cause, and a standing risk:** c3 has 80 GB of RAM and **no swap**, but Nova allows 80,142 MB x 1.2 - 512 = about 95,650 MB, and 83,968 MB were already allocated before the test. Guests touch their memory over time, so real use (about 70 GB with the test VM gone, 78 GB with `rancher` back) is close to the physical limit. Free memory in Placement is **not** free memory on the host. A new VM of 8 GB or more, or a large copy, can now trigger the OOM killer. Do not start more VMs on c3 without checking `free -m` first.
- **Decision:** the end-to-end test of `c3-rebuild-all.sh` (platform restore from the bundle) does not run on c3 itself; it needs another machine (or a much larger host). The scoped test (preflight, layout) on the small Debian 13 VM was fine (8 GB, no copy).

## 2026-11-21: nightly c3 capture installed; state-store recovery rehearsed

- **On c3 (by script, `scripts/install-c3-dr-capture.sh`):** `c3-dr-capture.service` and `c3-dr-capture.timer` (daily 02:20 IST, up to 10 min random delay, persistent), `/usr/local/sbin/c3-dr-capture`. The first run on 2026-11-21 21:00 built a 20 MB bundle in `/root/dr-staging` and pushes it, the Glance and amphora images (about 3.6 GB, once) and `/share` to `backup:/backup/c3-dr/`. This closes the gap "no capture bundle, c3 cannot be rebuilt".
- **Rehearsal of `scripts/s3-temp-store.sh`** on the backup host (start, status, compare, `stop --remove`): the temporary RustFS came up from the newest snapshot with health 200 and held exactly the states the live store holds (5 state files, same serials and lineages); the live store was untouched; the container and its copy were removed afterwards. `handback` was not exercised (it needs a rebuilt VM).
- Finance database backups were already off c3: the hourly and daily CronJobs write to the repo host (`192.168.2.3:/exports/finance-qa/backups/finance`); the newest hourly dump was 30 minutes old. No extra dump was added.
- Observed: the state store still contains a leftover key `openstack/dr/nodes/terraform.tfstate` (1 resource, from before the DR VM moved into the prod stack on 2026-11-20); harmless, to be cleaned up.

## 2026-11-21: first scoped `--apply` test of `c3-rebuild-all.sh`, on a blank Debian 13 VM

- **By hand on c3 (not in Terraform):** Glance image `debian13-cloud` (the official `debian-13-genericcloud-amd64.qcow2`, 329 MB, from cdimage.debian.org, SHA512 checked); test VM `scripttest` (flavor `m1.medium-20g`, floating IP 192.168.2.134, `purpose=c3-rebuild-script-test`); downloaded file in `/root/dl-debian13` on c3. The VM and its floating IP are deleted when the test is over.
- **Finding:** the lab's existing Glance image `debian13` does not boot on Nova (a hand-made 2 GB image with one MBR partition; it stops in GRUB). No VM uses it. Use `debian13-cloud` for Debian 13 VMs.
- **Script fixes:** a job that never ran is reported as "never run", not "last ran 29921204 min ago"; `--apply` installs missing jq, rsync and git (`apt-get update` first). Results in `docs/c3-rebuild-all.md` "Test status".

## 2026-11-21: `c3-rebuild-all.sh` follows the current lab

- Flavors `k8s.controller` and `m1.small-2g-20g` added to the expected list; new stage `dr-replica` (the `finance` VM on the Patroni database); `verify` checks every VM named in `environments/{prod,cka}/nodes.yaml` instead of counting; a Terraform folder initialised for the old state-store address is DRIFT with `init -reconfigure`, not FAIL. Dry run on the live c3: ok=128, no FAIL. `docs/c3-rebuild-all.md` ("Brought up to date").
- The first dry run found a stray `finance-db-1` container (and an empty `/data/finance/pgdata`) on `finance`; removed again. Cause not proven.

## 2026-11-15: memory squeeze: database pair to 2 GB, QA `c1` to 4 GB

- QA `w2` failed with `NoValidHost`: Nova's memory limit (about 95,650 MB) was 94,208 MB used. See "Capacity update" in `docs/ARCHITECTURE.md`.
- **By hand (not in Terraform):** flavor `m1.small-2g-20g` (id c74918c8-c1b7-4a24-b587-0f2bc6ca7aaa, 2 vCPU, 2048 MB, 20 GB, public) created on c3. Flavors are not managed by Terraform.
- `environments/qa`: `c1` replaced (it was empty) as `m1.small` 4 GB instead of `m1.medium` 8 GB. A resize failed first ("No valid host found for resize": the resize needs old and new size free together).
- `environments/prod`: `db1-prod` then `db2-prod` resized in place to `m1.small-2g-20g`, one at a time: `db1` (standby) first, then `patronictl switchover` to `db1`, then `db2`. No failover outage beyond the switchover; Patroni healthy afterwards (leader `db1`, `db2` sync standby, lag 0, timeline 36); `terraform plan` in prod: no changes. Memory allocated 94,208 to 86,016 MB.

## 2026-11-15: recovery when the state store is lost with the cloud

- New `scripts/s3-temp-store.sh` (`status`, `start`, `handback`, `stop`): a temporary RustFS on the backup host from a copy of the newest snapshot, reached by an `/etc/hosts` line for `s3-prod.rdulinux.com`, so Terraform can recreate the `s3-prod` VM that serves its own state; `handback` restores the temporary store's data into the new VM and compares the states. Runbook: `docs/c3-rebuild.md` "When the state store is gone too".
- `c3-rebuild-all.sh`: the `backup-host` stage checks the recovery kit; the terraform stages warn when the hosts override is active.
- **Fix:** `s3-vm-restore.sh` and `install-s3-openwrt-backup.sh` defaulted to the host `s3`, which no longer resolves; they now use `backup`. Not rehearsed end to end yet.

## 2026-11-15: `c3-rebuild-all.sh` validates its arguments and needs a mode

- Run with no arguments from the Mac it created its log directory first and then failed with "cannot create /var/log/c3-rebuild". It now validates the command line and the machine **before** anything is created:
  a mode is required (`--dry-run` or `--apply`; with no arguments it only prints the usage), an option missing its value, an unknown option, a bad stage name, a missing directory or device, and conflicting options each stop it with exit code 2 and one line saying why,
  and it refuses to run anywhere but a Linux host as root ("run it on c3"). `--list` and `--help` still work anywhere. This replaces the old "dry run by default"; nothing runs the script on a schedule, so nothing else is affected.

## 2026-11-15: the `s3` host is `backup` again (`backup.rdulinux.com`)

- With the state store on the `s3-prod` VM and the old RustFS container stopped, the machine at 192.168.2.4 is only the backup machine again, so it has its old name back.
  Its hostname and `/etc/hosts` line are `backup` / `backup.rdulinux.com`; `infra/infra.yaml` has a `backup` DNS record (with the reverse record) and no `s3` record any more.
  **`terraform apply` in `infra/`** creates `backup` and removes `s3`; the ssh alias `s3` was removed from the Mac's `~/.ssh/config` the same day.
- Scripts and docs that named the host now say `backup` (`ssh backup`, `backup:/backup/...`). `c3-rebuild-all.sh`'s `s3` stage is now `backup-host`; `--only s3`, `--from s3` and `--skip s3` still work.
  Nothing else changed: the Terraform backends and the state pull from c3 use addresses, and nothing mounts the NFS export by name. The script file names that contain `s3` (`s3-tfstate-backup.sh` and so on)
  are unchanged, because they name the S3 API snapshots, not the host.

## 2026-11-15 — the Terraform state store gets a VM on c3 (`s3-prod`), switched the same day
- New role `objstore` (`modules/node`, `cloud-init/objstore.yaml.tftpl`) and node `s3-prod` in `environments/prod/nodes.yaml`: RustFS 1.0.2, a verified copy of the state store of the desktop `s3` host (4 objects, 438 versions, identical). Terraform and the state snapshots use the VM since the switch (`docs/s3-state-store.md`, "Switched"); the old host's container stays, unused, for a week as the rollback.
- Hourly whole-store pull to the backup box (`scripts/rustfs-vm-pull.sh`, installer, `rustfs-vm-pull.timer`), `scripts/s3-vm-restore.sh` (rehearsed with a real restore), `scripts/s3-vm-migrate.sh` (compare / final re-sync), rebuild kit and pre-migration copy on the backup box.
- `scripts/env-vms.py` skips role `objstore` (a prod stop had taken the VM down). `scripts/s3-tfstate-backup.sh` can read its endpoint and keys from `/etc/tfstate-backup.env`.
- Applied with `-target`: a full `plan` of `environments/prod` would have powered on all 10 stopped prod VMs.

## 2026-11-06: `s3` (192.168.2.4) after the motherboard swap, Terraform backend refused

- `terraform plan` failed with `connection refused` on `http://192.168.2.4:9000`. Cause: after the reboot the `rustfs` container (`/opt/rustfs`, compose) was running and healthy inside, but Docker had **not published its ports** (empty NAT `DOCKER` chain, no listener on 192.168.2.4:9000 or :80), probably because the container started before the network/firewall rules were ready (ports are bound to `192.168.2.4`).
- Fix, done by the owner on `s3`: `cd /opt/rustfs && docker compose up -d --force-recreate` (state is on the bind mount `/opt/rustfs/data`, untouched). Terraform works again.
- If it recurs after a reboot: same command. Possible hardening (not done): order Docker after `network-online.target`.
- Not in Terraform: nothing changed in code.

---

## 2026-10-20 (later): automatic database failover (Patroni)

### Breaking changes
| Gone / changed | Now |
|---|---|
| Manual database failover (`pg_promote`, `db-replica-setup.sh` by hand) | **do not use on db1/db2**; Patroni owns PostgreSQL. Use `patronictl switchover` / `failover` / `reinit` (`docs/db-ha-patroni.md`). `postgresql@16-main` is masked on both |
| `DATABASE_URL` with one host | two hosts, `target_session_attrs=read-write`; the app finds the writable one |
| `db.rdulinux.com` followed the primary | still points at the original primary, **not updated on failover**; nothing uses it |
| 17 VMs | **18**: new `db-witness` (m1.tiny, 10.0.1.120 / 192.168.2.104). Memory headroom on `c3` is now ~1.1 GB |

### What was built
- Patroni 3.2.2 on `db1`/`db2` (adopted the existing data, about 2 s of failed writes), etcd 3.4 with three members (`db1`, `db2`, `db-witness`), nftables guard for etcd/Patroni ports, ntfy message on every role change.
- App (finance repo, `sha-aa0101f`): per-host connect timeout and `FailoverPool`, query timeout, scheduler leader watchdog, `pg_dump` connect timeout.
- Monitor (`db-replication-monitor`) also checks Patroni on each node, the cluster view and the witness.
- **Drills, all passed on live prod:** planned switchover 14-16 s; process kill ~5 s; primary VM power-off ~40 s (app self-recovered, no data loss); network partition (no split brain, ~12 s failed writes); witness loss (no effect). The first VM-crash drill found the asyncpg shared-timeout problem, fixed and repeated.

### Everything on the database VMs now comes from Terraform (cloud-init); a replaced node needs nothing by hand
- New `cloud-init/db-ha.yaml.tftpl` + `files/db-ha-node.sh`: etcd (joins a running cluster or forms one), nftables guard, Patroni config incl. `pg_hba`, patronictl config, ntfy callback. `ip:` is now required in `nodes.yaml` for database/witness nodes (same addresses as today). Passwords are Terraform variables from the git-ignored `environments/prod/secrets.auto.tfvars` (`scripts/db-ha-secrets.sh`). Existing VMs untouched (plan: no changes).
- **Found while testing a `db-witness` replace and fixed on `c3` (by hand, in OpenStack, not Terraform):** Nova could not release a Terraform-owned port when deleting a server, because Neutron refused the update for the user `neutron`. Granted it the `service` role (`openstack role add --user neutron --project service service`) and restarted `nova-compute`. Details and proof: `docs/port-unbind-fix.md`.
- **Proven:** `db-witness` and then `db2` were each replaced with one `terraform apply -replace` and joined/streamed by themselves in about 2 minutes (details in `docs/db-ha-patroni.md`).
- **Proven on the primary too:** switchover to `db2` (`patronictl switchover`), then `db1` was replaced; it needed one plain `terraform apply` because its old Nova-made port had been deleted with the VM (`docs/port-unbind-fix.md`), then rebuilt itself and streams from `db2`. **`db2` is now the primary and `db1` the replica**; roles can stay that way (names do not matter, the app finds the writable host).
- **OpenStack actions taken during this work (all reverted):** QA VMs `learn`, `w2` and `w3` were stopped for a scratch rehearsal and started again; the three scratch VMs `dbt1`, `dbt2`, `dbt-witness` (and their ports) failed with NoValidHost (stopped VMs keep their memory reserved) and were deleted; a test VM `porttest` and its port were created and deleted to prove the port fix; the stale port of the replaced witness had its `device_id` cleared by hand once; the VMs `db-witness` and `db2` were replaced through Terraform (new VMs, same addresses, same names).

### Capacity and cleanup done the same day (OpenStack, by hand)
- `ram_allocation_ratio` 1.1 -> 1.2 on `c3` (nova.conf + nova-compute restart); see `docs/port-unbind-fix.md`.
- `w4` and `w5` retired: VMs removed through Terraform, then their load balancer pool members and Kubernetes nodes deleted. **Prod now has 3 workers, no spare node**: draining one blocks until it is back (`docs/k8s-operations.md`). VM count 16.
- The whole database group was rebuilt from nothing on three scratch VMs (deleted afterwards); it found and fixed a startup race in `db-ha-node.sh`.

### CKA practice cluster (built and verified)
- New `environments/cka` (1 controller + 3 workers, m1.small, `cka.rdulinux.com`) and the zone `cka.rdulinux.com.` in `infra/infra.yaml`. Build, use and teardown: `docs/cka-cluster.md`. Apply `infra` first (DNS zone), then `environments/cka`.

### Host reboot test 5: all VMs stopped, force reboot, manual start (`docs/c3-reboot.md`)
- `c3` back in 31 s after `systemctl reboot --force --force`; everything recovered (front doors 200, 12/12 pods, Patroni 1 Leader + 1 Replica, etcd 3/3, same amphorae). Found: VMs started right after boot can stick in `powering-on` (new `scripts/c3-restart-stuck-vms.py`; wait a minute after `nova-compute` is up); `openstack server reboot --hard` fails because Cinder is disabled (use stop/start); the `runner` guest hit a kernel oops once (cause unknown, did not recur).
- Capacity/Cinder note: Cinder has been disabled since August 2026; nothing here uses volumes.

### Host reboot test 6: automatic VM start after a hard reset with every VM running, passed; why a plain reboot hangs
- All 19 VMs started by themselves after the reset, both front doors 200 about 4 minutes after `c3` answered ssh, no load balancer failovers, no stuck VM (`docs/c3-reboot.md` Test 6; an earlier wording that called it a clean plain reboot was wrong, the shutdown had hung and the host was reset by hand).
- **Why `systemctl reboot` hangs:** `ovn-controller` and the other network services stopped before `libvirt-guests` shut the guests down, so the prod workers (`w1` to `w3`) lost their network and sat for the full 300 s shutdown timeout. Added the drop-in `/etc/systemd/system/libvirt-guests.service.d/20-order-after-ovn.conf` on `c3` (by hand, untested). **Standing rule: restart `c3` with a force reboot** until a plain reboot has been seen to complete.

### 2026-10-22: prod database VMs, witness and runner renamed in place (`db1-prod`, `db2-prod`, `dbw1-prod`, `ci1-prod`)
- Hostname, `/etc/hosts` and the OpenStack server name only (`scripts/vm-rename-in-place.sh`), nothing restarted: after each rename Patroni stayed `db1` Leader + `db2` Sync Standby, etcd 3 of 3, the front door 200; the GitHub runner `finance-runner` stayed online and the monitor kept running. **Internal names did not change**: Patroni and etcd members are still `db1`, `db2`, `dbw1` (they are fixed in `/etc/patroni/config.yml` and `/etc/default/etcd`). To keep that true when a database VM is rebuilt, `nodes.yaml` has `member: db1` for the VM `db1-prod`, `environments/prod/main.tf` builds the group's member list from `member`, and `cloud-init/files/db-ha-node.sh` now finds its own member name **by its address** instead of by hostname. The runner is `ci1-prod` (role `runner`). `nodes.yaml` keys, `moved.tf`; **`terraform plan` must again replace no VM**. Mac: ssh aliases `db1`, `db2`, `runner`/`ci1` pinned to the floating IPs (`*-prod` patterns work through DNS after the apply). Docs/scripts say `ssh ci1`.

### 2026-11-15 (later): `scripts/c3-rebuild-all.sh` (one script for all of c3, dry run by default) and the audit of c3
- New **`scripts/c3-rebuild-all.sh`**: stages preflight, layout, platform, tuning, tf-infra, octavia, api-lbs, tf-prod, tf-cka, app-lbs, apps, s3, router, backups, verify. Dry run by default (reads the live state, compares it with the target, prints OK / DRIFT / WARN / SKIP / WOULD); `--apply` does it (asks for `rebuild`, stops at the first FAIL); every line is logged with the time to the screen and to `/var/log/c3-rebuild/` (+ a per-check `.summary.tsv` and the Terraform plan resource lines). It wraps `c3-dr-install.sh`, `c3-dr-post.sh`, Terraform and `k8s/bootstrap.sh` and adds every setting, flavor, timer and layout change made since the kit was written. Guards: the installer never runs over an existing OpenStack, nothing partitions a disk. Runbook and audit: `docs/c3-rebuild-all.md`; the first dry run on the live c3 (100 OK, 4 DRIFT, 9 WARN, 0 FAIL): `docs/logs/c3-rebuild-all-dry-run-2026-11-15.log`. **`--apply` has not been run anywhere.**
- Audit findings: **no c3 capture bundle exists and the capture timer is not installed** (c3 cannot be rebuilt today); a **bug in the DR kit** (`c3-dr-post.sh` and the installer read the admin credentials from `.bashrc` instead of `/etc/keystonerc`) was **fixed**; the installer's `chrony` was replaced by `systemd-timesyncd` (what the live host uses); a stale Neutron agent record for the old hostname `c3`; a GNOME desktop on c3; Terraform on c3 runs from a plain, old copy (its plan shows the 14 powered-off VMs as `power_state shutoff -> active`). The dry runs wrote only their own logs on c3 (`/var/log/c3-rebuild`) and a copy of the script and the two fixed kit scripts into `/nfsshare/c3/ubuntu/openstack/scripts`.
- Corrected the same day: the script's "plain copy without git metadata" warning was wrong (the checkout's repository root on c3 is `/nfsshare/c3`, a parent of `ubuntu/openstack`); it now uses `git rev-parse` and reports whether the checkout is current (fetches, counts commits behind) and has uncommitted changes.
- Not in Terraform: the script and its logs.

### 2026-11-15: `scripts/env-vms.py` - stop and start every VM of one environment in a safe order
- **`--lbs` (added the same day):** also stops/starts the environment's load-balancer VMs (the Octavia amphorae): the health manager is stopped on c3 first, the amphorae go last and come back first, the health manager is started again 90 s after them. Arguments are `<env> <command>` (the old order still works), and every stop is also marked in Nova (`maint_stopped`) so `start` works from any machine.
- For maintenance windows: `scripts/env-vms.py <prod|cka|qa> stop|start|status` from the Mac (OpenStack through `ssh c3`, no Terraform). VMs are found by their Nova metadata `env=<env>`; stop order runner, workers, control planes, databases (Patroni standby first, leader last), witness; start is the reverse, waits for a Patroni leader and the API server, then every node Ready, clears the leftover Error pod records and prints the checks. The list of what was stopped is kept in `~/.cache/c3-env-vms/<env>.json`. Load balancers and amphorae are never touched. Runbook: `docs/env-vms-maintenance.md`. Verified with status and dry runs on prod and cka and a live `start cka --all` (4 of 4 nodes Ready); a live stop and the prod path were not yet exercised.

### 2026-11-07 (later): old Terraform-state keys `infra/` and `nodes/` removed from the RustFS bucket
- The bucket had three leftover top-level prefixes from before the states were moved to the `openstack/...` keys on 17 October (`infra/`, `nodes/`, `v2/`): deleted objects whose old versions remained because versioning is on. At the owner's request the two small ones, **`infra/` (33 entries) and `nodes/` (70 entries), were deleted through the S3 API** with `scripts/s3-purge-state-prefix.py` (not with `rm`: the data directory is RustFS's internal format). A copy of their state versions was kept first: `/backup/legacy-state-export/infra-20261107-123025.tgz` and `nodes-20261107-123108.tgz` on s3 (5 state versions, 15 KB). **The live states were verified unchanged** (`openstack/infra` 16 versions, readable; `openstack/cka`, `prod`, `qa` untouched), the hourly backup ran and reported `unchanged (4 states)`, RustFS health 200. **`v2/` was left at first and removed the same day at the owner's request** (295 entries; it was the first history of the prod, qa and infra states on 17 October, built up from serial 1 over about half an hour; the live `openstack/...` states start from the same resources at 16:59 that day with a fresh lineage, so nothing is missing): safety copy `/backup/legacy-state-export/v2-20261107-123439.tgz` (78 state versions, 279 KB). The bucket now holds only `openstack/`. Not in Terraform. Also confirmed: c3's `latest` link in `/root/backups/terraform-state` now resolves after the pull.

### 2026-11-07: `latest` in the Terraform-state backups was a broken link on c3 (fixed)
- `/backup/terraform-state/latest` on s3 was an absolute link (`/backup/terraform-state/<snapshot>`); c3's hourly pull (`rsync -a`) copies links as written, and c3 has no `/backup/terraform-state`, so `latest` dangled on c3 (the snapshot folders were fine). `scripts/s3-tfstate-backup.sh` now writes a **relative** link (`ln -sfn <snapshot>`), installed on s3 as `/usr/local/sbin/tfstate-backup`; today's link was re-pointed by hand and c3's copy follows at its next pull. Also seen: s3 rebooted three times on 6/7 November (22:41, 09:52, 11:15); the first backup run after the 22:41 boot failed once because RustFS was not up yet (the next run was fine). Not in Terraform: the script on s3.

### 2026-10-24: cka cluster switched from containerd to Docker (cri-dockerd); cka kubelets enabled
- **Container runtime of the cka cluster is now Docker Engine** (`docker.io` 29.1.3) through `cri-dockerd` 0.4.9 (the kubelet no longer has Docker support built in), on all four nodes, one node at a time with the new `scripts/k8s-runtime-docker.sh` (workers drained and uncordoned; control plane `c1` after an etcd snapshot, the API away about a minute). Old containerd images and sandboxes removed; `kubectl get nodes -o wide` shows `docker://29.1.3`; a test pod pulled an image, ran and resolved DNS; 0 non-running pods. Prod and qa stay on containerd; the Terraform templates were not changed, so a rebuilt cka node starts on containerd. Details, go-back steps and the exam note: `docs/k8s-docker-runtime.md`.
- Found and fixed on the cka nodes: the **kubelet service was `disabled`** (the cluster did not come back after the VMs were stopped and started; now `enabled`), and the **kubelet package was half-configured** (`hU`; the automatic security updates stopped on a conffile prompt for `/etc/default/kubelet`, which broke every `apt install`): `dpkg --configure --force-confold`, file unchanged. Prod nodes are clean.
- Not in Terraform: Docker, cri-dockerd, the kubelet flag and the enabled kubelet on the four cka nodes.
- Later the same day: the cka control plane **`c1` renamed to `c1-cka` in place** (new kubelet certificate, kubelet restarted under the new name while etcd and the API kept running; `scripts/k8s-rename-single-cp.sh`, details and rollback in `docs/k8s-docker-runtime.md`). Verified: 4 of 4 Ready, `calico-node` and `kube-proxy` on every node, CoreDNS 3 of 3, etcd healthy, 0 non-running pods. The cka workers got the `worker` role label and the cka join publisher the new version. Earlier entries saying cka keeps the node name `c1` are out of date. The etcd member is still named `c1`. Not in Terraform: node objects and the kubelet certificate.

### 2026-10-22 (night, final): c3 hung with all cores online; core 4 offline for good until the CPU is replaced
- Kernel 6.12.113 booted (stop VMs, reboot, verify): oops on CPU 8 at 27 s with all cores online. With the core offline the load test was clean. Owner then ran all 32 threads with the VMs and **c3 hung after about two minutes** (hard reset). Core 4 (CPUs 8 and 9) offline again via `c3-offline-cpus.service` (**enabled**), 17 VMs restarted with `c3-vms-start.sh`, everything verified (details and evidence in `docs/c3-hardware-instability.md`, "Update 2026-10-22 night"). BIOS Wi-Fi disabled by the owner. **Action: Intel RMA for the i9-14900K.**
- Not in Terraform: the unit, the BIOS settings, the kernel package.

### 2026-10-22 (late night, later): kernel 6.12.113 installed on c3 (not yet running)
- Owner's decision: `apt-get install --only-upgrade linux-image-amd64` on c3 (Debian security): new package `linux-image-6.12.113+deb13-amd64` and the meta package at 6.12.113-1; nothing else upgraded (300 other packages left alone). GRUB regenerated; the default entry is the new kernel; **6.12.95 (the running one) and 6.12.94 stay installed as fallback** (GRUB menu > Advanced options). It takes effect at the next reboot: stop the VMs first (`scripts/c3-vms-stop.sh`), reboot, check `uname -r` = `6.12.113+deb13-amd64`, the `/var/lib/nova` mount, `cat /sys/devices/system/cpu/offline`, kernel log, then `scripts/c3-vms-start.sh`. Done while the hardware fault (docs/c3-hardware-instability.md) is under observation: if oopses change or stop after this kernel, note it there, since two things changed (BIOS and kernel).
- Kernel policy (owner): **always keep N and N-1** for rollback. After this install c3 has 6.12.113 (N) and 6.12.95 (N-1, running); the older 6.12.94 was purged at the owner's request. On every future kernel update purge only versions older than N-1.
- Not in Terraform: the kernel package on c3.

### 2026-10-22 (late night): BIOS 7E25vAC flashed; c3 running with all 32 threads (watch the kernel log)
- Owner flashed MSI BIOS **7E25vAC (`A.C0`)**; CPU microcode `0x133` -> `0x137`. The first boot after the flash still oopsed within 20 s (CPU 8 and its sibling CPU 9); with the core offline the load test was clean; after the owner re-set the BIOS options and rebooted with all cores online the lab ran 14+ minutes without a kernel event with the 17 VMs up. **Not proof of a fix.** Watch rule, commands and the RMA fallback: `docs/c3-hardware-instability.md` (section "Update 2026-10-22 evening"). `c3-offline-cpus.service` is installed but **disabled** now; `systemctl enable --now c3-offline-cpus` offlines core 4 at once.
- Leftover `Error` pod records from the shutdowns deleted. cka still off.
- Not in Terraform: the BIOS and the unit state.

### 2026-10-22 (night, last of all): c3 reboot test; kernel oops on a CPU core (workaround active); VMs do not auto-start after a clean reboot
- Reboot test of c3 (owner ran `systemctl reboot`): the new `/var/lib/nova` partition mounted before libvirt/nova (**good**), but all 17 VMs stayed `SHUTOFF` (Nova records the guests' clean shutdown as stopped, so `resume_guests_state_on_host_boot` does not restart them) and c3 then logged **two kernel oopses and two segfaults on CPU 8** within two minutes (i9-14900K, microcode 0x133). Workaround: CPUs 8 and 9 (core 4) taken **offline** by hand (not persistent: lost at the next reboot), 145 clean `openstack` calls, then the 17 VMs were started with the new `scripts/c3-vms-start.sh`; everything verified healthy (front doors 200, Patroni, etcd, 6/6 nodes, load balancers ONLINE). Details, hardware and the owner's to-do list (memtest86+, BIOS update and Intel default settings, RMA): `docs/c3-hardware-instability.md`.
- `scripts/c3-vms-stop.sh` and `scripts/c3-vms-start.sh` (ordered stop/start of all VMs with the Octavia health manager handled); both fixed to read nothing from stdin.
- Later the same night: `c3-offline-cpus.service` installed and enabled on c3 so CPUs 8 and 9 stay offline across reboots (not yet seen at a real boot; check `cat /sys/devices/system/cpu/offline` after the next reboot). Not in Terraform: that unit and the offline cores.

### 2026-10-22 (night, last): c3 `/root` tidied
- Removed the disk-move leftovers, three empty mount directories in `/root/amphora-fix` and the two superseded amphora files `amphora-fixed.qcow2` and `amphora-orig.qcow2` (same bytes still in Glance as `c537e966` and `90ce7754`, untagged; `amphora-fixed2.qcow2` = the live image `3f82fe7b`, tag Amphora, kept). Later the same night also removed from `/root` on c3: the older copies of `octavia-argo-lb-ha.sh` and `octavia-k8s-api-lb.sh` (the repo has the current ones), the superseded `nova.conf.bak-20261020-ram/-ratios/-ratio17`, the August router files (`openwrt-config.tar.gz`, `openwrt-clean.tar.gz`, `firewall`; replaced by the daily s3 backups, `docs/openwrt-router.md`) and the 103 KB console log of the w1-prod shutdown test (findings are in `docs/c3-reboot.md`). The live amphora image file `amphora-fixed2.qcow2` was moved by the owner to `/nfsshare/qcow2/` (the `repo` host's NFS share, so a copy that is not on c3); `c3-dr-capture.sh` now mirrors `*.qcow2` from both `/root/amphora-fix` and `/nfsshare/qcow2`. Afterwards, at the owner's request, also deleted the last three config backups (`nova.conf.bak-20261022-ratio12`, `nova.conf.bak-20261022-resize`, `octavia.conf.bak-20261020-heartbeat`): **older entries that name these files as rollback points no longer have them**; the values are in the entries themselves (ram_allocation_ratio 1.7 before 1.2; heartbeat_timeout was the default before 300). Was kept: `work` (Octavia work dir), `backups`, `amphora-fix`, `octavia.conf.bak-20261020-heartbeat`, `nova.conf.bak-20261022-resize` and `-ratio12`.

### 2026-10-22 (night, last): VM disk space on c3 moved to its own partition (done)
- **Done:** new partition `p4` (550 GB, made by the owner) mounted at `/var/lib/nova`; the script's `prepare` copied the data live, the cutover was done by hand; all 17 VMs back ACTIVE, front doors 200, Patroni (`db2` Leader), etcd 3/3 and 6 of 6 nodes healthy, Placement disk total 136 -> 540 GB (capacity 340 -> 1,350 GB). The old copy `/var/lib/nova.old` (65 GB) is still on `/` until `finish`. Next: grow the cka VMs and the witness to 20 GB, consider `disk_allocation_ratio` 1.0 (`docs/c3-disk-expansion.md`).
- Background: found that the NVMe disk has about 760 GB unpartitioned (root partition 140 GB, 71 % full). Approved: a new partition for `/var/lib/nova/instances`. `scripts/c3-nova-disk-move.sh` (phases status, prepare, cutover, finish) and `docs/c3-disk-expansion.md` written and syntax-checked; **nothing was run or changed on c3**. Needs a maintenance window.

### 2026-10-22 (night, later): rest of prod resized in place to 20 GB root disks
- New flavors on c3 (`openstack flavor create`): **`m1.small-20g`** (2 vCPU, 4 GB, 20 GB), **`m1.medium-20g`** (4 vCPU, 8 GB, 20 GB), next to **`k8s.worker`** (same as `m1.small-20g`, created for the workers). Resized in place, one VM at a time (`openstack server resize --flavor ...`, check, `resize confirm`; about 70 s each, disk 20 GB, same RAM and CPUs): control planes **`c3-prod`, `c2-prod` (m1.small-20g), `c1-prod` (m1.medium-20g)** with etcd 3 of 3 and 6 of 6 nodes Ready after each (drained first); the runner **`ci1-prod`** (m1.medium-20g) while CI was idle, `finance-runner` back online; the databases: **`db2-prod`** (the standby) first, then a planned **`patronictl switchover --candidate db2 --force`**, then **`db1-prod`**. Front door 200 throughout (a few seconds of paused writes at most), Patroni at the end: **`db2` Leader, `db1` Sync Standby, lag 0**. **The leader is now `db2`** (it was `db1`; either is fine, the app lists both). `nodes.yaml` updated, so Terraform sees no flavor difference (`terraform plan` in prod: check).
- Left at 10 GB on purpose: the four cka VMs and the witness `dbw1-prod`. Reason: c3's Placement disk capacity is 340 GB (136 GB x ratio 2.5), 240 used before this and about 300 now; the host's real disk is 71 % full (39 GB free). `docs/pending.md`.
- Not in Terraform: the three flavors.

### 2026-10-22 (night): worker role shown by `kubectl get nodes`; CI browser-journeys evicted for disk
- `ROLES` was `<none>` for workers (kubeadm only labels control planes, and a kubelet may not label itself `node-role.kubernetes.io/*`). `cloud-init/files/k8s-publish-join.sh` (runs hourly on every control plane) now labels every node without the control-plane label as `worker`; `k8s-rejoin-node.sh` labels at once. Applied: the 3 prod workers labelled and the new publisher copied to the 3 prod control planes (by hand, cloud-init covers new ones). **cka: the publisher on its `c1` is still the old one** (cluster stopped); copy it when cka is started, or label by hand.
- **CI run 39731638339 (`Restart QA Pods` > Browser journeys) fails: the Playwright pod is evicted** ("node low on ephemeral-storage"): the workers have 10 GB root disks (flavor `m1.small`), the Playwright image is about 3 GB and w2-prod had 1.9 GB free (threshold 1.5 GB). Pruned unused images on the 3 workers (free: 3.8 / 5.0 / 5.2 GB); the re-run still failed because the image plus the pod's scratch space again crossed the threshold. **Fixed the same night:** new flavor `k8s.worker` (2 vCPU, 4 GB, **20 GB** disk; created on c3 with `openstack flavor create`), the three prod workers resized **in place** one at a time (cordon, drain, `openstack server resize --flavor k8s.worker`, check, `resize confirm`, uncordon; about 70 s each, disk 20 GB with 12 to 15 GB free, 6 of 6 nodes Ready, finance door 200, Argo Synced/Healthy after each), `nodes.yaml` now says `k8s.worker` so Terraform shows no difference. The failed CI run was re-run and **passed**. Disk budget: Placement `DISK_GB` capacity 340 (136 x ratio 2.5), 240 used, so growing all other VMs by 10 GB (+110) does not fit; plan for the rest in `docs/pending.md`. A failed `resize` shows as `RESIZE` for a minute: wait for `VERIFY_RESIZE` before touching the node.

### 2026-10-22 (night): OpenWrt router checked and tidied; backup and restore scripts
- Checked read-only (ASUS RT-AX53U, OpenWrt 25.12.5, up 7 days): interfaces, routes, firewall, DNS and DHCP fine. Changed on the router (all backed up first): **DHCP pool `.25-.123` -> `.25-.59`** (it contained lab addresses `.61`, `.75`, `.113` and the OpenStack floating IPs; the router had a lease and an ARP entry for `.75` on the s3 host's MAC); **timezone GMT -> IST**; **`rebind_domain rdulinux.com`** (dnsmasq discarded every `*.rdulinux.com` answer as a DNS-rebind attack when asked directly; clients use `192.168.2.2` so nobody noticed). wan-to-lan forwarding stays on on purpose.
- New `scripts/openwrt-backup.sh` (archive + `uci export` to `s3:/backup/openwrt/`, checksum-verified, newest 30 kept) and `scripts/openwrt-restore.sh` (safety backup, `sysupgrade -r`, reboot, verify); `docs/openwrt-router.md`. Restore script not yet run (reboots the gateway).
- **Daily router backup on s3** (`openwrt-backup.timer`, 03:15, only when something changed; key `/root/.ssh/openwrt_backup` on s3 added to the router's authorized keys): `scripts/s3-openwrt-backup.sh`, `scripts/install-s3-openwrt-backup.sh`. First run stored `openwrt-20261022-121013-daily`; a second run said "unchanged".
- Not in Terraform: the router settings (documented in `docs/openwrt-router.md`, recoverable from the s3 archives).

### 2026-10-22 (evening): pods could not resolve outside names (Argo CD could not reach GitHub) — fixed; app-layer bootstrap script
- **Found after the prod node re-join:** Argo CD showed `Unknown` (repo-server could not look up github.com) and its repo-server crash-looped on its liveness probe. Cause: CoreDNS forwards to the node's `/etc/resolv.conf` (our DNS server `192.168.2.2`, set with `--resolv-conf` on 2026-10-21), and the **pod network `192.168.0.0/16` contains `192.168.2.2`**, so Calico does not masquerade pod traffic to it; the query left the VM with a pod source address and OpenStack dropped it. CoreDNS pods started before the re-join still had the old resolver, which is why it only showed now. cka had the same timeouts in its CoreDNS log.
- **Fix:** every node masquerades `192.168.0.0/16 -> 192.168.2.2` (systemd unit `pod-dns-masq.service`: `iptables -t nat -I POSTROUTING 1 -s 192.168.0.0/16 -d 192.168.2.2 -j MASQUERADE`, idempotent). Installed by hand on the 6 prod and 4 cka nodes, and in `cloud-init/k8s-common.yaml.tftpl` for new nodes (user_data only; check `terraform plan` shows no VM replaced). After it: CoreDNS logs clean, `finance-qa` Synced/Healthy, repo-server restarted once (pod deleted).
- New **`k8s/bootstrap.sh`** in the finance repo (app layer on an empty cluster: namespaces, secrets, Argo CD v3.5.1, Application, checks; `--check` is read-only). `docs/c3-rebuild.md` step 2 now points to it; removed from `docs/pending.md`.
- cka: the workers were already `w1-cka`..`w3-cka`; `c1` stays (single control plane).
- Not in Terraform: the unit on the 10 existing nodes.

### 2026-10-22 (later): prod Kubernetes node names changed to `c1-prod` ... `w3-prod` by re-joining each node
- A node cannot be renamed, so each left and came back, one at a time, with the new `scripts/k8s-rejoin-node.sh prod <node>`: workers `w3 w2 w1` (cordon, drain, delete node, `kubeadm reset`, join), then control planes `c3 c2 c1` (drain, etcd member removed while the other two kept the majority, node deleted, reset, `kubeadm join --control-plane`). The VM, address and disk stay. After every node: all nodes Ready, finance door 200, no pod outside Running/Completed, Argo CD Synced/Healthy. End state: 6 nodes Ready, etcd 3 of 3, `/livez` ok.
- Problems found on the way and fixed in the scripts: `k8s-retire-node.sh` recognised a control plane by the *value* of the `control-plane` label, which is empty, so it treated c3 as a worker and left its etcd member behind (the join then stopped at `check-etcd`); fixed by testing for the label key. Removed the stale member by hand, re-joined c3. Both scripts also now accept a node name that already carries `-<env>` (c2-prod). While c1 left etcd (2 members) one API call timed out for a few seconds; the retry worked.
- Not in Terraform: node objects and etcd members only. cka keeps `c1`, `w1`.. (single control plane).

### 2026-10-22: prod Kubernetes nodes renamed in place to `c1-prod` ... `w3-prod`
- Same method as cka, no VM rebuilt, the finance app answered 200 and 12 of 12 pods stayed Running throughout: for each node in turn (`w3 w2 w1 c3 c2 c1`) `scripts/k8s-rename-node-vm.sh prod <node> <node>-prod` pinned the kubelet to its old Kubernetes node name (`--hostname-override`, proven in the kubelet's command line before the hostname changed), set the hostname and `/etc/hosts`, renamed the OpenStack server; after each node the node, the API (`/livez` through `api.prod`), the system pods and both front doors were checked. Kubernetes node names were changed afterwards by re-joining (entry above). `db1`, `db2`, `dbw1` and `runner` are unique across environments and keep their names. `environments/prod`: `nodes.yaml` keys `c1-prod`..`w3-prod`, `moved.tf`, DNS domain `rdulinux.com`; **`terraform plan` first, it must replace no VM (only DNS `A` records), then apply**. Docs and scripts that used `c1.prod`/`w1.prod` now say `c1-prod`/`w1-prod`; ssh pattern `*-prod`.

### 2026-10-22: new VM naming `<role><n>-<env>` (cka done, renamed in place); RAM ratio back to 1.2
- VMs now carry their environment: `c1-cka`, `w1-cka`, (prod: `c1-prod`, `w1-prod` later). Done for **cka without rebuilding**: `scripts/k8s-rename-node-vm.sh cka <node> <node>-cka` per node (kubelet pinned to its old Kubernetes node name with `--hostname-override`, hostname and `/etc/hosts`, OpenStack server name), nodes.yaml keys renamed with `environments/cka/moved.tf`, DNS domain `rdulinux.com` (names are `c1-cka.rdulinux.com`), ssh patterns `*-cka *-prod`. **Run `terraform plan` in `environments/cka` and check it replaces no VM** (expected: names changed in place, DNS records re-created), then apply. Kubernetes node names stay `c1`, `w1`.. (see `docs/cka-cluster.md`, "Names"). `k8s-ha-convert.sh` and `k8s-retire-node.sh` find nodes under either naming.
- `ram_allocation_ratio` 1.7 -> **1.2** in `/etc/nova/nova.conf` (backup `/root/nova.conf.bak-20261022-ratio12`, `nova-compute` restarted): allowed 95.6 GB, allocated 77.8 GB, so a load balancer failover (2 to 4 GB) still fits; the over-allocation that helped cause the out-of-memory kill is gone.

### 2026-10-22: `qa` cluster destroyed (3 VMs: `c1`, `w1`, `w2`)
- It ran nothing but `ingress-nginx` (the finance app's "QA" deployment is the `finance-qa` Argo application in the **prod** cluster). `terraform destroy` in `environments/qa` (state on `s3`); VMs, ports, floating IPs and DNS records gone. Real memory use on `c3` went from 72 to 66 GB (14.3 GB available), placement allocation from 94 to 78 GB. The configuration stays in git: `terraform apply` in `environments/qa` recreates it in about 10 minutes (the zone `qa.rdulinux.com.` is in `infra` and stays). `~/.kube/qa` and its entry in `KUBECONFIG` are stale.

### 2026-10-22: etcd voters back from five to three (`dbw2`, `dbw3` removed) to give memory back to `c3`
- `c3` had 3 GB of real memory left and the kernel had already killed a VM (21 Oct 12:11). Each extra witness used about 1.5 GB. Done safely with the new `scripts/db-ha-etcd-shrink.sh apply dbw3 dbw2`: Patroni's `etcd3.hosts` cut to three, the two members removed from etcd one at a time (5 -> 4 -> 3 voters), firewall updated; Patroni never left Leader + Sync Standby. Then `nodes.yaml` has `dbw2`/`dbw3` commented out (**run `terraform apply` in `environments/prod` to destroy the two VMs: 4 GB allocated and about 3 GB of real memory back**). Monitor and scripts know one witness again. The double failure "witness + one database" stops automatic failover again; see `docs/db-ha-patroni.md`.

### 2026-10-22: `runner` resized m1.large -> m1.medium (8 GB RAM and 4 vCPUs back to the host)
- The runner VM used about 0.5 GB of its 16 GB when idle (CI jobs: pytest, buildx, Trivy, one job at a time). Resized **in place** (no rebuild, so the GitHub registration, addresses and disk stay): `allow_resize_to_same_host = true` added to `[DEFAULT]` in `/etc/nova/nova.conf` on `c3` (backup `/root/nova.conf.bak-20261022-resize`; `nova-api`, `nova-conductor`, `nova-scheduler`, `nova-compute` restarted), `openstack server resize --flavor m1.medium runner`, health check, `openstack server resize confirm`. 72 s to `VERIFY_RESIZE`; afterwards 4 vCPUs, 7.9 GB, `finance-runner` online, monitor active. `nodes.yaml` now says `m1.medium` so Terraform sees no difference (it could not be applied: the state store `s3` was down). **Watch the lowest "available" memory on the runner during CI runs** (`free -m`); if it ever drops under about 2 GB, go back to large the same way. Any VM can now be resized in place the same way.

### 2026-10-21: rebuild `c3` from nothing (scripts and runbook; nothing was changed on `c3`)
- New `docs/c3-rebuild.md` and `scripts/c3-dr/`: `c3-dr-capture.sh` (everything needed to rebuild c3: all of `/etc`, every OpenStack database, MariaDB users with hashes, RabbitMQ definitions, Glance images, the `/share` tree, `/root`, `/usr/local`, small state, cron, package lists, read-only dumps of the whole cloud), `c3-dr-install.sh` (platform on a fresh Debian 13 in phases 0 to 8: Keystone and Glance restored from their dumps, everything else migrated empty and rebuilt by Terraform; config comes from the capture, not retyped), `c3-dr-post.sh` (Octavia ids, the four load balancers with their old floating IPs, check), `install-c3-dr-capture.sh` (nightly timer, **not installed**). `octavia-k8s-api-lb.sh` can pin its floating IP and start without members.
- Verified read-only on the live c3: capture `--dry-run`, the lookup helpers, the `/etc` audit and OVS-setting parser. **The installer has not been run on a blank machine**; rehearse it (`docs/pending.md`).

### 2026-10-21: nodes removed by destroying the VMs (cka c2/c3, qa w3)
- `cka` `c2`/`c3` and `qa` `w3` were removed from `nodes.yaml` and the VMs destroyed without draining or leaving the cluster: `qa` `w3` stayed `NotReady` (node object deleted by hand), and `cka` lost its etcd majority (1 of 3 members), so its API timed out. New `scripts/k8s-retire-node.sh` (drain, etcd member removal, node delete) and the runbook in `docs/k8s-ha-control-plane.md` ("Removing a node", including the `--force-new-cluster` recovery). Prod was not affected.

- **`cka` recreated** (1 controller + 3 workers) with `terraform destroy` + `apply` instead of repairing etcd: all four nodes Ready through `api.cka.rdulinux.com` without any manual step (the kubelet resolver fix in cloud-init worked), `cka-api` points at the new `c1`; the stale join files on the NFS share were removed first (a worker would otherwise pick up the old token). Kubeconfig refetched. Procedure and the stale-file trap in `docs/cka-cluster.md`.

### Two-amphora failover of `finance-lb` fixed (it was capacity)
- Cause found: the replacement amphora is built before the old one is deleted, and under the old RAM ratio (1.1/1.2, then 1.5 with the new VMs) less than 2 GB was allocatable at that moment: Placement returned no candidates. `ram_allocation_ratio` **1.5 -> 1.7** on `c3` (nova.conf, backup `/root/nova.conf.bak-20261020-ratio17`; allowed 135,371 MB, allocated 118,784 MB). Two full `openstack loadbalancer failover finance-lb` runs: ACTIVE in 84 s and 78 s on the first try, 376 probes, none failed. **Real memory use is 67 of 80 GB: no more VMs without checking `free -m`.** The last item of `docs/pending.md` is gone.

### Kubernetes control planes are highly available (cka drilled, prod converted)
- **cka:** `c2`, `c3` joined through the new API load balancer `cka-api` (`api.cka.rdulinux.com`); powering the first control plane off: the API stayed available (5 failed probes of 51 during the 25 s the load balancer needed to notice; now 3 s x 2 monitor), a write worked at once, leadership moved, `c1` rejoined by itself.
- **prod:** converted in place (`scripts/k8s-ha-convert.sh prod`: new API certificate, every node's kubelet/kube-proxy pointed at `api.prod.rdulinux.com`, join publisher on `c1`); load balancer `prod-api` (ACTIVE_STANDBY). Front door 200, Argo 200, 12/12 pods, Argo Synced Healthy throughout. **Prod `c2`/`c3` created by Terraform and joined by themselves** (m1.small, 10.0.1.25 and .251), 6 of 6 nodes Ready, `prod-api` 3 members; **drill: prod `c1` powered off during live traffic: front door 200 on all 68 probes, API 3 failed of 68, writes worked, leadership moved, `c1` rejoined.** CoreDNS was found stuck on `c1` and is now 3 replicas spread over nodes (also in cloud-init). Mac kubeconfig and the CI runner's kubeconfig (backup `config.bak-20261020-ha`) now use the API name.
- New: `cloud-init/k8s-controller-join.yaml.tftpl` (role `controller_join`), `cloud-init/files/k8s-publish-join.*` (hourly join publisher, with a lock), `scripts/octavia-k8s-api-lb.sh`, `scripts/k8s-ha-convert.sh`, `scripts/k8s-api-lb-reconciler.py` + `install-k8s-api-lb-reconciler.sh` (timer `k8s-api-lb` on `c3` keeps the load balancer members equal to the control-plane VMs, credentials in `/etc/default/k8s-api-lb-reconciler`, mode 600), OVN VIP reconciler also probes 6443. Found and fixed: concurrent publisher runs gave a bad certificate key (lock); new nodes never Ready because kubelet's resolver file listed only 8.8.8.8 (`resolvConf: /etc/resolv.conf` in all node templates and by hand on c2/c3). Docs: `docs/k8s-ha-control-plane.md`.
- OpenStack by hand: load balancers `cka-api` and `prod-api` (and their floating IPs 192.168.2.75 / .61, health monitors 3 s x 2), `disk_allocation_ratio` 2.0 -> **2.5** (`/etc/nova/nova.conf`, backup `/root/nova.conf.bak-20261020-ratios`).

### The `s3` state store (RustFS) checked and hardened
- Versioning was already on, but there was **no backup** of any state. Added an hourly snapshot job on `s3` (`/backup/terraform-state/`, change-only, JSON-validated) and a daily pull to `c3:/root/backups/terraform-state/`; pinned the image (`rustfs/rustfs:1.0.2-pinned`), `/opt/rustfs/recreate-rustfs.sh`, health check in the runner's monitor. Details and restore steps: `docs/s3-state-store.md`.

### `backup` renamed `s3`
- The host at 192.168.2.4 (MinIO for the Terraform state on :9000, NFS `/backup`) is now **`s3`** / `s3.rdulinux.com`: hostname and `/etc/hosts` changed on the machine (backups of the old files in `/root/*.bak-20261020`), DNS record `s3` in `infra/infra.yaml` replaces `backup` (**run `terraform apply` in `infra`**; until then `s3.rdulinux.com` does not resolve and `backup.rdulinux.com` still does), ssh alias `s3` (pinned to the address until the DNS record exists). Nothing depended on the name: Terraform's backends use the address 192.168.2.4, the NFS export is by network, cron and scripts on `c3`, `runner` and `repo` do not mention it. The Cinder backup copy is at `s3:/root/backups/c3-cinder-removal-20261020.tgz`.

### Five etcd voters (`dbw2`, `dbw3` added) and `dbw` renamed `dbw1`
- Two more witnesses (10.0.1.121/.122, m1.tiny) built by Terraform/cloud-init and joined to etcd by themselves; Patroni lists all five addresses; monitor checks every witness; `scripts/db-ha-etcd-grow.sh` for the existing machines. **Drill: witness `dbw1` and the primary `db2` powered off together: `db1` Leader after 35 s, zero acknowledged writes lost** (the scenario that used to stop failover). Emergency procedure for a real loss of the majority is in `docs/db-ha-patroni.md`.
- `dbw` renamed **`dbw1`** (same address 10.0.1.120): the VM is replaced by Terraform (two applies, the first may stop on "IP already allocated"). The new VM rejoins etcd by itself.

### Load balancers: `argo-lb` is ACTIVE_STANDBY, dead amphora repaired in 5 minutes (OpenStack, by hand, scripted)
- `argo-lb` rebuilt as ACTIVE_STANDBY with `scripts/octavia-argo-lb-ha.sh` (new VIP `10.0.1.76`, the floating IP `192.168.2.113` moved, old load balancer deleted): master amphora powered off, 100 of 100 requests HTTP 200. Four amphorae now.
- `heartbeat_timeout` 900 -> **300** (and `octavia-health-manager` restarted; backup `/root/octavia.conf.bak-20261020-heartbeat`). Plain reboot of `c3` afterwards: 0 failovers, same four amphorae, front doors 200.

### Database replication is now synchronous (zero acknowledged-write loss on a primary failure)
- Patroni `synchronous_mode: true`, `synchronous_node_count: 1` (not strict) on the live pair and in `cloud-init/files/db-ha-node.sh`. Drilled: primary powered off during writes, highest acknowledged commit == last row on the new primary (1470 / 1470); standby powered off: writes pause 34.5 s then continue asynchronously. New probe `scripts/db-sync-loss-probe.py`. Also raised on `c3` (by hand, backup `/root/nova.conf.bak-20261020-ratios`): `ram_allocation_ratio` 1.5 and `disk_allocation_ratio` 2.0 (physical use: RAM 46 of 80 GB, disk 40 GB free), needed for the redundancy work below.

### Frontend handles SIGTERM (finance repo)
- `app/frontend/server.js` now exits cleanly on SIGTERM/SIGINT (it is PID 1 in its container and ignored them); test added. Effect: frontend pods stop in about a second instead of the full grace period. **Deployed and verified** (image `sha-2c4f522`, CI green): deleting a frontend pod took 1 s (grace period 30 s), the replacement was Running within seconds, front door 200 throughout.

### Host reboot test 8: plain reboot with both fixes, passed
- `systemctl reboot` at 19:32:40: all 19 guests shut down within 32 s, host down after 75 s, back (ssh) 109 s after the command, all VMs auto-started, front doors 200 about 4.5 minutes after the command; no failovers, no stuck VM (`docs/c3-reboot.md` Test 8). The force reboot is now only the fallback.

### Why prod workers took 4.5 minutes to power off: fixed (kubelet graceful shutdown)
- Cause: kubelet's `shutdownGracePeriod` was 0, so at power-off the network and the pods' NFS mounts went away while a `node` container was still running; it hung and systemd waited 3 x 90 s. Reproduced (271 s) and fixed: `shutdownGracePeriod: 30s`, `shutdownGracePeriodCriticalPods: 10s` on every node (by hand) and in the k8s cloud-init templates; the same worker now powers off in 33 s. Details and evidence: `docs/c3-reboot.md`.
- The host route `10.0.1.0/24 via 192.168.2.174` on `c3` is persistent and documented (`docs/c3-host-route.md`; `up`/`down` lines in `/etc/network/interfaces`), present after every reboot test.

### Host reboot test 7: plain reboot with the ordering fix; the reboot is slow, not stuck
- Plain `systemctl reboot` completed by itself: `c3` back 327 s after the command, all VMs auto-started, everything healthy (`docs/c3-reboot.md` Test 7). The shutdown waits about 4.5 min for the prod workers `w1` to `w3` (cause still open; `docs/pending.md`); the hand reset in test 6 came just before they finished. OVN now stops after the guests (drop-in works). Prod workers' journals made persistent (by hand) and added to `cloud-init/base.yaml.tftpl` for new VMs.

### Cinder removed from the catalog
- Cinder (block storage) had been disabled since 2026-08-17 and nothing used volumes (0 volumes, snapshots, backups, 0 volume attachments in Nova). Its catalog service `cinderv3` and its 3 endpoints were deleted; the packages and the `cinder` database stay installed but unused. **Backups** (before deleting): `/root/backups/cinder-removal-20261020/` on `c3` (database dump, `/etc/cinder`, service and endpoint JSON, `RESTORE.txt`, checksums) and a copy on the `backup` host at `/root/backups/c3-cinder-removal-20261020.tgz`. Effect: `openstack server reboot --hard` works again (tested on a CKA worker).
- New `docs/pending.md`: the list of open items and accepted limits.

### `db-witness` renamed `dbw`
- Short name like the other VMs (`db1`, `c1`, `w1`). In `nodes.yaml` the key changed, so Terraform replaces the VM (new VM, same address 10.0.1.120): run `terraform apply` in `environments/prod`; if the first apply stops with an IP-in-use error on the new port (old and new are created at the same time), run it a second time. The new VM joins etcd by itself and replaces the old member (same address). The monitor on the runner (`WITNESS` default) and `~/.ssh/config` (`Host dbw`) were updated. Older entries of this file still say `db-witness`.

### Spare VM removed
- `learn` (QA, m1.small) removed from `environments/qa/nodes.yaml`; the VM, its port, floating IP and DNS records go away with `terraform apply` in `environments/qa`. VM count 15 after that.

### Limits
Asynchronous replication (a hard failure can lose the last seconds of writes); losing two of the three etcd machines stops automatic failover.

### Not in Terraform
Patroni and etcd configs, nftables guard, patroni-notify, `pg_hba` lines, monitor on the runner (all listed in `docs/db-ha-patroni.md`). In Terraform: role `witness` and VM `db-witness`.

---

## 2026-10-20: load balancers, 3-replica HA, database replica

### Breaking changes (names and addresses that no longer work)
| Gone / changed | Now |
|---|---|
| VM `haproxy` and name `haproxy.rdulinux.com` (192.168.2.5, then `.119`) | destroyed; **192.168.2.5 is the Octavia load balancer `finance-lb`**. ssh alias `haproxy` removed |
| `qa.rdulinux.com` (apex record, finance app) | removed. The zone `qa.rdulinux.com.` stays for the QA VMs (`c1.qa`, ...). The app is `finance.rdulinux.com` |
| `lb.rdulinux.com` | existed for a few minutes as the renamed `haproxy`, then retired |
| `argo.rdulinux.com` → 192.168.2.5 | now → **192.168.2.113**, its own load balancer `argo-lb` |
| VM `db` | renamed **`db1`** (same VM, IP and data). `db.rdulinux.com` is now an alias for the current primary (TTL 60 s) |
| the *original* prod worker `w1` (10.0.1.118) and the test VMs `web1`, `web2` | deleted; prod `w1` was re-created as a new VM |
| ssh alias `qa` | removed; `ssh w1.prod` and `ssh w1.qa` both work |

### Verified: client addresses behind the load balancer
- nginx logs the real visitor address (`192.168.1.13`, `192.168.2.2`) as `client_ip` behind `finance-lb`, so per-address limits count per person (still per nginx pod). Noted in the finance repo's `docs/CICD_SETUP.md`.
- The finance backend's `/health` now ends with a newline (finance repo, deployed in `sha-94290d1`).

### Host `c3`: a plain reboot now brings everything back, including both front doors (see `docs/amphora-reboot-fix.md`)
- **Result:** two plain reboots of `c3` with all 17 VMs running and no manual step: VMs back by themselves in about 2 minutes, both front doors 200 about 3 minutes after `c3` answered ssh, the same three amphorae (no rebuilds), load balancers `ACTIVE`/`ONLINE`.
- **Root causes found and fixed:** (1) the amphora image (Octavia 16.1.1) lost its VIP network after any clean shutdown: its boot script paired lines of `ip link` (breaks on `altname` lines) and raced udev's NIC rename; **patched image `Amphora-netns-fix-v2-20261020`** (the only one tagged `Amphora`; all three amphorae rebuilt from it); (2) OVN's router (`always_learn_from_arp_request=false`, no aging) kept a stale MAC for a rebuilt amphora: new **`ovn-vip-binding.timer`** watcher on `c3` (`scripts/ovn-vip-binding-reconciler.py`, every 30 s, no credentials needed); (3) Octavia's health manager rebuilt amphorae that were just waking up: **`heartbeat_timeout = 900`** (and `failover_threshold = 2`).
- **Behaviour change:** a really dead amphora is now replaced automatically only after 15 minutes. **Known flaw left:** `openstack loadbalancer failover finance-lb` (two amphorae at once) fails about half the time with a Nova/Placement "no allocation candidates" error and needs a retry; cause not found.
- Old images `90ce7754…` (original) and `c537e966…` (first, insufficient patch) are kept untagged as backups. The patch must be redone if the amphora image is ever replaced.
- Also: the earlier autostart settings, `nmbd` fix and `ndots:2` (next entry) are unchanged.

### Host `c3`: VMs restart by themselves after a boot, plus two small fixes
- **Autostart configured** (`docs/c3-reboot.md`): `resume_guests_state_on_host_boot = true` (Nova), clean parallel guest shutdown and no libvirt autostart (`/etc/default/libvirt-guests`), a systemd drop-in so `nova-compute` stops before the guests are shut down, and Octavia `failover_threshold = 2` so a reboot does not trigger a mass rebuild of amphorae. Proven on the spare VM `learn` (restarted in 24 s; a VM stopped on purpose stays off); proven through two plain reboots (see the entry above).
- **`nmbd` fixed:** Samba listened on `enp3s0`, which has no IP (it is a port of the bridge `br0`); now `br0`. **Name lookups on `c3` fixed:** `options ndots:2` so `nslookup w1.prod` works. Backups of every changed file: `*.bak-20261020`.

### Rehearsed: rebooting the cloud host `c3` (see `docs/c3-reboot.md`)
- All 17 VMs were shut down gracefully, `c3` was rebooted (back in 150 s), the persistent route came up by itself, and everything was started again in order. The prod and QA clusters, both databases (replication resumed on its own) and the app came back with no data loss.
- **Findings:** Nova does not restart VMs after a host boot; Octavia's health manager rebuilt amphorae right after it started and some rebuilds failed, so both load balancers needed a manual `openstack loadbalancer failover` (about 100 s each); `nmbd` fails on every boot (unrelated). OpenStack on `c3` is Debian packages, not Kolla (docs corrected).

### Added
- **Octavia load balancers** (built by hand, doc: `docs/octavia-finance-lb.md`): `finance-lb` (active/standby, two amphorae, flavor `ha`) at 192.168.2.5 for the finance app, `argo-lb` (one amphora) at 192.168.2.113 for Argo CD. Health-checked, round robin over the prod workers. Failover tested: 485 requests, 0 failed while the active amphora was powered off.
- **Workers `w4` and `w5`** in prod; the original `w1` was drained and retired with 0 failed requests, then **a fresh `w1` was added the same day** (private 10.0.1.67, floating 192.168.2.52), so prod is `c1` plus **`w1` to `w5`**. All five are members of both load balancer pools. The four apps were then rolled one at a time so `w1` runs a pod of each (186 requests during the rollouts, 0 failed).
- **Finance app on 3 replicas**, one per node, with required anti-affinity, `PodDisruptionBudget`s, one-at-a-time rollouts and `preStop` drains (finance repo, `k8s/`; doc: `docs/k8s-operations.md`).
- **PostgreSQL replica `db2`** streaming from `db1`; scripts `db-replica-setup.sh` and `db-replication-status.sh`; **replication monitor with ntfy alerts** on the runner (`install-db-monitor.sh`). Doc and runbook: `docs/db-replication.md`.
- **Rehearsed on live prod:** planned switchover both ways (26 s and 23 s of failed writes) and an unplanned crash of `db1` (failover with 0 rows lost; the monitor alerted in about 80 s and again on split brain).
- `docs/ARCHITECTURE.md`, `docs/k8s-operations.md`, `docs/operations-cheatsheet.md`, `docs/terraform-v2-migration.md`, `docs/db-auto-failover-plan.md` (proposal), this changelog and a docs index.
- DNS: `finance.rdulinux.com` (192.168.2.5), `db.rdulinux.com` (alias, TTL 60 s); per-record `ttl` support in the DNS module.

### Changed
- Backups: the backend image now carries the **PostgreSQL 16 client**, matching the 16 server, so dumps restore with plain `psql` (they used to carry a PostgreSQL 17 `SET transaction_timeout` line). Verified: 85/85 tables, row counts identical. Doc: `docs/finance-db-restore.md`.
- Security-group lookups by name instead of hard-coded IDs; `security_group_ids` output reduced to `k8s`.
- `db-replica-setup.sh` no longer appends duplicate `pg_hba` rules (the duplicates were cleaned from both hosts; backups kept as `pg_hba.conf.bak-20261020`).

### Removed
- The `loadbalancer` Terraform role, `cloud-init/haproxy.*`, the temporary `web` role and its security group.

### Not in Terraform (done by hand; see `docs/ARCHITECTURE.md`)
- **`c3` host route** `10.0.1.0/24 via 192.168.2.174` (runtime and in `/etc/network/interfaces`, backup `.bak-20261020`): `c3` can now reach VMs on their private IPs, not only floating IPs. Explained in `docs/c3-host-route.md`.
- All Octavia objects and their floating IPs; Octavia needed `[health_manager] controller_ip_port_list` and `heartbeat_key`, and **both** `octavia-worker` and `octavia-health-manager` must be restarted after any `octavia.conf` change.
- Placement allocation ratios raised (disk 1.5, memory 1.1) and the project core quota set to 64 (two 2 GB amphorae per HA load balancer).
- Kubernetes secret `db-secret` is edited during a database failover; PostgreSQL roles, rules, slot and conf files on `db1`/`db2`; the monitor on the runner.

### Fixed
- `pg_dump` 17 against the 16 server (above). A rollout stuck on a spread constraint that counted the tainted control plane as an empty domain (`nodeTaintsPolicy: Honor`). Argo CD answering with the finance app (a host rule matched only the exact name; now a separate load balancer).
- A load balancer VIP on the amphora management network (members all `ERROR`): the VIP must be on the private subnet.

### Known gaps
No automatic database failover (proposal in `docs/db-auto-failover-plan.md`); single control plane per cluster; NFS on `repo` has no replica; the monitor runs on the runner (no alert if the runner is down); `argo-lb` has one amphora (and a dead amphora is replaced only after 15 minutes); rebuilding two amphorae at once is flaky; `/health` does not test the database.

---

## 2026-10-19: prod Kubernetes cluster rebuilt, names and zones cleaned up

### Breaking changes
- **VM names no longer contain the environment** (`prod-c1` → `c1`). `moved` blocks kept the VMs; the environment is a tag.
- **Per-environment DNS zones:** prod nodes are `<name>.prod.rdulinux.com`, qa nodes `<name>.qa.rdulinux.com`. Shared services stay in `rdulinux.com`.
- The prod cluster was **rebuilt** (nodes `c1`, `w1` to `w3` re-created with proper hostnames and node names). The kubeconfig CA changed; the CI runner's kubeconfig had to be replaced.

### Added
- Rebuild without user-visible outage: workloads **parked on the qa cluster**, haproxy swapped twice (one reload each), data safe on NFS. Procedure and real log: `docs/prod-k8s-rebuild.md`.
- **Backup proof before touching anything:** the finance database backup was restored into a scratch database (85/85 tables, identical row counts), and an **etcd snapshot restore was rehearsed on QA** (`docs/etcd-restore-rehearsal.md`). A safety tarball of NFS uploads and backups went to `backup:/backup/finance-qa/pre-rebuild-20261019/`.
- **etcd snapshot timer** on controllers (cloud-init and `scripts/install-etcd-snapshot.sh`); `scripts/k8s-copy-between.sh` (copy objects between clusters through two kubeconfigs, secrets never on disk); `scripts/install-ingress-nginx.sh`; `scripts/clear-stale-port.sh`; `scripts/openstack-shortcuts.sh` (Env column); a `learn` VM role.

### Changed
- `k8s` security group rules limited to `192.168.2.0/24` and `10.0.1.0/24` (443 and ICMP stay open). Worker join retries 5 times; the join file is per cluster (`/nfsshare/join-<cluster>.sh`); metrics-server patched with `--kubelet-insecure-tls` on new controllers.

---

## 2026-10-17: Terraform v2

### Added / changed
- **Redesigned Terraform** (`infra/` + `environments/{prod,qa}/` + `modules/`): YAML-driven, `for_each` with stable keys so nothing shifts or is recreated, cloud-init composed per role, `ignore_changes` so editing a template never replaces a running VM. Rationale and the migration method: `docs/terraform-v2-migration.md`.
- **State moved from local files to S3 (MinIO)**; keys `openstack/infra/...` and `openstack/<env>/nodes/...`.
- All live VMs **adopted in place** (`scripts/adopt-node.sh`), no recreation; `c2` and the old `w4` to `w6` removed.
- The v1 stacks were retired (`terraform state rm` of 32 and 55 entries) and kept in `../archive/` with a "do not apply" notice. DNS for the `backup` host (192.168.2.4) added.

---

Earlier history (2026-03 to 2026-08: first cluster, GitLab, runner, image paths, timezone) is in `git log`; nothing before the v2 redesign is documented here.
