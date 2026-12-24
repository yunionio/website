---
sidebar_position: 25
edition: ce
---

# 卸载

根据平台安装方式，卸载方式各有不同，方式如下。

## Ocboot 安装 {#ocboot}

Ocboot 快速安装是指以 All in One 的方式，在服务器上安装了一个 K3s 或者 Kubernets 集群，进而在集群中部署了 AI Cloud 平台。

因此卸载 AI Cloud 只需要卸载安装的 K3s 或者 Kubernetes 集群，以及在服务器上安装的相关包。

以下卸载流程对容器化和非容器化 Open vSwitch 通用，仅在卸载 openvswitch 时有差异：

### 卸载前：将 br0 的 IP 迁回物理网卡（避免断网）

hostman 启动时会创建 OVS 网桥 **br0**，将管理网卡加入 br0，并把宿主机 IP 和默认路由从网卡迁移到 br0 上。如果带着 br0 就卸载/停止 OVS——容器化部署是卸载 k3s 删除 OVS Pod，非容器化部署是卸载 openvswitch 软件包（停止 openvswitch 服务）——内核中的 br0 会残留（网卡仍是 br0 端口，br0 上仍保留 IP 和默认路由），约 30 秒后 OVS 转发静默失效，宿主机断网。网卡名也不一定叫 eth0（可能是 ens192、enp3s0 等，也可能是双网卡）。因此推荐在卸载前将网卡从 br0 摘下、删除 br0，并把 IP 迁回网卡：

（1）查看 br0 上挂着的物理网卡（网卡名不一定是 eth0，也可能是 ens192、enp3s0 等；双网卡时会列出多个）：

```bash
$ ovs-vsctl list-ports br0
eth0
```

（2）记录 br0 上的 IP 和默认路由：

```bash
$ ip addr show br0
$ ip route show | grep default
```

（3）将网卡逐个从 br0 上摘下，并删除 br0：

```bash
$ ovs-vsctl -- --if-exists del-port br0 eth0
$ ovs-vsctl -- --if-exists del-br br0
```

（4）将 IP 迁回物理网卡，并交还给 networkd 管理：

```bash
$ ip link set eth0 up
$ ip addr add 192.168.123.79/24 dev eth0           # 第（2）步记录的 IP/掩码
$ ip route add default via 192.168.123.1 dev eth0  # 第（2）步记录的网关
$ netplan apply                                    # Ubuntu；CentOS 用 ifup eth0 / nmcli con up eth0
```

> `del-br` 到网卡拿回 IP 之间会有 1～2 秒的网络闪断，属正常现象；`netplan apply` 会复用同一个 DHCP 租约，不会再产生额外闪断。
>
> `ovs-vsctl` 命令的来源：**容器化（v4.0 及以上）**下是指向 `/opt/yunion/bin/ovs.sh` 的软链接（借助 k3s 在 openvswitch 容器镜像内执行 ovs 命令），须在卸载 k3s 之前执行；**非容器化（软件包安装）**下是宿主机上的原生命令，须在卸载 openvswitch 软件包（停止 openvswitch 服务）之前执行。

### 卸载集群并清理数据

import OcbootUninstall from '@site/src/components/OcbootUninstall'

<OcbootUninstall />

卸载 GPU 驱动（可选）：

```bash
# 查看已安装的 NVIDIA 包
$ rpm -qa | grep nvidia
# 或
$ dpkg -l | grep nvidia

# 卸载 NVIDIA 驱动（以 CentOS/OpenEuler 举例）
$ yum -y remove nvidia-driver* cuda*
```

卸载数据库（以 CentOS/OpenEuler 举例）：

```bash
$ yum -y remove mariadb*
$ rm -rf /var/lib/mysql  # 保留原始数据执行 mv -f /var/lib/mysql /var/lib/mysql.$(date +"%Y%m%d-%H%M").bak
$ rm -rf /etc/my.conf
```

清理模型数据（可选）：

```bash
# 如不再需要已下载的模型文件
$ rm -rf /opt/cloud/workspace/llm_models
```

### 卸载 openvswitch

**容器化 Open vSwitch（v4.0 及以上）**：ovsdb-server、ovs-vswitchd、ovn-controller、sdnagent 以容器方式运行（onecloud 命名空间下的 DaemonSet Pod），宿主机上不再通过软件包安装 openvswitch，清理残留即可（无需 `yum remove`/`apt remove`）：

```bash
$ rm -rf /etc/openvswitch/*
$ rm -rf /var/run/openvswitch/* /var/log/openvswitch/*
$ rm -f /usr/local/bin/ovs-vsctl /usr/local/bin/ovs-ofctl /usr/local/bin/ovs-appctl
$ rm -f /opt/yunion/bin/ovs.sh
```

**非容器化 Open vSwitch（软件包安装）**：openvswitch 以软件包方式运行，卸载软件包：

```bash
$ systemctl disable --now openvswitch
$ yum -y remove openvswitch-*
$ rm -rf /etc/openvswitch
```

> 卸载后内核中可能仍残留 brlocal/brvpc/breip/brtap 等没有端口的孤儿网桥（无 IP 冲突、不影响网络），重启后自动消失。

### 未迁回 IP 时的断网表现和恢复方式

如果卸载前没有将 IP 迁回网卡（或宿主机已经断网），表现和恢复方式如下：

- 卸载 OVS 数据面后（容器化部署：执行 `k3s-uninstall.sh`，OVS/OVN/sdnagent 等 Pod 被删除；非容器化部署：卸载 openvswitch 软件包，openvswitch 服务停止），**内核中的 OVS 网桥 br0 会残留**（eth0 仍是 br0 的端口，br0 上仍保留 IP 和默认路由），网络会短暂继续工作。
- 约 30 秒后，由于 ovs-vswitchd/ovsdb-server/sdnagent 都已停止、没有进程再维护数据面，**OVS 转发静默失效**：ARP 报文无法再穿过网桥（宿主机发出的 ARP 请求到不了外部网络，外部发给宿主机 IP 的 ARP 请求到不了宿主机协议栈），宿主机 ARP 解析网关失败而**断网**。此时宿主机 IP 栈仍然存活（br0 仍保留 IP），但外部已无法访问，且**没有任何 link/networkd/DHCP/journal 日志**，属于静默断网。
- 因此需要**重启宿主机来恢复网络**：重启后内核 OVS 状态被清空，eth0 从 br0 释放，netplan/DHCP 重新在 eth0 上配置地址，网络恢复。
- 如果宿主机是远程机器、断网后无法 SSH 登录，可通过 IPMI/带外管理/控制台重启。