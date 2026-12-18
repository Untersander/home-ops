# Infra Services

The following infra services are installed via Flux:
- flux
- cilium
- kubelet-csr-approver
- cert-manager
- external-secret-operator
- kubevirt


## Repository
The main repository is `git.k8s.garden/jan/home-ops` (Forgejo), Renovate PRs are opened there ([infra/renovate](./renovate/)).
Forgejo push-mirrors every commit to [Untersander/home-ops](https://github.com/Untersander/home-ops).
Flux syncs from GitHub on purpose: a broken cluster takes Forgejo down with it, but can still be rebuilt from GitHub.

## Flux
To connect a fresh cluster to this repository (install components, deploy key, 1Password secret, sync), run `task flux:bootstrap` from the repo root.
Rotate the deploy key with `task flux:rotate-deploy-key`, upgrade Flux with `task flux:update-components` (regenerates [gotk-components.yaml](./flux-system/gotk-components.yaml) with the local flux CLI version).

## Secret Management
Secrets are managed using [External Secrets](https://external-secrets.io/), which fetches secrets from 1Password.
All Kubernetes secrets are stored in the 1Password vault named `Kubernetes`, including the Service Account token called `Service Account Auth Token Kubernetes`, which is used to connect External Secrets Operator (ESO) with 1Password.
`task flux:bootstrap` creates the secret `onepasswordsecret` in `external-secrets` from it (`task flux:onepassword-secret` on its own).

### Internal repository
Apps that shouldn't be public live in `ssh://git@git.k8s.garden/jan/home-ops-internal.git` (Forgejo in this cluster), synced by [flux-system/internal.yaml](./flux-system/internal.yaml) from its `./apps` folder like `./apps` here.
The `components/` folder of this repo is included in its artifact, so its Flux Kustomizations use the same component paths.
It can only sync once Forgejo is up.

The read-only deploy key is the 1Password item `Flux home-ops-internal` (SSH Key, vault `Kubernetes`) with an extra field `known_hosts`:
```bash
op item create --vault Kubernetes --category "SSH Key" --title "Flux home-ops-internal" --ssh-generate-key ed25519
op item edit --vault Kubernetes "Flux home-ops-internal" "known_hosts[text]=$(ssh-keyscan git.k8s.garden 2>/dev/null)"
# Add as deploy key (read-only) in Forgejo: repository → Settings → Deploy keys
op read "op://Kubernetes/Flux home-ops-internal/public key"
```

### Container images
Own images (dnsmasq) are built from `ssh://git@git.k8s.garden/jan/containers.git`, mirrored to [Untersander/containers](https://github.com/Untersander/containers), on the Forgejo runner with the rootless buildkitd in [apps/buildkit](../apps/buildkit/).
They are pushed to `git.k8s.garden/jan/<app>` and `ghcr.io/untersander/<app>`; this repo uses the ghcr.io images.

## Storage
Possible storage solutions:
- OpenEBS
- Rook-Ceph
- Longhorn
Currently OpenEBS with ZFS is in use.
Additionally the snapshot controller from external-snapshotter could be used for volume snapshots.
### OpenEBS
[OpenEBS](https://openebs.io/docs/Solutioning/openebs-on-kubernetes-platforms/talos)

For LocalPV ZFS enable the zfs kernel module and add siderolabs/zfs system extension.
[More Infos for zfs system extension](https://github.com/siderolabs/extensions/blob/main/storage/zfs/README.md)
After upgrading Talos to correct image and config, in case of new zpools, run:
```bash
# create the debug pod again
kubectl -n kube-system debug -it --profile sysadmin --image=alpine node/<node name>
# you are now in the pod again
# the following command will create the software raid

# This example creates a zfs raidz2
# IMPORTANT: you can only use the /var/<some name> mount [read](https://www.talos.dev/v1.8/learn-more/architecture/#the-file-system)
chroot /host zpool create -f \
-o ashift=12 \
-O mountpoint="/var/mnt/zpool" \
-O xattr=sa \
-O compression=on \
-O acltype=posix \
-O atime=off \
hdd \
raidz \
/dev/disk/by-id/wwn-0x5000c500c8b522a2 \
/dev/disk/by-id/wwn-0x5000c500c8b54eb0 \
/dev/disk/by-id/wwn-0x5000c500c8a5d88f

# Single-disk pool on the zfs-ssd raw volume of the system SSD (talos/machine-patches/disk-patch.yaml)
chroot /host zpool create -f \
-o ashift=12 \
-o autotrim=on \
-O mountpoint="/var/mnt/ssd" \
-O xattr=sa \
-O compression=on \
-O acltype=posix \
-O atime=off \
ssd \
/dev/disk/by-partlabel/r-zfs-ssd
```

OpenEBS is installed via Flux.

### Rook-Ceph
Rook-Ceph Operator install:
```bash
helm repo add rook-release https://charts.rook.io/release
helm repo update
helm upgrade -i --create-namespace --namespace rook-ceph rook-ceph rook-release/rook-ceph -f ../infra/rook-ceph/app/values.yaml
kubectl label namespace rook-ceph pod-security.kubernetes.io/enforce=privileged
kubectl label namespace rook-ceph pod-security.kubernetes.io/warn=privileged
```

Configure and setup Ceph Cluster:
```bash
helm upgrade -i --namespace rook-ceph rook-ceph-cluster rook-release/rook-ceph-cluster -f ../infra/rook-ceph/config/values.yaml
```

Cleanup complete Ceph cluster (WARNING: DATA LOSS):
```bash
kubectl -n rook-ceph patch cephcluster rook-ceph --type merge -p '{"spec":{"cleanupPolicy":{"confirmation":"yes-really-destroy-data"}}}'
kubectl -n rook-ceph delete cephcluster rook-ceph
kubectl -n rook-ceph delete cephblockpools.ceph.rook.io --all
kubectl -n rook-ceph delete cephfilesystems.ceph.rook.io --all
kubectl -n rook-ceph delete cephfilesystemsubvolumegroups --all
kubectl -n rook-ceph delete cephobjectstores.ceph.rook.io --all
# Wait for cluster-cleanup job to finish
kubectl -n rook-ceph wait --for=condition=complete job/cluster-cleanup-job-cp-0 --timeout=600s
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: disk-clean
  namespace: rook-ceph
spec:
  restartPolicy: Never
  nodeName: cp-0
  volumes:
  - name: rook-data-dir
    hostPath:
      path: /var/mnt/local-system-sdd/lib/rook
  containers:
  - name: disk-clean
    image: busybox
    securityContext:
      privileged: true
    volumeMounts:
    - name: rook-data-dir
      mountPath: /node/rook-data
    command: ["/bin/sh", "-c", "rm -rf /node/rook-data/*"]
EOF
```

### Longhorn
[Longhorn install](https://longhorn.io/docs/latest/advanced-resources/os-distro-specific/talos-linux-support/)

### Snapshot
Snapshot CRDs and controller install:
```bash
kubectl kustomize https://github.com/kubernetes-csi/external-snapshotter/client/config/crd | kubectl delete -f -
kubectl -n kube-system kustomize https://github.com/kubernetes-csi/external-snapshotter/deploy/kubernetes/snapshot-controller | kubectl delete -f -
```

## TODO
- Make wireguard configuration declarative via flux and external-secrets