# Tailscale subnet router (remote access)

**Status:** defined in Terraform. **Not yet applied or tested.**

The VM `tailscale` (`environments/prod/nodes.yaml`, role `tailscale`, `m1.tiny`, default security group) lets signed-in Tailscale devices
reach the lab LAN. No port is forwarded on any router. Terraform also creates its floating IP and the `tailscale.rdulinux.com` records.

## What it depends on
Remote access stops if any of these is down: `c3` and OpenStack, the VM, and its way to the internet. The `external_network` gateway is
`192.168.2.4` (`infra/infra.yaml`), so that router is in the path too.

## After the VM is created
Not rehearsed. Do these once.

1. On the VM, check the install: `cloud-init status --wait && tailscale version`
2. Sign in and advertise the servers network. The command prints a sign-in link; open it yourself:
   `tailscale up --advertise-routes=192.168.2.0/24`
3. Tailscale admin console: approve the route, and **disable key expiry for this machine only**.
4. Admin console, DNS: add the nameserver `192.168.2.2`, restricted to the domain `rdulinux.com`.
5. Admin console, access controls: allow only your own devices to use the route.
6. Turn on two-step verification for the account used to sign in.

Test from mobile data, not home Wi-Fi: a server by address, then by name. Reaching `c3` itself (the VM's own host) must be tested too.
The cameras network (`192.168.30.0/24`) is not advertised; add it to `--advertise-routes` only if remote camera access is wanted.

Rebuilding the VM loses its Tailscale sign-in: repeat the steps and remove the old machine from the admin console.
`scripts/env-vms.py` never stops or starts this VM.
