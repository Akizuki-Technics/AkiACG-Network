# 动态路由
---
可能你已经把一台路由器的静态 IP 配好了，手动写了几条路由，觉得问题不是很大。

那假如你有二十台路由器，其中有两台之间的光纤突然断了呢？再挨个 Console 上去改？

不了不了。

---

## 先搞明白路由表是什么

路由器收到了目标 IP 为 192.168.20.100 的报文，需要查路由表才能决定往哪儿送。它不会因为你给接口配了 IP 就自动知道整个世界的网段。

| 来源 | 含义 |
| --- | --- |
| 直连路由（Connected / Direct） | 设备已经连接的网络，通常要求三层接口正常 |
| 静态路由（Static） | 管理员指定目的前缀和下一跳 |
| 动态路由 | 通过协议和其他设备交换、计算路由 |
| 默认路由（0.0.0.0/0） | 找不到更具体路由时的出口 |

这里要分清两个步骤：

1. 路由协议各自选路，设备再依据管理距离（Cisco AD）或 Preference（华为、华三）等选择可用的同目的前缀路由。
2. 转发时按最长前缀匹配：有 192.168.20.0/24 就不会因为默认路由的 AD 更小而把这个流量走默认路由。

AD/Preference 数值一般越小越优先，但两家默认值不一样。别端着思科的 110 去问华为为什么不显示 110。

## 实验拓扑（后面 OSPF 还会用）

```text
PC-A ----- R1 ---------- R2 ----- PC-B
LAN A       10.0.12.0/30         LAN B
192.168.10.0/24                  192.168.20.0/24
```

| 位置 | IP | 说明 |
| --- | --- | --- |
| PC-A | 192.168.10.100/24 | 网关 192.168.10.1 |
| R1 LAN | 192.168.10.1/24 | 接 PC-A |
| R1 上联 | 10.0.12.1/30 | 接 R2 |
| R2 上联 | 10.0.12.2/30 | 接 R1 |
| R2 LAN | 192.168.20.1/24 | 接 PC-B |
| PC-B | 192.168.20.100/24 | 网关 192.168.20.1 |

按前文配置接口 IP。先确保 R1 ping 10.0.12.2 能通，这里不需要 NAT。

下面示例针对独立实验环境，Cisco IOS 15.x、华为 AR/VRP 和华三 MSR/Comware 7。实际设备的接口名称、支持的协议或授权要求请先看对应手册。命令未经本章新增实机测试。

## 静态路由其实也挺好用

<details>
<summary>思科（Cisco）</summary>

R1（特权模式）：

```
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.12.2
end
```

R2：

```
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.12.1
end
```

</details>

<details>
<summary>华为（Huawei）及华三（H3C Comware 7）</summary>

R1：

```
system-view
ip route-static 192.168.20.0 24 10.0.12.2
return
```

R2：

```
system-view
ip route-static 192.168.10.0 24 10.0.12.1
return
```

</details>

这里为什么连 R2 都要配置？因为 ping 的响应报文还得回来。去得了，回不来，一样叫不通。

默认路由的写法：

| Cisco（全局配置） | Huawei / H3C（系统视图） |
| --- | --- |
| `ip route 0.0.0.0 0.0.0.0 10.0.12.2` | `ip route-static 0.0.0.0 0 10.0.12.2` |

这只是命令示意；别在两台设备上互相指默认路由后就不管了，未知目的的包可能一直在它们之间兜圈子。

## 什么时候该上动态路由？

| 协议 | 适用情况 |
| --- | --- |
| RIP | 简单的学习环境，距离以跳数度量，最大可用跳数 15 |
| OSPF | 一个组织内部的大中型网络，支持多区域 |
| IS-IS | 同为链路状态协议，常见于运营商网络 |
| BGP | 不同自治系统交换路由，也能用于自治系统内部的路由分发 |

动态路由不会自动解决所有冗余问题。还要考虑收敛速度、环路、路由过滤及故障检测。只在有授权、受控的网络接口上建立邻居，不要把 IGP 邻居发现放到用户接入口和互联网去。

## 🔍 你配置完了没有？

| 操作 | Cisco | Huawei / H3C |
| --- | --- | --- |
| 查路由表 | `show ip route` | `display ip routing-table` |
| 查接口摘要 | `show ip interface brief` | `display ip interface brief` |
| 测试连通 | `ping 192.168.20.100` | `ping 192.168.20.100` |
| 追踪路径 | `traceroute 192.168.20.100` | `tracert 192.168.20.100` |
| 保存（确认无误） | `copy running-config startup-config` | `save` |

最有用的测试其实是让 PC-A ping PC-B。只在 R1 ping 通 R2 互联口，并不能证明客户端之间能互访。

下一章讲 OSPF。改成动态路由前记得移除这个实验中新加的两条静态路由，否则你可能只是在测试静态路由，还以为 OSPF 好得不得了。

参考：[Cisco IP Routing: Protocol-Independent](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/15-1mt/iri-15-1mt-book.pdf) · [Huawei IP Routing](https://info.support.huawei.com/info-finder/encyclopedia/en/detail?action=queryEntityDetail&keyword=IP+routing) · [H3C MSR Comware 7 IP Routing 配置指导](https://wwwsg-proxy.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Configure___Deploy/Configuration_Guides/H3C_MSR_Comware_7_CG-R0615-6W202/08/202004/1283157_294551_0.htm)
