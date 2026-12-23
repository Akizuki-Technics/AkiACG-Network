# 三层交换器开启路由转发
---
本来你高高兴兴地买来一台三层交换机，VLAN 什么的都配好了，两边的 VLANIF / SVI 也已经配上了 IP。

然而一测，还是不通。

那得看看你的设备是不是真的在做三层转发。

## 二层交给交换，三层交给路由

还是之前的例子：

- VLAN 10：192.168.10.0/24，网关 192.168.10.1
- VLAN 20：192.168.20.0/24，网关 192.168.20.1

SVI（Switch Virtual Interface）就是交换机上和 VLAN 对应的三层逻辑接口，华为称 VLANIF，华三称 VLAN-interface。它不是必须插一根网线的物理口，但相应 VLAN 必须正常工作。

先确认 VLAN 10、20 已经创建，分配好接入口，接口在线。

<details>
<summary>思科 (Cisco Catalyst 3560-X，支持三层路由的 IOS 特性集)</summary>

```
enable
configure terminal
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
end
show ip interface brief
show ip route
```

关键就是全局的 `ip routing`。有些二层设备只支持管理 SVI 或有限静态路由；能输 `interface vlan` 不代表可以通吃所有三层特性。检查型号、IOS 镜像、许可证及 SDM 资源模板。别为了开一个命令就未经计划地重载设备。

</details>

<details>
<summary>华为 (Huawei VRP，支持三层路由的 S 系列)</summary>

```
system-view
interface Vlanif10
 ip address 192.168.10.1 24
 undo shutdown
quit
interface Vlanif20
 ip address 192.168.20.1 24
 undo shutdown
quit
return
display ip interface brief
display ip routing-table
```

具备三层转发能力的常见 VRP 交换机不用照抄 Cisco 的 `ip routing`，创建并启用三层接口就能形成相应直连路由。设备能力和具体版本需要先确认。

</details>

<details>
<summary>华三 (H3C Comware 7)</summary>

```
system-view
interface Vlan-interface10
 ip address 192.168.10.1 24
 undo shutdown
quit
interface Vlan-interface20
 ip address 192.168.20.1 24
 undo shutdown
quit
return
display ip interface brief
display ip routing-table
```

</details>

然后给 10 号 VLAN 里的电脑设置 192.168.10.11/24，默认网关 192.168.10.1；20 号 VLAN 的电脑设置 192.168.20.11/24，默认网关 192.168.20.1。先分别 ping 自己的网关，再互相 ping（终端防火墙需允许）。

## 那我要上网呢？

假设已经有一条独立三层上联，交换机地址为 192.168.254.2/30，上级路由器为 192.168.254.1/30。在支持静态路由的设备上添加默认路由：

| Cisco IOS（全局） | Huawei VRP / H3C（系统视图） |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 192.168.254.1` | `ip route-static 0.0.0.0 0 192.168.254.1` |

上级路由器也得知道怎么把回来的报文送回 192.168.10.0/24、192.168.20.0/24，下一跳都是 192.168.254.2。别忘了互联网出口还需要适当的 NAT 或可路由地址。

> Cisco 关闭路由功能时的管理默认网关命令 `ip default-gateway`，不能代替开启路由后的默认静态路由。

## 先看表，再猜哪里坏了

- SVI 显示 down/down？确认 VLAN 已存在，接口未被 shutdown，且 VLAN 有可用的二层成员转发（依设备 autostate 行为而异）。
- 只有 IP，没有直连路由？检查接口协议状态及三层路由功能是否可用。
- 两边网关都能 ping，同 VLAN 没问题，跨 VLAN 不通？检查终端掩码、默认网关、路由表、ACL 和防火墙。
- 交换机本身能 ping 上级，但终端不行？不要只测交换机默认源地址，从用户网段发包或指定源 IP，再检查回程路由。
- 之前费劲划出来的部门隔离突然没了？三层交换机已经能让 VLAN 之间互通了；如果不希望互通，需要 [ACL](ACL.md) 等策略。

测试正确后，Cisco 执行 `copy running-config startup-config` 保存，华为/华三执行 `save`。

---

参考：[Cisco 3750-X / 3560-X IP Unicast Routing](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_2_e/configuration/guide/b_1522e_consolidated_3750x_3560X_cg/b_1522e_consolidated_3750x_3560X_cg_chapter_0111001.html)、[华为三层连通排查示例](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_wlan/cn/content/wlan/11_edesk_ap_online_fail/edesk_ap_online_fail_edesk003.html)、[H3C Comware 7 VLAN Interface 命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/04/202210/1709591_294551_0.htm)。以上为参考配置，未经本项目实机复测。
