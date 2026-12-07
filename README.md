# DPD 加速系统（dpd-fw）

**DPD = Dynamic Packet Datapath（动态报文数据面）。当前产品形态是一个通用内核模块 `dpd_kmod`：不依赖 XDP/AF_XDP/DPDK，不挂 TC 快路径，任何普通 NIC 都能用。**

## 1. 它是什么

- **按流加速**：每条流的前若干包走完整协议栈（conntrack/fw4/代理都看得到），
  之后由 `NF_INET_POST_ROUTING` 从 conntrack 学习五元组与 NAT 绑定，
  在 `NF_NETDEV_INGRESS` 上直接改写 NAT/TTL/校验和并 `dev_queue_xmit()`，
  返回 `NF_STOLEN`。
- **通用**：只用到驱动本来就会产生的 `skb`，没有 XDP/驱动/firmware 依赖；
  x86 与 ARM 同一份代码。
- **不接管策略**：NAT、防火墙、代理仍归 fw4 与 honk。DPD 只加速已经由它们
  建立好的 IPv4 TCP/UDP 流；首个包永远走栈，策略判断一次不少。

## 2. 架构

```
控制面   /etc/config/dpd_kmod + /etc/init.d/dpd-kmod + iface hotplug
         dpdctl（status/flush/delete；/proc/net/dpd_kmod）
数据面   dpd_kmod.ko
         NF_INET_POST_ROUTING  → 从 conntrack 学习 original/reply + NAT 绑定
         NF_NETDEV_INGRESS     → 命中后 inline NAT + TTL + checksum，直接发送
策略面   fw4（NAT/防火墙）、honk（透明代理）、mwan/策略路由
```

流表按 CPU 分片、每核独立查询；一条流会写入所有 CPU 分片（RSS 迁移安全）。
每个分片有按 RAM 自适应的硬上限、最老条目淘汰和学习限速，SYN/UDP 洪水下
内存有界。模块参数：`lan_ifnames`、`wan_ifname`、`wan_ifname2`、
`dpd_prime`、`dpd_slow_mark`、`dpd_shard_max`、`dpd_learn_rate`。

## 3. 镜像内容

保留：

| 包 | 作用 |
|---|---|
| `kmod-dpd-kmod` | 内核快路径 |
| `dpd-ctl` | `dpdctl` + 开机/热插拔加载脚本 |
| `honk` / `dpd-honk` | 透明代理与编排（可选，默认关闭） |
| `dpd-wan` / `luci-app-dpd-wan` | 一键多 WAN（负载均衡 / 主备） |
| `router-qos` / `router-dns` / `router-tuning` | CAKE、SmartDNS、调优 |

镜像只保留 DPD 数据面与控制面；NAT/防火墙归 fw4，多 WAN 由 `dpd-wan`/LuCI 一键配置（balance/failover），DPD 用 `wan_ifname2` 跟随。

## 4. 性能提升（最终发布，2026-12-07）

| 场景 | 基线 | dpd-kmod | 提升 |
|---|---:|---:|---:|
| 1G/64B，cake（生产默认 qdisc） | fw4 offload 173.1k pps | 337k pps | **+95%** |
| 1G/64B，mq（8 个 fq 叶子） | fw4 offload 612.5k pps | 1.177M pps | **+92%** |
| 1G/64B，mq vs stock fw4 | stock 670.6k pps | 1.177M pps | **+75.6%** |
| 1G/64B，mq + r8 热流缓存 | fw4 offload 612.5k pps | **1.10–1.14M pps @ 9.7–11.7% CPU** | +80–86% |
| 1G/64B，mq + per-queue cake | 单 cake 337k pps | **1.02–1.07M pps @ 19.5% CPU** | ~3x（保留 AQM） |
| 10G/9000 MTU 单流 | fw4 9258 Mbit/s | 9365 Mbit/s | +1.2% |
| PPPoE（发布镜像，20MB） | — | 355 MB/s，hits=2497 | — |
| 真实 PPPoE 拨号（10.1.18.0/24 池） | — | **10.1.18.240/.241，MTU 1492，1464B DF 通、1465B 不通，MSS 1440，30MB TCP 536 Mbit/s** | — |
| 第二 WAN（`wan_ifname2`，20MB） | — | 1.64 GB/s，hits=787 | — |

- 快路径命中率 99.95%；r7 mq 下 16.3% CPU，r8 热流缓存降到 9.7–11.7%（同 pps）；
- 数据来自 10.1.18.131 的 QEMU/virtio 软件夹具（独立 netns，64 核宿主），
  为同负载/同 CPU 的相对值；绝对线速仍需硬件打流仪。

## 5. 构建与发布

固件构建在 **[kwrum1/ebpf-honk-ImmortalWRT-CI](https://github.com/kwrum1/ebpf-honk-ImmortalWRT-CI)**
（`EBPF-WRT-ALL`）：X86 / ROCKCHIP，源码为 VIKINGYFY/immortalwrt@owrt，
本仓库的 `packaging/` 提供 dpd-ctl 的源码与文件，CI 在构建前拉取。

最新发布：

- X86：`dpd-fw-wrt-X86-26.12.07-03.52.34`（实机全矩阵验收）
- ROCKCHIP：`dpd-fw-wrt-ROCKCHIP-26.12.07-03.53.02`（manifest 核验；实验室无目标硬件）

## 6. 验证范围

- X86 发布镜像：开机自动加载、UI 登录、WAN1/WAN2/PPPoE、NAT/加速、
  防火墙、DNS、honk 启动与管理可达全部通过；
- ROCKCHIP：仅 manifest 核验，无实机启动；
- honk 默认关闭：启用时代理接管流量，kmod 不再加速这些流（预期取舍）。
