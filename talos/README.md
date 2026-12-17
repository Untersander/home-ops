# Talos Home Lab Config

This is a basic Talos home lab config for a single node k8s cluster, which will be used as a 25 Gbit/s router/firewall and home server.

## Taskfile
The steps below are available as [Task](https://taskfile.dev/) commands from the repo root (`task --list`, versions are pinned in `.taskfiles/talos.yaml`).
Bootstrap order for a new cluster:
```bash
task talos:iso:download
task talos:usb:write ISO=tmp/talos-<version>-<schematic>-metal-amd64-secureboot.iso DISK=/dev/diskN
task talos:iso:metal-config   # pulls secrets.yaml from 1Password and generates the machine config
task talos:usb:write ISO=talos/metal-config.iso DISK=/dev/diskN   # or: task talos:apply-config INSECURE=true
task talos:gen-talosconfig
task talos:bootstrap
task talos:kubeconfig
task talos:cilium
task flux:bootstrap
```
Upgrades: `task talos:upgrade` and `task talos:upgrade-k8s`. If `task talos:efi:check` flags a boot entry (AMI firmware "UEFI OS" entry, [siderolabs/talos#14575](https://github.com/siderolabs/talos/pull/14575)), upgrade with `task talos:upgrade LEGACY=true`.

Download to ISO from the [Talos Image Factory](https://factory.talos.dev/) and write to USB stick:
```bash
dd if=path/to/talos.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

Metal ISO Factory URLs:
- [AMD-Metal-ISO-ZFS-Secure-Boot-v1.14.4](https://factory.talos.dev/?arch=amd64&cmdline=talos.config%3Dmetal-iso&cmdline-set=true&extensions=siderolabs%2Fzfs&platform=metal&secureboot=true&target=metal&version=1.14.4)

To update just change the version in the URL.

Following customization is added to the Talos image via the factory URL (kept in [schematic.yaml](schematic.yaml), the Taskfile resolves its schematic ID via the Image Factory API):
```yaml
customization:
    extraKernelArgs:
        - talos.config=metal-iso
    systemExtensions:
        officialExtensions:
            - siderolabs/zfs
```
## Generate Machine Configs
Generate secrets bundle:
```bash
talosctl gen secrets -o secrets.yaml
```
These secrets are stored in 1Password.

Set environment variables for the Talos CLI and create the machine configurations using the secrets and machine patches.
AMD node:
```bash
export CLUSTER_NAME=k8s-garden
export K8s_API_ENDPOINT=https://api.k8s.garden:6443
export INSTALLER_IMAGE=factory.talos.dev/metal-installer-secureboot/53eda813751085f0a61b224c00256666bba00dcf409d5eb50b140ddb64c76c1a:v1.13.3
export NODE_NAME=cp-0
talosctl gen config $CLUSTER_NAME $K8s_API_ENDPOINT \
  --with-secrets secrets.yaml \
  --kubernetes-version 1.36.1 \
  --talos-version v1.13.3 \
  --config-patch @machine-patches/base-patch.yaml \
  --config-patch @machine-patches/disk-patch.yaml \
  --config-patch @machine-patches/openebs-patch.yaml \
  --config-patch @machine-patches/userns-patch.yaml \
  --config-patch @machine-patches/$NODE_NAME-patch.yaml \
  --output-types controlplane \
  --install-image $INSTALLER_IMAGE \
  --install-disk "" \
  --force \
  -o machine-configs/cp-0.yaml
```

## Initial config on first boot provided via ISO
Generate a `metal-iso` ISO with the new config and burn to additional USB stick:
```bash
NODE_NAME=cp-0
cp machine-configs/$NODE_NAME.yaml metal-config/config.yaml

mkisofs -joliet -rock -volid 'metal-iso' -output metal-config.iso metal-config/config.yaml
# Or if you don't have mkisofs
docker run --rm -v $(pwd)/:/data alpine:latest \
 sh -c "apk add cdrkit && mkisofs -joliet -rock -volid 'metal-iso' -output /data/metal-config.iso /data/metal-config/config.yaml"
```

Write new ISO to USB stick.

See [Metal ISO](https://www.talos.dev/v1.11/reference/kernel/#metal-iso) for more details.

Or use talosctl to apply the config remotely:
```bash
talosctl apply-config --file machine-configs/$NODE_NAME.yaml --insecure -n $IP_ADDRESS
```
After the first boot you can always re-apply the config using:
```bash
talosctl apply-config --file machine-configs/$NODE_NAME.yaml -n $IP_ADDRESS
```
## Generate Talosconfig to access the cluster
```bash
talosctl gen config $CLUSTER_NAME $K8s_API_ENDPOINT \
  --with-secrets secrets.yaml \
  --output-types talosconfig \
  --force \
  -o talosconfig.yaml
```
You can also set the node so you don't have to provide `-n $IP_ADDRESS` all the time.
```bash
talosctl config merge talosconfig.yaml
export IP_ADDRESS=10.0.0.1
talosctl config endpoint $IP_ADDRESS
talosctl config node $IP_ADDRESS
```

## Bootstrap
Make sure to run the bootstrap command only against one node in the cluster.
```bash
talosctl bootstrap
```

## Generate kubeconfig to access the k8s cluster
```bash
talosctl kubeconfig ~/.kube/talos-k8s-garden.config
```

## Install Gateway API CRDs
```bash
wget -O ../tmp/gateway-api-v1.4.1-standard.yaml https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.1/standard-install.yaml
kubectl apply -f ../tmp/gateway-api-v1.4.1-standard.yaml
```

## Base cilium setup

```bash
helm repo add cilium https://helm.cilium.io
helm repo update
helm fetch cilium/cilium --version 1.19.0 --destination ../tmp
helm upgrade --install cilium ../tmp/cilium-1.19.0.tgz \
 --namespace kube-system \
 --values ../infra/cilium/app/values.yaml \
 --set operator.prometheus.serviceMonitor.enabled=false \
 --set prometheus.serviceMonitor.enabled=false \
 --set hubble.metrics.serviceMonitor.enabled=false \
 --set hubble.relay.prometheus.serviceMonitor.enabled=false
```

## Base CSR Approver setup
```bash
helm repo add kubelet-csr-approver https://postfinance.github.io/kubelet-csr-approver
helm repo update
helm fetch kubelet-csr-approver/kubelet-csr-approver --version 1.2.11 --destination ../tmp
helm upgrade --install kubelet-csr-approver ../tmp/kubelet-csr-approver-1.2.11.tgz \
 --version 1.2.11 \
 --namespace kube-system \
 --values ../infra/kubelet-csr-approver/app/values.yaml
```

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

## Upgrade Talos and Kubernetes
Either use [tuppr](https://github.com/home-operations/tuppr) or manually update using the following commands:
```bash
talosctl upgrade --image factory.talos.dev/metal-installer-secureboot/53eda813751085f0a61b224c00256666bba00dcf409d5eb50b140ddb64c76c1a:v1.13.3 -n $IP_ADDRESS
talosctl upgrade-k8s --to 1.36.1 -n $IP_ADDRESS
```
If INSTALLER_IMAGE is still set in the environment variables, use the following command to upgrade Talos:
```bash
talosctl upgrade --image $INSTALLER_IMAGE -n $IP_ADDRESS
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