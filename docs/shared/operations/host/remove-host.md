---
edition: ce
sidebar_position: 22
---

# 下线计算节点

如果需要将一个计算节点（宿主机）下线，需要执行以下步骤确保一个计算节点干净下线。

1. 将该宿主机上的虚拟机/容器全部迁移走。确保该宿主机上没有虚拟机/容器，该宿主机上的本地存储没有磁盘

2. 删除宿主机记录，可以在Web前端操作，或者在控制节点执行 climc 命令

```bash
$ climc host-delete <host_id>
```

注意：如果删除宿主机记录失败，可能的原因是宿主机上还有未清理的虚拟机/容器，或者宿主机的本地存储有未清理的磁盘。发生这个情况时，可以通过 climc 容器的 `clean_host.sh` 脚本自动清理该宿主机上残留的虚拟机/容器和本地磁盘，并且删除宿主机的数据库记录

```bash
$ kubectl exec -ti -n onecloud $(kubectl get pods -n onecloud | grep climc | awk '{print $1}') sh # 进入climc容器执行如下命令
$ cd /opt/yunion/scripts/tools/
$ ./clean_host.sh <host_id>
```

3. 将 br0 的 IP 迁回物理网卡（避免断网）

> 容器化和非容器化 Open vSwitch 都适用：hostman 创建 br0、迁移 IP 的机制相同，迁回步骤也相同，区别只在 `ovs-vsctl` 命令的来源（见下文）。

hostman 启动时会创建 OVS 网桥 **br0**，将管理网卡加入 br0，并把宿主机 IP 和默认路由从网卡迁移到 br0 上。如果带着 br0 就停止 OVS——容器化部署是卸载 k3s 删除 OVS Pod，非容器化部署是停止 openvswitch 服务（第 4 步）或卸载软件包——内核中的 br0 会残留（网卡仍是 br0 端口，br0 上仍保留 IP 和默认路由），约 30 秒后 OVS 转发静默失效，宿主机断网。网卡名也不一定叫 eth0（可能是 ens192、enp3s0 等，也可能是双网卡）。

因此，在停止 OVS 之前，先把网卡从 br0 上摘下来、删除 br0，并将 IP 迁回网卡，这样后续全程不断网。`ovs-vsctl` 命令的来源：

- **容器化（v4.0 及以上）**：`ovs-vsctl` 等命令是指向 `/opt/yunion/bin/ovs.sh` 的软链接（借助 k3s 在 openvswitch 容器镜像内执行 ovs 命令），所以本步骤必须在 k3s 还在运行时执行（即第 5 步卸载 k3s 之前）。
- **非容器化（软件包安装）**：`ovs-vsctl` 是宿主机上的原生命令，不依赖 k3s，在第 4 步停止 openvswitch 服务之前执行即可。

（1）查看 br0 上挂着的物理网卡：

```bash
$ ovs-vsctl list-ports br0
eth0
```

输出即 hostman 加入 br0 的物理网卡（网卡名不一定是 eth0；双网卡且都加入 br0 时会列出多个）。

（2）记录 br0 上的 IP 和默认路由（稍后迁回网卡时使用）：

```bash
$ ip addr show br0
$ ip route show | grep default
```

（3）将网卡逐个从 br0 上摘下，并删除 br0：

```bash
$ ovs-vsctl -- --if-exists del-port br0 eth0
$ ovs-vsctl -- --if-exists del-br br0
```

（4）将 IP 迁回物理网卡：

```bash
$ ip link set eth0 up
$ ip addr add 192.168.123.79/24 dev eth0           # 第（2）步记录的 IP/掩码
$ ip route add default via 192.168.123.1 dev eth0  # 第（2）步记录的网关
$ netplan apply                                    # Ubuntu：交还给 networkd 管理
```

CentOS 用 `ifup eth0` 或 `nmcli con up eth0` 代替 `netplan apply`。

> **说明**：
> - `del-br` 到网卡拿回 IP 之间会有 1～2 秒的网络闪断，属正常现象；`netplan apply` 会复用同一个 DHCP 租约，不会再产生额外闪断。
> - 双网卡：`list-ports br0` 会列出 br0 的所有网卡端口，逐个执行 `del-port` 即可；不在 br0 上的网卡不受影响。
> - 完成后验证：`ip -br a` 显示网卡持有 IP，`ip r` 显示默认路由在网卡上，`ovs-vsctl list-br` 中不再有 br0。
> - 本步骤完成到停止 OVS 之间，尽量不要重启 hostman（容器化部署下为 default-host Pod），hostman 重启时会重建 br0 并把 IP 迁回 br0。
> - 完成本步骤后，后续停止 OVS、卸载 k3s 都不会再断网。

4. 删除该节点在ovn中的chassis记录

首先，停止该宿主机上的openvswitch服务，清理 /etc/openvswitch 目录：

```bash
$ systemctl stop openvswitch
$ rm -fr /etc/openvswitch/*
```

其次，在控制节点执行：

```bash
$ kubectl -n onecloud exec -it default-ovn-north-xxxxx /bin/sh # 进入ovn-northd容器执行以下命令
/ $ ovn-sbctl show # 找到该宿主机对应的chassis id，通过hostname和ip确认
...
Chassis "e6268b2e-4311-4f6d-a6e2-ddd09f49beef"
    hostname: taishan
    Encap geneve
        ip: "192.168.222.60"
        options: {csum="true"}
...
/ $ ovn-sbctl chassis-del <chassis_id>
```

> **容器化 Open vSwitch（v4.0 及以上）**：openvswitch/ovn-controller/sdnagent 以 Pod 方式运行，宿主机上没有 openvswitch 服务，无需 `systemctl stop openvswitch`，直接清理 `/etc/openvswitch/*` 即可。清理 chassis 记录时注意：**只要该宿主机的 ovn-controller 还在运行，`ovn-sbctl chassis-del` 删除的 chassis 会在数秒内被重新注册**。因此需要先停掉该宿主机上的 OVS/OVN Pod（可在宿主机上执行 `systemctl stop k3s` 临时停止，或者直接先执行第 5 步卸载 k3s 让 Pod 全部退出），再在控制节点执行 `chassis-del`。若已按第 3 步将 IP 迁回网卡，br0 已删除，停 Pod、chassis-del、卸载 k3s 全程都不会断网。

5. 在该宿主机上清理kubelet环境，在该宿主机上执行：

import OcbootUninstall from '@site/src/components/OcbootUninstall'

<OcbootUninstall />

> **注意（容器化 Open vSwitch 断网）**：如果下线前没有执行第 3 步（将 br0 的 IP 迁回物理网卡），那么执行 `k3s-uninstall.sh` 后，OVS Pod 被删除，但内核中的 OVS 网桥 br0 会残留（网卡仍是 br0 端口，br0 上仍保留 IP 和默认路由），网络会短暂继续工作；约 30 秒后 OVS 转发静默失效，宿主机断网（宿主机 IP 栈仍存活但外部无法访问，且没有任何日志）。需要**重启宿主机**恢复网络（重启后 netplan/DHCP 重新在网卡上配置地址）；远程机器可通过 IPMI/带外管理/控制台重启。若已执行第 3 步，br0 已删除、IP 在网卡上，卸载全程不会断网，也无需重启。容器化 openvswitch 的残留清理详见[卸载平台](../platform-issues/uninstallation#ocboot)。

6. 删除该宿主机对应的集群节点信息，在控制节点执行：

```bash
$ kubectl get nodes # 查找该节点的k8s node名称
$ kubectl delete node <node_name>
```