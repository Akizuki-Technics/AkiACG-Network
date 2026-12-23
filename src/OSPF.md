# OSPF
---
静态路由写烦了？那来写点动态路由。

OSPF（Open Shortest Path First）是内部网关协议（IGP）。简单来说，其参与设备会交换链路状态信息，然后根据开销计算最短路径，而不是一个路由器挨个去问下一台“目的地离你近不近”。

---

## 几个词先解释明白

- Router ID：协议用来标识路由器的 32 位编号，长得像 IPv4 地址，进程内应唯一。
- Area：区域。先做单区域实验用 Area 0，后续通常通过骨干区域连接其他区域。
- Cost：链路开销。默认值与接口带宽等有关，跨厂商需要核对参考带宽和计算规则；开销小不等于延迟小。
- LSA / LSDB：描述链路状态的信息及其数据库。设备在相应范围内同步信息，再运行 SPF。

OSPF 进程号是本地标识，两端不用相同。Area ID 才是接在同一链路上的接口必须匹配的东西之一。

## 实际配置

我们继承上一章的 R1、R2：

```text
192.168.10.0/24 -- R1 (.1) -- 10.0.12.0/30 -- (.2) R2 -- 192.168.20.0/24
```

R1 的 LAN 地址 192.168.10.1，R2 的 LAN 地址 192.168.20.1，互联地址分别为 10.0.12.1/30、10.0.12.2/30。LAN 终端默认网关是各自 LAN 接口的地址。

假设 Cisco R1 LAN 为 G0/0、互联 G0/1；华为为 GE0/0/0、GE0/0/1；华三为 GE1/0/1、GE1/0/2。根据你手头机器替换接口名。仅在独立测试拓扑操作，确保接口 IP 已配好、路由转发已开启，去掉上一章的静态路由再来测。

<details>
<summary>思科（Cisco IOS 15.x）</summary>

R1：

```
configure terminal
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0
end
```

R2：

```
configure terminal
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0
end
```

</details>

<details>
<summary>华为（Huawei AR/VRP）</summary>

R1：

```
system-view
ospf 1 router-id 1.1.1.1
 silent-interface GigabitEthernet0/0/0
 area 0
  network 10.0.12.0 0.0.0.3
  network 192.168.10.0 0.0.0.255
 return
```

R2：

```
system-view
ospf 1 router-id 2.2.2.2
 silent-interface GigabitEthernet0/0/0
 area 0
  network 10.0.12.0 0.0.0.3
  network 192.168.20.0 0.0.0.255
 return
```

</details>

<details>
<summary>华三（H3C MSR/Comware 7）</summary>

使用同样的区域和网段，但端口命令对应你的型号：

R1：

```
system-view
ospf 1 router-id 1.1.1.1
 silent-interface GigabitEthernet1/0/1
 area 0
  network 10.0.12.0 0.0.0.3
  network 192.168.10.0 0.0.0.255
 return
```

R2 同理，Router ID 改为 2.2.2.2，LAN network 改为 192.168.20.0 0.0.0.255。

</details>

> 注意：上面是反掩码，/30 对应 0.0.0.3。这里的 network 主要是**匹配接口，开启 OSPF 并指定区域**，不是随便写个远程网段就能替它宣告。

passive-interface（silent-interface）用来避免和普通终端建立邻居，同时正常宣告对应直连网段。

## 看看搭起来没有

| 操作 | Cisco | Huawei / H3C |
| --- | --- | --- |
| 邻居 | `show ip ospf neighbor` | `display ospf peer` |
| 接口 | `show ip ospf interface` | `display ospf interface` |
| 链路状态数据库 | `show ip ospf database` | `display ospf lsdb` |
| 路由表 | `show ip route ospf` | `display ip routing-table protocol ospf` |

预期结果：两个路由器在互联接口看到彼此 Full 状态，R1 学到 192.168.20.0/24，R2 学到 192.168.10.0/24。最后客户端互 ping。以上是预期，不是本章已经完成的实机测试。

## 等等，怎么长时间卡在 2-Way？

如果是在一段有很多路由器的广播网络上，DR/BDR 之外的两台 DROther 之间保持 2-Way 是正常的。如果是本例这种只有两台路由器的默认广播链路，则应成为 Full 邻接。

如果卡住了，先检查：

- 二层能不能通，互联 IP 在不在同一网段，接口是否 up。
- 两端 Area、网络类型、Hello/Dead 定时器、区域类型、认证是否匹配。
- Router ID 重复没有？互联口有没有误设成被动接口？
- 卡在 ExStart/Exchange 也要查 MTU；不要上来就靠忽略 MTU 的命令强行解决。
- 已经建立邻居但没有目标路由，检查对应接口是否启用 OSPF，目标网段是否已在其他更优路由来源中。

配完以后确认业务测试通过，再用 `copy running-config startup-config`（Cisco）或 `save`（Huawei/H3C）保存。修改已有 Router ID 可能需要重建邻接，有业务中断风险。

思科 3560-X 的 OSPF 支持取决于 IOS 版本、授权和功能集。不要认为任何有 SVI 的交换机都能跑完整 OSPF。

参考：[Cisco IOS 15 OSPF 配置指导](https://www.cisco.com/en/US/docs/ios-xml/ios/iproute_ospf/configuration/15-0s/iro-cfg.html) · [Huawei OSPF 邻居异常排查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ar/cn/content/ar/17_edesk_ospf_peer_status_abnormal/edesk_ospf_peer_status_abnormal_edesk001.html) · [H3C MSR Comware 7 IP Routing 命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/08/202210/1709603_294551_0.htm)
