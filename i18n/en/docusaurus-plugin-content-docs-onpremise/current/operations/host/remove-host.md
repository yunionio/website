---
edition: ce
sidebar_position: 22
---

# Remove Private Cloud Compute Node

If you need to remove a compute node (host) from the private cloud, you need to execute the following steps to ensure a compute node is cleanly removed.

1. Migrate all virtual machines on this host away. Ensure there are no virtual machines on this host, and no disks in the local storage on this host

2. Delete host record. You can operate in the Web frontend, or execute climc command on the control node

```bash
$ climc host-delete <host_id>
```

Note: If host record deletion fails, the possible reason is that there are still uncleaned virtual machines on the host, or the host's local storage has uncleaned disks. When this happens, you can use the climc container's `clean_host.sh` script to automatically clean residual virtual machines and local disks on this host, and delete the host's database record

```bash
$ kubectl exec -ti -n onecloud $(kubectl get pods -n onecloud | grep climc | awk '{print $1}') sh # Enter climc container to execute the following command
$ cd /opt/yunion/scripts/tools/
$ ./clean_host.sh <host_id>
```

3. Migrate the br0 IP back to the physical NIC (to avoid disconnection)

> Applies to both containerized and non-containerized Open vSwitch: the mechanism by which hostman creates br0 and migrates the IP is the same, and the migration steps are the same — the only difference is where the `ovs-vsctl` command comes from (see below).

hostman creates the OVS bridge **br0** at startup, adds the management NIC to br0, and migrates the host IP and default route from the NIC to br0. If OVS is stopped while br0 still exists — in a containerized deployment, uninstalling k3s deletes the OVS Pods; in a non-containerized deployment, stopping the openvswitch service (step 4) or removing the package — the kernel br0 remains (the NIC is still a br0 port, and br0 still holds the IP and default route); after about 30 seconds, OVS forwarding silently breaks and the host is disconnected. The NIC name is also not necessarily eth0 (it could be ens192, enp3s0, etc., or there could be two NICs).

Therefore, before stopping OVS, detach the NIC from br0, delete br0, and migrate the IP back to the NIC, so that nothing downstream causes a disconnection. Where the `ovs-vsctl` command comes from:

- **Containerized (v4.0 and later)**: `ovs-vsctl` and similar commands are symlinks to `/opt/yunion/bin/ovs.sh` (which uses k3s to run ovs commands inside the openvswitch container image), so this step must be done while k3s is still running (before uninstalling k3s in step 5).
- **Non-containerized (package installation)**: `ovs-vsctl` is a native command on the host and does not depend on k3s — it just needs to be run before stopping the openvswitch service in step 4.

(1) Check the physical NICs attached to br0:

```bash
$ ovs-vsctl list-ports br0
eth0
```

The output lists the physical NICs that hostman added to br0 (the NIC name is not necessarily eth0; if two NICs are both added to br0, multiple entries are listed).

(2) Record the IP and default route on br0 (used later to restore them on the NIC):

```bash
$ ip addr show br0
$ ip route show | grep default
```

(3) Detach the NICs from br0 one by one, and delete br0:

```bash
$ ovs-vsctl -- --if-exists del-port br0 eth0
$ ovs-vsctl -- --if-exists del-br br0
```

(4) Migrate the IP back to the physical NIC:

```bash
$ ip link set eth0 up
$ ip addr add 192.168.123.79/24 dev eth0           # IP/mask recorded in step (2)
$ ip route add default via 192.168.123.1 dev eth0  # gateway recorded in step (2)
$ netplan apply                                    # Ubuntu: hand it back to networkd
```

On CentOS, use `ifup eth0` or `nmcli con up eth0` instead of `netplan apply`.

> **Notes**:
> - There is a 1–2 second network blip between `del-br` and the NIC getting its IP back, which is normal; `netplan apply` reuses the same DHCP lease and causes no additional blip.
> - Two NICs: `list-ports br0` lists all NIC ports of br0 — run `del-port` for each one; NICs not on br0 are unaffected.
> - Verify afterwards: `ip -br a` shows the NIC holding the IP, `ip r` shows the default route on the NIC, and `ovs-vsctl list-br` no longer lists br0.
> - Between this step and stopping OVS, try not to restart hostman (the default-host Pod in a containerized deployment) — when hostman restarts, it recreates br0 and migrates the IP back to br0.
> - After this step, neither stopping OVS nor uninstalling k3s causes a disconnection.

4. Delete the node's chassis record in ovn

First, stop the openvswitch service on this host and clean the /etc/openvswitch directory:

```bash
$ systemctl stop openvswitch
$ rm -fr /etc/openvswitch/*
```

Second, execute on the control node:

```bash
$ kubectl -n onecloud exec -it default-ovn-north-xxxxx /bin/sh # Enter ovn-northd container to execute the following command
/ $ ovn-sbctl show # Find the chassis id corresponding to this host, confirm through hostname and ip
...
Chassis "e6268b2e-4311-4f6d-a6e2-ddd09f49beef"
    hostname: taishan
    Encap geneve
        ip: "192.168.222.60"
        options: {csum="true"}
...
/ $ ovn-sbctl chassis-del <chassis_id>
```

> **Containerized Open vSwitch (v4.0 and later)**: openvswitch/ovn-controller/sdnagent run as Pods, and there is no openvswitch service on the host, so `systemctl stop openvswitch` is not needed — just clean up `/etc/openvswitch/*` directly. Note when cleaning up the chassis record: **as long as ovn-controller on this host is still running, a chassis deleted with `ovn-sbctl chassis-del` will be re-registered within seconds**. Therefore, you need to stop the OVS/OVN Pods on this host first (run `systemctl stop k3s` on the host to stop them temporarily, or proceed directly to step 5 to uninstall k3s and let all Pods exit), then run `chassis-del` on the control node. If you have already migrated the IP back to the NIC in step 3, br0 has been deleted, so stopping the Pods, chassis-del, and the k3s uninstall all proceed without any disconnection.

5. Clean kubelet environment on this host. Execute on this host:

import OcbootUninstall from '@site/src/components/OcbootUninstall'

<OcbootUninstall />

> **Note (containerized Open vSwitch disconnection)**: If step 3 was not performed (migrating the br0 IP back to the physical NIC), then after running `k3s-uninstall.sh`, the OVS Pods are deleted but the kernel OVS bridge br0 remains (the NIC is still a br0 port, and br0 still holds the IP and default route), so the network keeps working for a short while; after about 30 seconds, OVS forwarding silently breaks and the host is disconnected (the host's IP stack is still alive but unreachable from outside, with no logs at all). You need to **reboot the host** to restore the network (after the reboot, netplan/DHCP reconfigures the address on the NIC); for a remote machine, reboot it via IPMI/out-of-band management/console. If step 3 was performed, br0 has been deleted and the IP is on the NIC, so there is no disconnection during the whole uninstall and no reboot is needed. For cleaning up containerized openvswitch remnants, see [Uninstallation](../platform-issues/uninstallation#ocboot).

6. Delete the cluster node information corresponding to this host. Execute on the control node:

```bash
$ kubectl get nodes # Find the k8s node name of this node
$ kubectl delete node <node_name>
```