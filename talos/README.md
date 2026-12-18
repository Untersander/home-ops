# Talos Home Lab Config

This is a basic Talos home lab config for a single node k8s cluster, which will be used as a 25 Gbit/s router/firewall and home server.

## Bootstrap
All steps are [Task](https://taskfile.dev/) commands from the repo root (`task --list`). Talos, Kubernetes and Cilium versions are pinned in [.taskfiles/talos.yaml](../.taskfiles/talos.yaml) and kept up to date by Renovate.
Bootstrap order for a new cluster:
```bash
task talos:usb:write DISK=/dev/diskN
task talos:usb:write:config DISK=/dev/diskN
# or instead of the config stick, after the node booted:
# task talos:apply-config INSECURE=true
task talos:gen-talosconfig
task talos:bootstrap
task talos:kubeconfig
task talos:cilium:install
task flux:bootstrap
```
Flux then installs everything else, including the Gateway API CRDs ([crds/](../crds/)) and kubelet-csr-approver.

The secrets bundle `secrets.yaml` is stored in 1Password (`op://Private/Talos Home Lab Secrets/secrets.yaml`). Only for a completely new cluster, generate a new one and store it there:
```bash
talosctl gen secrets -o secrets.yaml
```

After the first boot, re-apply config changes with `task talos:apply-config` (extra flags after `--`, e.g. `-- --dry-run`).

## Image
The ISO and installer image come from the [Talos Image Factory](https://factory.talos.dev/) with the customization in [schematic.yaml](schematic.yaml), the Taskfile resolves its schematic ID via the Image Factory API:
```yaml
customization:
    extraKernelArgs:
        - talos.config=metal-iso
    systemExtensions:
        officialExtensions:
            - siderolabs/zfs
```
`talos.config=metal-iso` makes Talos read its initial config from the `metal-config.iso` USB stick (volume label `metal-iso`).

## Upgrade Talos and Kubernetes
Renovate bumps the versions in the taskfile, then upgrade with `task talos:upgrade` and `task talos:upgrade-k8s`.
[tuppr](https://github.com/home-operations/tuppr) ([infra/system-upgrade/tuppr](../infra/system-upgrade/tuppr/)) could do this automatically, but is currently disabled in [infra/system-upgrade/kustomization.yaml](../infra/system-upgrade/kustomization.yaml).

## Cilium Config
It's important that following machineconfig and clusterconfigs are set:
```yaml
cluster:
  network:
    cni:
      name: none
  proxy:
    disabled: true

machine:
  features:
    kubePrism:
      enabled: true
      port: 7445
```

## System SSD partitions
Talos partitions the system SSD on install from [disk-patch.yaml](machine-patches/disk-patch.yaml): EFI, META, STATE, EPHEMERAL (`/var`, 100GiB) and the rest as the raw volume `zfs-ssd` (`/dev/disk/by-partlabel/r-zfs-ssd`).
The zpool `ssd` on it has to be created by hand, see [infra/README.md](../infra/README.md#openebs).

## Home "Router" Setup
Connect local network ports to br0 interface on the Talos node.
Provide a DHCP/DNS server via Pi-hole container through Multus with bridge interface or without Multus and host network. (host DNS caching probably needs to be disabled in Talos config, if using host network, check open listening ports on Talos with `ss -tuln`)
```yaml
machine:
  features:
    hostDNS:
      enabled: true
```
