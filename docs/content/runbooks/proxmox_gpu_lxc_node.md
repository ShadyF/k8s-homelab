# GPU node `k8-gpu` on Proxmox `pve`

`k8-gpu` is a privileged LXC container (CT 111) on the Proxmox host `pve`. It gives the cluster the host's NVIDIA GTX 1660 SUPER without PCI passthrough. The `pve` CPU, an Intel i5-2500K, has no VT-d, so a VM cannot own the GPU. A container shares the host kernel, so it can use the host's NVIDIA driver directly.

## Layout of `pve`

| Guest | Address | Memory | Role |
|---|---|---|---|
| VM 108 OPNsense | — | 4608 MiB, fixed | Router. Starts first and is protected from the host OOM killer. |
| VM 100 `k8-w1` | `192.168.1.201` | 8192 MiB, fixed | k3s agent for general workloads and Longhorn |
| CT 111 `k8-gpu` | `192.168.1.205` | 5120 MiB limit | k3s agent for GPU workloads only |
| CT 104 `pve-big-nfs` | — | 64 MiB | NFS server |

With the host and a 2 GiB ZFS cache at about 3 GiB, the maximums add up to about 20.5 GiB of the host's 21 GiB. Raise a guest's memory only if another guest gives up the same amount.

Both addresses are DHCP reservations on the router, keyed by the guest's MAC address.

VM 100 uses fixed memory on purpose. kubelet reads the node's memory size only when it starts. With ballooning, the VM's memory changes after kubelet starts, so the node's allocatable memory no longer matches the real memory.

## Limitations of `k8-gpu`

- **No Longhorn volumes.** Longhorn attaches volumes through iSCSI, and `iscsid` cannot run in a container with its own network namespace ([longhorn#112](https://github.com/longhorn/longhorn/issues/112), [open-iscsi#214](https://github.com/open-iscsi/open-iscsi/issues/214)). Workloads on `k8-gpu` use `local-path` volumes. Their data lives only on the `pve` disk.
- **Taint `nvidia.com/gpu=present:NoSchedule`.** Only pods that tolerate it run there: `whisperx-asr-service`, the NVIDIA device plugin, node-feature-discovery, Alloy, and node-exporter. Longhorn, Falco, kured, and MetalLB do not run there.
- **Weak isolation.** The container is privileged and unconfined. Root in the container is close to root on `pve`.
- **Driver versions are linked.** The host kernel module and the container's driver files must have the same version.

## Host setup on `pve`

### Turn off nouveau

```bash
cat > /etc/modprobe.d/blacklist-nouveau.conf <<'EOF'
blacklist nouveau
options nouveau modeset=0
EOF
update-initramfs -u -k all
reboot
```

### Install the NVIDIA driver

The driver is the `.run` installer, version `620.85.02`, built with DKMS and the open kernel module. Keep the `.run` file in `/root`, because the container needs the same file.

```bash
apt install -y proxmox-default-headers proxmox-headers-$(uname -r) build-essential dkms pkg-config libglvnd-dev
VER=620.85.02
cd /root
wget https://us.download.nvidia.com/XFree86/Linux-x86_64/${VER}/NVIDIA-Linux-x86_64-${VER}.run
sh NVIDIA-Linux-x86_64-${VER}.run --dkms
```

Choose **MIT/GPL (open)** for the kernel module type. Answer **No** to the X configuration questions.

### Load modules and create device files at boot

k3s in the container uses the host kernel, so the host loads the modules that k3s needs.

```bash
cat > /etc/modules-load.d/k3s-lxc.conf <<'EOF'
nvidia
nvidia_uvm
overlay
br_netfilter
nf_conntrack
iscsi_tcp
wireguard
EOF

cat > /etc/udev/rules.d/70-nvidia.rules <<'EOF'
KERNEL=="nvidia", RUN+="/bin/bash -c '/usr/bin/nvidia-smi -L && /bin/chmod 666 /dev/nvidia*'"
KERNEL=="nvidia_uvm", RUN+="/bin/bash -c '/usr/bin/nvidia-modprobe -c0 -u && /bin/chmod 666 /dev/nvidia-uvm*'"
EOF

update-initramfs -u -k all
reboot
```

After the reboot, `nvidia-smi` must show the GPU. `ls /dev/nvidia* /dev/nvidia-caps/` must list `nvidia0`, `nvidiactl`, `nvidia-uvm`, `nvidia-uvm-tools`, `nvidia-cap1`, and `nvidia-cap2`.

### Limit the ZFS cache

Proxmox counts the ZFS read cache (ARC) as used memory. This cap keeps it at 2 GiB ([Proxmox ZFS docs](https://pve.proxmox.com/wiki/ZFS_on_Linux#sysadmin_zfs_limit_memory_usage)).

```bash
echo "options zfs zfs_arc_max=2147483648" > /etc/modprobe.d/zfs.conf
echo 2147483648 > /sys/module/zfs/parameters/zfs_arc_max
update-initramfs -u -k all
```

### Protect OPNsense from the OOM killer

If the host runs out of memory, the OOM killer must not stop the router. A hookscript sets `oom_score_adj` to `-1000` each time VM 108 starts.

```bash
pvesm set local --content backup,iso,vztmpl,snippets
mkdir -p /var/lib/vz/snippets
cat > /var/lib/vz/snippets/oom-protect.sh <<'EOF'
#!/bin/bash
# Stop the host OOM killer from choosing this VM's QEMU process.
vmid="$1"
phase="$2"
if [ "$phase" = "post-start" ]; then
  echo -1000 > "/proc/$(cat /var/run/qemu-server/${vmid}.pid)/oom_score_adj"
fi
exit 0
EOF
chmod +x /var/lib/vz/snippets/oom-protect.sh
qm set 108 --hookscript local:snippets/oom-protect.sh
```

Set **VM 108 → Options → Start/Shutdown order** to `1`.

## Container setup

### Create CT 111

Create the container with these settings in **Create CT**:

| Setting | Value |
|---|---|
| Hostname | `k8-gpu` |
| Unprivileged container | unchecked |
| Template | `ubuntu-26.04-standard` |
| Disk | `local-zfs`, 100 GiB |
| Cores / Memory / Swap | `4` / `5120` / `0` |
| Network | `lanbridge`, firewall on, IPv4 DHCP |
| SSH public key | the workstation key that `k3sup` uses |

After creation:

1. In **Options → Features**, turn on **Nesting**.
2. In **Options**, set **Start at boot** to **Yes**.
3. In **Resources → Add → Device Passthrough**, add each device below with **Access Mode** `0666`:
   `/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm`, `/dev/nvidia-uvm-tools`, `/dev/nvidia-caps/nvidia-cap1`, `/dev/nvidia-caps/nvidia-cap2`.
4. Add the raw LXC settings that k3s needs. The UI cannot set them.

```bash
cat >> /etc/pve/lxc/111.conf <<'EOF'
lxc.apparmor.profile: unconfined
lxc.cgroup2.devices.allow: a
lxc.cap.drop:
lxc.mount.auto: proc:rw sys:rw cgroup:rw
lxc.mount.entry: /dev/kmsg dev/kmsg none bind,create=file 0 0
EOF
pct start 111
```

When the container starts, Proxmox prints `explicitly configured lxc.apparmor.profile overrides the following settings: features:nesting`. This is expected.

### Install the driver files and the NVIDIA Container Toolkit

Run inside the container (`pct enter 111`). `--no-kernel-module` installs only the user-space files, because the container uses the host's module.

```bash
apt update && apt upgrade -y
apt install -y curl wget gpg ca-certificates
wget -O /root/nvidia.run https://us.download.nvidia.com/XFree86/Linux-x86_64/620.85.02/NVIDIA-Linux-x86_64-620.85.02.run
sh /root/nvidia.run --silent --no-kernel-module
nvidia-smi

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' > /etc/apt/sources.list.d/nvidia-container-toolkit.list
apt update && apt install -y nvidia-container-toolkit
```

k3s finds the toolkit and adds the `nvidia` runtime by itself.

### Join the cluster

Run from the workstation. `conntrack-max-per-core=0` stops kube-proxy from changing a host kernel setting that a container cannot change.

```bash
k3sup join --ip 192.168.1.205 --user root \
  --server-ip 192.168.1.203 --server-user worker \
  --ssh-key ~/.ssh/id_ed25519 --k3s-version v1.36.2+k3s1 \
  --k3s-extra-args "--node-taint=nvidia.com/gpu=present:NoSchedule --kube-proxy-arg=conntrack-max-per-core=0 --kube-proxy-arg=metrics-bind-address=0.0.0.0"
```

### Verify

```bash
kubectl get node k8-gpu -o jsonpath='{.spec.taints}{"\n"}{.status.allocatable.nvidia\.com/gpu}{"\n"}'
kubectl -n default get pods -o wide -l app.kubernetes.io/instance=whisperx-asr-service
```

The node must show the taint and `4` GPU slots (time-sliced). The GPU count appears after node-feature-discovery labels the node with `feature.node.kubernetes.io/pci-10de.present`.

## Maintenance

### Kernel updates on `pve`

DKMS rebuilds the NVIDIA module for each new kernel when the kernel headers are installed. Before each reboot into a new kernel, check the build:

```bash
dkms status
```

The new kernel must show `installed`. If it does not, build it before the reboot:

```bash
apt install -y proxmox-headers-<new-kernel>
dkms install nvidia/620.85.02 -k <new-kernel>
```

If the module is missing after a reboot, `nvidia-smi` on the host fails with `couldn't communicate with the NVIDIA driver`, and `k8-gpu` loses its GPU slots.

### Driver upgrades

Upgrade the host and the container to the same version:

1. On `pve`, run the new `.run` installer with `--dkms` and reboot.
2. In CT 111, run the same version with `--silent --no-kernel-module`.
3. Restart CT 111 and check `nvidia-smi` in both places.

### Rebuild or rejoin the node

To remove the node before a rebuild:

```bash
kubectl drain k8-gpu --ignore-daemonsets --delete-emptydir-data
ssh root@192.168.1.205 /usr/local/bin/k3s-agent-uninstall.sh
kubectl delete node k8-gpu
```

The uninstall script cannot unmount some pod mounts inside the container. Restart CT 111, then run `pct exec 111 -- rm -rf /var/lib/kubelet /run/k3s` on `pve` before the next join.

!!! warning
    Rebuilding `k8-gpu` deletes its `local-path` volumes. `whisperx-asr-service` then downloads and converts its models again on the next start.
