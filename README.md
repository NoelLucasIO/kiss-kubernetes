# KISS Kubernetes

**Keep It Stupid Simple.** Air-gapped Kubernetes on **Fedora Server 45** with Ansible, from one node
to an HA control plane plus workers, as plain playbooks or AAP job templates. No extra layers, no
operators to babysit: one bundle crosses the gap and everything installs from it.

[![ci](https://github.com/NoelLucasIO/kiss-kubernetes/actions/workflows/ci.yml/badge.svg)](https://github.com/NoelLucasIO/kiss-kubernetes/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/NoelLucasIO/kiss-kubernetes/badge)](https://scorecard.dev/viewer/?uri=github.com/NoelLucasIO/kiss-kubernetes)
![Kubernetes 1.37](https://img.shields.io/badge/Kubernetes-1.37.2-326CE5?logo=kubernetes&logoColor=white)
![Fedora Server 45](https://img.shields.io/badge/Fedora_Server-45-51A2DA?logo=fedora&logoColor=white)
![containerd 2.3](https://img.shields.io/badge/containerd-2.3_LTS-575757?logo=containerd&logoColor=white)
![Ansible / AAP](https://img.shields.io/badge/Ansible-AAP-EE0000?logo=ansible&logoColor=white)
![SELinux enforcing](https://img.shields.io/badge/SELinux-enforcing-brightgreen?logo=redhat&logoColor=white)
![ansible-lint production](https://img.shields.io/badge/ansible--lint-production-brightgreen?logo=ansible)
![gitleaks](https://img.shields.io/badge/secrets-gitleaks-blue)
![License: MIT](https://img.shields.io/github/license/NoelLucasIO/kiss-kubernetes)
![Last commit](https://img.shields.io/github/last-commit/NoelLucasIO/kiss-kubernetes)

Author: Noel Lucas · v2.0.0 · 2026-11-29. Supersedes the v1 bash scripts
(`prepare-offline-bundle.sh` / `install-k8s-airgap.sh`, Fedora 43, Kubernetes 1.35).

---

## 🗺️ How it fits together

```mermaid
flowchart LR
  B["🌐 Builder<br/>internet side"] -->|bundle.yml| BUN[("📦 bundle.tar<br/>binaries · images · RPMs")]
  BUN ==>|"🔒 air gap<br/>push or USB"| DEP["⚙️ deploy.yml"]
  HV["🖥️ KVM host"] -->|"provision.yml<br/>kickstart"| NODES
  DEP --> NODES
  subgraph NODES["Fedora Server 45 · SELinux enforcing · firewalld"]
    direction TB
    CP["control planes<br/>1 · 3 · 5"]
    W["workers<br/>0 … N"]
  end
  NODES --- VIP(("API VIP<br/>keepalived"))
  NODES --> V["✅ verify.yml"]
```

**Nothing on the nodes touches the internet.** One internet-connected builder makes a bundle, the
bundle crosses the gap, and every node installs from it.

---

## 📦 What you get

| Component | Version | From |
|---|---|---|
| Fedora Server | 45 | DVD ISO (VMs) or your hosts |
| Kubernetes (kubeadm, kubelet, kubectl) | 1.37.2 | dl.k8s.io, SHA-256 checked |
| containerd | 2.3.7 (LTS branch) | GitHub release, SHA-256 checked |
| runc | 1.5.1 | GitHub release, SHA-256 checked |
| CNI plugins | 1.9.1 | GitHub release, SHA-256 checked |
| crictl | 1.37.0 | GitHub release, SHA-256 checked |
| Flannel | 0.28.9 | pinned release manifest |
| etcd, CoreDNS, pause, kube-* images | whatever kubeadm 1.37.2 asks for | `kubeadm config images list` at bundle time |
| keepalived (API VIP, HA only) | Fedora 45 RPM | bundle repo |

> [!TIP]
> Versions live in `playbooks/roles/k8s/defaults/main.yml`. Change one, rebuild the bundle.
> Image tags are never hardcoded: the bundle carries exactly what that kubeadm and that Flannel
> manifest reference, so they cannot drift apart.

> [!NOTE]
> **Security posture:** SELinux **enforcing**, firewalld **on** with only Kubernetes ports open,
> key-only SSH on the VMs. Set `k8s_selinux_mode: permissive` if you must.

---

## 🧭 Shape: you pick the node count

| `k8s_control_plane_count` | `k8s_worker_count` | Result |
|---|---|---|
| 1 | 0 | single node, schedulable (the v1 behaviour) |
| 1 | N | one control plane (tainted) + N workers |
| 3 or 5 | 0 | HA control plane, all schedulable |
| 3 or 5 | N | HA control plane (tainted) + N workers |

With more than one control plane, `k8s_api_vip` is required. keepalived (unicast VRRP) keeps the
VIP on a control plane whose API server answers `/healthz`; kubeadm's `controlPlaneEndpoint` is the
VIP. Failover, not load balancing.

### 📍 Node addresses (VM mode)

| `k8s_vm_ipam` | Addresses | VIP |
|---|---|---|
| `static` | consecutive from `k8s_vm_ip_start`, control planes first | `k8s_api_vip` |
| `nios` | one Infoblox NIOS host record (A + PTR) per node, `<name>.<k8s_vm_domain>`, from `k8s_nios_network` | `k8s_api_vip`, or blank to allocate `<prefix>-api` |

With `nios`, provision.yml is the only playbook that creates records (first NIOS-free address that
also doesn't answer ping). Every other playbook looks the same names up, so reruns and separate AAP
jobs get the same addresses. vm_destroy.yml deletes the records it made (comment `kiss-kubernetes <cluster>`).
The NIOS password comes from your vault or the AAP credential type **KISS K8s NIOS** that aap-setup.yml creates.

---

## 📜 Playbooks

| Playbook | Runs on | Does |
|---|---|---|
| `bundle.yml` | `kiss_k8s_builder` | downloads and checks everything, writes `kiss-k8s-bundle-v<k8s>.tar` |
| `provision.yml` | `kiss_k8s_hypervisor` | kickstarts the VMs from the Fedora Server DVD ISO |
| `deploy.yml` | nodes | builds or grows the cluster from the bundle |
| `verify.yml` | nodes | end-to-end checks, fails on any FAIL |
| `site.yml` | all | provision + deploy + verify |
| `destroy.yml` | nodes | `kubeadm reset` (`k8s_destroy_purge=true` also removes runtime, binaries, bundle) |
| `vm_destroy.yml` | hypervisor | deletes the VMs and disks (only ones provision.yml tagged) |
| `aap-setup.yml` | localhost | creates the AAP job templates and surveys |

---

## 🚀 Quick start

<details open>
<summary><b>💻 CLI</b></summary>

```bash
cp inventory.example.yml inventory.yml   # builder + hypervisor
cp vars.example.yml vars.yml             # counts, IPs, ISO, SSH key
ansible-galaxy collection install -r collections/requirements.yml

ansible-playbook playbooks/bundle.yml -e @vars.yml   # on the connected side
ansible-playbook playbooks/site.yml   -e @vars.yml   # VMs, cluster, checks
```

Your own hosts instead of VMs: list them under `kiss_k8s_control` / `kiss_k8s_workers` in
`inventory.yml`, leave `k8s_vm_ip_start` blank, run `deploy.yml` then `verify.yml`.

Growing the cluster: raise `k8s_worker_count`, rerun `site.yml`. Existing VMs and members are left
alone; new ones are created and joined.
</details>

<details>
<summary><b>⚙️ AAP</b></summary>

1. Create a project from this repo (AAP installs `collections/requirements.yml` on sync).
2. Inventory groups `kiss_k8s_builder` and `kiss_k8s_hypervisor`; a machine credential whose
   public key you give as `k8s_vm_ssh_pubkey`.
3. `ansible-playbook playbooks/aap-setup.yml -e @aap.local.yml`, which creates
   **KISS K8s bundle / cluster / deploy / verify / reset / VM destroy** with surveys.
4. Launch **KISS K8s bundle**, then **KISS K8s cluster**.

The node list is computed from the counts and the first IP every run, so verify, reset and
VM destroy work as separate jobs without a saved inventory.
</details>

---

## 🔧 Under the hood

<details>
<summary><b>📦 The bundle</b></summary>

```
kiss-k8s-bundle-v1.37.2/
  bin/         kubeadm kubelet kubectl
  archives/    containerd, runc, CNI plugins, crictl
  images/      docker-archive tarballs, imported with ctr
  manifests/   kube-flannel.yml
  rpms/        k8s_rpms + all dependencies (--alldeps), with repodata
  bundle-manifest.json   versions, file map, image list, pause image
  SHA256SUMS             every file; deploy.yml checks it on every node
```

Delivery (`k8s_bundle_mode`):

* **push** (default): the controller copies the archive to each node. In AAP set
  `k8s_bundle_fetch_from` to the builder and the archive is fetched first.
* **prestaged**: you put the archive at `/var/tmp/kiss-k8s-bundle-v<k8s>.tar` on each node
  (USB, media, scp); deploy.yml extracts and checks it.

RPMs install from the bundle's repo only (`dnf --repo=kiss-k8s`), still GPG-checked against the
Fedora keys already on the node.
</details>

<details>
<summary><b>🛠️ What deploy.yml does on a node</b></summary>

1. Preflight: Fedora 45 x86_64, cgroup v2, CPU/RAM, node name, advertise address on the host.
2. Bundle: stage, extract, `sha256sum --check`, read the manifest.
3. Packages from the bundle repo.
4. Host: zram swap off (Fedora's swap is zram, not fstab), `overlay` + `br_netfilter`, sysctls.
   No default route (true airgap)? A route for the Service CIDR is added, or host-network pods
   (flannel, kube-proxy) can't reach the API's Service IP.
5. Runtime: containerd/runc/CNI/crictl/kube binaries in `/usr/local`, containerd config v3 with
   `SystemdCgroup`, SELinux on, and the sandbox image pinned to the bundle's pause tag.
6. SELinux: `container-selinux` policy plus local file contexts: `container_runtime_exec_t` for
   the upstream containerd/runc binaries; `container_file_t` for `/var/lib/etcd`, `/opt/cni`,
   `/etc/cni`, `/run/flannel`, `/run/xtables.lock` (paths containers write), all pre-created and relabeled.
   kubeadm's four control-plane static pods run as `spc_t` (kubeadm `patches:`), because `container_t`
   may not read `/etc/kubernetes` (`kubernetes_file_t`); every other pod stays in `container_t`.
7. firewalld: 10250, 10256, 8472/udp, 30000-32767 on all nodes; 6443, 2379-2380, 10257, 10259 and
   VRRP on control planes; pod/Service CIDRs and `cni0`/`flannel.1` in the trusted zone.
8. Images imported into containerd; kubeadm runs with `imagePullPolicy: Never`, so a missing image fails fast.
9. First control plane: `kubeadm init` (v1beta4 config), Flannel with `k8s_pod_cidr`. The others
   join one at a time (etcd), workers in parallel. Join tokens are short-lived, never logged and
   deleted from disk after use.
</details>

<details>
<summary><b>✅ What verify.yml checks</b></summary>

Per node: swap off, SELinux mode, firewalld, containerd and kubelet active, forwarding sysctls,
**no AVC denials since boot**. Cluster: every node Ready, control-plane/kube-proxy/CoreDNS/Flannel pods
Ready, `/readyz` on the API endpoint (the VIP in HA), and an `nslookup` from a pod through the
Service IP to CoreDNS.
</details>

---

## 🧪 Tested

2026-11-29, end to end on a KVM host (Fedora 44 as builder, hypervisor and controller, libvirt as a
non-root user): bundle → provision → deploy → verify, 3 VMs each control plane + worker, NIOS addresses,
**no default route** (true airgap), SELinux enforcing, firewalld on.

| Check | Result |
|---|---|
| verify.yml | ✅ 31/31 checks pass, **0 AVC denials** on every node |
| Idempotency | ✅ a second deploy.yml run reports `changed=0` on every node |
| HA failover | ✅ with cp1's API server stopped, the VIP moved to cp2 within ~25 s and `/readyz` on the VIP kept answering; it moved back when cp1 recovered |

> [!IMPORTANT]
> **Give the nodes a DNS server** (`k8s_vm_dns`) even when airgapped: CoreDNS forwards to the
> node's resolvers and fails without one.

<details>
<summary><b>Airgap notes learned the hard way</b> (all handled by the playbooks)</summary>

* Fedora 45 keeps its RPM keys in `/usr/share/pki/rpm-gpg`.
* Flannel and `kubeadm init phase upload-certs` both need help without a default route.
* kubeadm's control-plane pods need `spc_t` under SELinux.
</details>

---

## 🔁 Changes from v1 (Feb 2026 scripts)

* Fedora 43 → 45, Kubernetes 1.35.0 → 1.37.2, containerd 2.2.1 → 2.3.7, CNI 1.6.2 → 1.9.1, Flannel 0.27.4 → 0.28.9.
* New: multi-node and HA, VM provisioning, SELinux enforcing + firewalld, AAP job templates.

<details>
<summary><b>Fixed from v1</b></summary>

* CNI plugins were downloaded but never installed to `/opt/cni/bin`.
* `crictl` (needed by kubeadm preflight) was missing.
* etcd/pause tags didn't match kubeadm's.
* The Flannel manifest came from `latest` (and Flannel images have since moved to ghcr.io).
* Swap returned on reboot (zram).
* `dnf download --resolve` skipped dependencies installed on the builder.
* kubeadm config was `v1beta3`.
* The DNS test ran `nslookup` in the pause image (no shell).
* Downloads were never checksum-verified.
</details>

---

## 🛡️ Guard rails

> [!IMPORTANT]
> - **gitleaks** scans the full git history in CI and runs as a pre-commit hook.
> - **ansible-lint** (production profile) and a syntax check of every playbook run on every push.

```bash
pipx install pre-commit && pre-commit install
```

---

## 📄 License

[MIT](LICENSE)
