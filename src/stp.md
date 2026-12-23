# 生成树协议（STP）
---
你是不是也想过：交换机之间多拉几根线，这一根断了另一根不是还能用吗？

这个思路很好。但是，千万不要直接往交换机上插一圈网线。

## 为什么二层环路那么可怕？

一帧广播报文在一个 VLAN 中会被交换机向其他适用端口泛洪。如果交换机之间存在闭环，报文可能在环里绕来绕去，产生大量复制；普通二层以太网帧没有像 IP TTL 那样逐跳递减的机制。顺便还会让 MAC 地址表不停变动。你看到的现象可能是交换机灯狂闪、延迟猛涨乃至全网瘫痪。

STP（Spanning Tree Protocol）通过交换 BPDU（Bridge Protocol Data Unit）来选出根桥及无环转发路径，必要时使冗余端口不转发普通数据。当一条链路断开后，可以重新计算可用路径。

常见版本：

| 协议 | 特点 |
|---|---|
| STP (802.1D 传统) | 稳健但收敛相对慢 |
| RSTP | 快速收敛，兼容传统 STP 时可能退回慢速行为 |
| MSTP | 把多个 VLAN 映射到多个生成树实例，适合跨厂商部署 |
| PVST+ / Rapid-PVST+ | Cisco 的按 VLAN 生成树实现 |

不是一种交换机配一个协议就一定能正常合作。混合环境推荐设计一致的标准协议和配置；若使用 MSTP，多台设备的区域名、修订号、VLAN 到实例的映射要匹配。

## 三台交换机怎么搭？

假设 A 为核心，B/C 为接入交换机，三者准备形成三角形。**在隔离的实验网中**先连接 A-B、A-C，然后设置生成树并检查状态，最后才接 B-C。生产网改变生成树模式可能重新收敛，必须提前评估业务影响。

下面仅演示同一厂商交换机构成的网络。

<details>
<summary>思科 (Cisco IOS Rapid-PVST+)</summary>

先在三台交换机配置同一种模式：

```
enable
configure terminal
spanning-tree mode rapid-pvst
end
```

在 A（VLAN 10、20 已创建）：

```
configure terminal
spanning-tree vlan 10,20 root primary
end
```

在 B 设置备用：

```
configure terminal
spanning-tree vlan 10,20 root secondary
end
show spanning-tree vlan 10
```

为真正只连接单个普通终端的接入口 G0/1 设置边缘特性及 BPDU 保护：

```
configure terminal
interface GigabitEthernet0/1
 spanning-tree portfast
 spanning-tree bpduguard enable
end
```

</details>

<details>
<summary>华为 (Huawei VRP RSTP)</summary>

三台设备先设：

```
system-view
stp mode rstp
stp enable
return
```

A 设 `stp root primary`，B 设 `stp root secondary`（在系统视图）。查看状态：

```
display stp brief
display stp
```

终端专用端口示例：

```
system-view
interface GigabitEthernet0/0/1
 stp edged-port enable
quit
stp bpdu-protection
return
```

注意：这条全局 BPDU 保护命令可能影响所有边缘端口，不要在不了解现状的生产网照抄。

</details>

华三 Comware 7 的常见对应命令同样有 `stp mode rstp`、`stp root primary`、`stp root secondary`、接口下 `stp edged-port`（是否需要 enable 按 CLI 帮助确认），全局启用一般为 `stp global enable`。具体型号不同，先核对手册。

## 我看见有个端口 Blocking / Discarding，坏了？

恭喜，若配置和预期一致，它很可能是在干自己的活。

- Root Port：非根桥上通向根桥的最佳端口。
- Designated Port：该网段参与转发的指定端口。
- Alternate Port：备用路径，通常是 Discarding。链路本身可能一直 Up。

选根桥首先比较 Bridge ID，数值小者优先（含优先级和相应的 MAC 等字段）；不是谁的机龄最大就选谁。到根桥的累计路径开销等决定端口选择。

用 `show spanning-tree`（Cisco）或 `display stp brief`（Huawei/H3C）对照根桥、端口角色与状态。确认阻塞的是预期备用端口之后，可以在实验网断开当前活动上联一次，观察是否重新选择路径、测试机恢复 ping。再接回原链路检查一次。

PortFast 和 Edge Port 只是让合适的接入口更快进入转发，不是关掉 STP，更不能拿来给交换机上联提速。BPDU Guard 触发时先查意外接入的交换机或环路，别只忙着恢复端口。

最后，确认拓扑稳定再保存：思科 `copy running-config startup-config`，华为/华三 `save`。

---

参考：[Cisco Catalyst 3560-X STP 配置手册](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_1_e/configuration/guide/scg3750x/swstp.html)、[华为 STP 原理](https://info.support.huawei.com/info-finder/encyclopedia/en/detail?action=queryEntityDetail&keyword=STP)、[H3C STP 命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/04/202210/1709591_294551_0.htm)。以上为参考配置，未经本项目实机复测。
