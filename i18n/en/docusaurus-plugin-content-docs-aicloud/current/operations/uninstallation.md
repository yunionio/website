---
sidebar_position: 25
edition: ce
---

# Uninstallation

Depending on the installation method, the uninstallation methods vary as follows.

## Ocboot Installation {#ocboot}

Ocboot quick installation refers to installing a K3s or Kubernetes cluster on a server in an All in One manner, and then deploying the AI Cloud platform in the cluster.

Therefore, uninstalling AI Cloud only requires uninstalling the installed K3s or Kubernetes cluster and the related packages installed on the server.

The following uninstallation flow is common to both containerized and non-containerized Open vSwitch — the only difference is removing openvswitch (see below):

### Before uninstalling: migrate the br0 IP back to the physical NIC (avoid disconnection)

hostman creates the OVS bridge **br0** at startup, adds the management NIC to br0, and migrates the host IP and default route from the NIC to br0. If OVS is uninstalled/stopped while br0 still exists — in a containerized deployment, uninstalling k3s deletes the OVS Pods; in a non-containerized deployment, removing the openvswitch package stops the openvswitch service — the kernel br0 remains (the NIC is still a br0 port, and br0 still holds the IP and default route); after about 30 seconds, OVS forwarding silently breaks and the host is disconnected. The NIC name is also not necessarily eth0 (it could be ens192, enp3s0, etc., or there could be two NICs). Therefore, migrate the IP back to the NIC before uninstalling:

(1) Check the physical NICs attached to br0 (the NIC name is not necessarily eth0 — it could be ens192, enp3s0, etc.; with two NICs, multiple entries are listed):

```bash
$ ovs-vsctl list-ports br0
eth0
```

(2) Record the IP and default route on br0:

```bash
$ ip addr show br0
$ ip route show | grep default
```

(3) Detach the NICs from br0 one by one, and delete br0:

```bash
$ ovs-vsctl -- --if-exists del-port br0 eth0
$ ovs-vsctl -- --if-exists del-br br0
```

(4) Migrate the IP back to the physical NIC and hand it back to networkd:

```bash
$ ip link set eth0 up
$ ip addr add 192.168.123.79/24 dev eth0           # IP/mask recorded in step (2)
$ ip route add default via 192.168.123.1 dev eth0  # gateway recorded in step (2)
$ netplan apply                                    # Ubuntu; on CentOS use ifup eth0 / nmcli con up eth0
```

> There is a 1–2 second network blip between `del-br` and the NIC getting its IP back, which is normal; `netplan apply` reuses the same DHCP lease and causes no additional blip.
>
> Where the `ovs-vsctl` command comes from: in a **containerized (v4.0 and later)** deployment it is a symlink to `/opt/yunion/bin/ovs.sh` (which uses k3s to run ovs commands inside the openvswitch container image), so it must be run before uninstalling k3s; in a **non-containerized (package installation)** deployment it is a native command on the host, so it must be run before removing the openvswitch package (stopping the openvswitch service).

### Uninstall the cluster and clean up the data

import OcbootUninstall from '@site/src/components/OcbootUninstall'

<OcbootUninstall />

Uninstall GPU drivers (optional):

```bash
# Check installed NVIDIA packages
$ rpm -qa | grep nvidia
# or
$ dpkg -l | grep nvidia

# Uninstall NVIDIA drivers (CentOS/OpenEuler example)
$ yum -y remove nvidia-driver* cuda*
```

Uninstall database (CentOS/OpenEuler example):

```bash
$ yum -y remove mariadb*
$ rm -rf /var/lib/mysql  # To keep original data, run: mv -f /var/lib/mysql /var/lib/mysql.$(date +"%Y%m%d-%H%M").bak
$ rm -rf /etc/my.conf
```

Clean up model data (optional):

```bash
# If you no longer need the downloaded model files
$ rm -rf /opt/cloud/workspace/llm_models
```

### Remove openvswitch

**Containerized Open vSwitch (v4.0 and later)**: ovsdb-server, ovs-vswitchd, ovn-controller, and sdnagent run as containers (DaemonSet Pods in the onecloud namespace), and openvswitch is no longer installed on the host as a package — just clean up the remnants (no `yum remove`/`apt remove` needed):

```bash
$ rm -rf /etc/openvswitch/*
$ rm -rf /var/run/openvswitch/* /var/log/openvswitch/*
$ rm -f /usr/local/bin/ovs-vsctl /usr/local/bin/ovs-ofctl /usr/local/bin/ovs-appctl
$ rm -f /opt/yunion/bin/ovs.sh
```

**Non-containerized Open vSwitch (package installation)**: openvswitch runs as a package — remove the package:

```bash
$ systemctl disable --now openvswitch
$ yum -y remove openvswitch-*
$ rm -rf /etc/openvswitch
```

> After removal, the kernel may still have orphaned bridges such as brlocal/brvpc/breip/brtap without any ports (no IP conflicts, no impact on the network); they disappear automatically after a reboot.

### Disconnection behavior and recovery when the IP was not migrated back

If the IP was not migrated back to the NIC before uninstalling (or the host is already disconnected), the behavior and recovery are as follows:

- After the OVS datapath is stopped (containerized: running `k3s-uninstall.sh` deletes the OVS/OVN/sdnagent Pods; non-containerized: removing the openvswitch package stops the openvswitch service), **the kernel OVS bridge br0 remains** (eth0 is still a port of br0, and br0 still holds the IP and default route), so the network keeps working for a short while.
- After about 30 seconds, since ovs-vswitchd/ovsdb-server/sdnagent have all stopped and no process maintains the datapath anymore, **OVS forwarding silently breaks**: ARP packets can no longer cross the bridge (the host's ARP requests don't reach the external network, and ARP requests for the host IP from outside don't reach the host's protocol stack), the host fails to resolve the gateway via ARP, and the **network is disconnected**. At this point the host's IP stack is still alive (br0 still holds the IP), but it is no longer reachable from outside, and **there are no link/networkd/DHCP/journal logs** — a silent disconnection.
- Therefore, you need to **reboot the host to restore the network**: after the reboot, the kernel OVS state is cleared, eth0 is released from br0, and netplan/DHCP reconfigures the address on eth0, restoring the network.
- If the host is a remote machine and you cannot SSH in after the disconnection, reboot it via IPMI/out-of-band management/console.