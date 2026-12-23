# BGP（Border Gateway Protocol）
---
OSPF 大致能解决一个组织内部的路由问题。那么两个组织要把各自愿意互通的网络告诉对方，该用什么？

BGP 就用在这里。但别急着把你家的路由器接到运营商设备上敲这些东西。

---

## 自治系统（AS）

可以把 AS 理解为采用统一路由管理策略的网络集合，用 ASN（自治系统号）标识。BGP 根据地址前缀及路径属性做选路，**不是单纯比网线长短**。

- eBGP：不同 AS 之间交换路由。
- iBGP：同一个 AS 内部的 BGP 路由分发。
- AS_PATH：经过的 AS 信息，参与选路和防环。
- NEXT_HOP：下一跳，必须在本地可达，否则路由并不一定能用。
- LOCAL_PREF：本地 AS 的路径偏好，通常越大越优先。
- MED：向邻居提供入口路径偏好建议，是否生效取决于选路策略和比较条件。

BGP 用 TCP 179 建立邻居会话。会话建立不代表已经交换你想要的路由。

## 开搞：一个简单的 eBGP 实验

本例只在与互联网隔离的实验环境使用，选用私有 ASN 65001、65002。

```text
LAN-A -- R1 AS65001 ----- R2 AS65002 -- LAN-B
        10.0.12.1/30     10.0.12.2/30
```

R1 下联 192.168.10.1/24，R2 下联 192.168.20.1/24。终端用各自 LAN 网关。本文示例只宣告两端的 LAN 前缀，不导入其他协议，不宣告默认路由。请先配置接口IP、让两台路由器互联口 ping 通；不用 OSPF 或上一章的静态 LAN 路由。

以下命令以官方资料为依据，未用新增实物测试验证。平台版本、设备授权和路由表容量都需要确认。

<details>
<summary>思科（Cisco IOS 15.x）</summary>

R1：

```
configure terminal
router bgp 65001
 bgp router-id 1.1.1.1
 neighbor 10.0.12.2 remote-as 65002
 network 192.168.10.0 mask 255.255.255.0
end
```

R2：

```
configure terminal
router bgp 65002
 bgp router-id 2.2.2.2
 neighbor 10.0.12.1 remote-as 65001
 network 192.168.20.0 mask 255.255.255.0
end
```

这个例子假设默认 IPv4 单播地址族自动启用。若设备用了 `no bgp default ipv4-unicast`，需要在 `address-family ipv4` 下对邻居执行 `neighbor <邻居IP> activate`，并配置 network。

</details>

<details>
<summary>华为（Huawei AR/VRP）</summary>

R1：

```
system-view
bgp 65001
 router-id 1.1.1.1
 peer 10.0.12.2 as-number 65002
 ipv4-family unicast
  peer 10.0.12.2 enable
  network 192.168.10.0 255.255.255.0
return
```

R2：

```
system-view
bgp 65002
 router-id 2.2.2.2
 peer 10.0.12.1 as-number 65001
 ipv4-family unicast
  peer 10.0.12.1 enable
  network 192.168.20.0 255.255.255.0
return
```

</details>

<details>
<summary>华三（H3C MSR/Comware 7）</summary>

与 Huawei VRP 相似，但进入 IPv4 单播地址族的命令为 `address-family ipv4 unicast`。

R1：

```
system-view
bgp 65001
 router-id 1.1.1.1
 peer 10.0.12.2 as-number 65002
 address-family ipv4 unicast
  peer 10.0.12.2 enable
  network 192.168.10.0 255.255.255.0
return
```

R2：

```
system-view
bgp 65002
 router-id 2.2.2.2
 peer 10.0.12.1 as-number 65001
 address-family ipv4 unicast
  peer 10.0.12.1 enable
  network 192.168.20.0 255.255.255.0
return
```

</details>

BGP 的 network 宣告和 OSPF 匹配接口的写法不是一回事。你必须在本地 IP 路由表里有与所宣告前缀、掩码准确匹配的路由（如本例中的直连 LAN）才能按上述方式产生 BGP 路由。

## 查一查

| 操作 | Cisco | Huawei | H3C Comware 7 |
| --- | --- | --- | --- |
| 邻居 | `show ip bgp summary` | `display bgp peer` | `display bgp peer ipv4` |
| BGP 路由表 | `show ip bgp` | `display bgp routing-table` | `display bgp routing-table ipv4` |
| 设备 IP 路由表 | `show ip route bgp` | `display ip routing-table protocol bgp` | `display ip routing-table protocol bgp` |

路由器 R1 应看到 AS65002 的 192.168.20.0/24，R2 应看到 AS65001 的 192.168.10.0/24。Cisco summary 中 State/PfxRcd 显示收到的前缀数量（数字）意味着会话已经建立；Huawei/H3C 则查看 Established 状态及收到的前缀。最后 PC-A ping PC-B，并检查反向通信。

## 你可能会踩的坑

- 邻居长期卡在 Idle/Active：看互联地址能不能到达、TCP 179 是否被访问策略阻挡、对端 ASN、邻居地址是否写反。注意 Active 不表示业务可用。
- Established 但没有路由：看看地址族是否启用，network 要宣告的前缀是否确实在本地表里。查接收及发送方向的路由策略。
- BGP 表里有路由但不能转发：检查下一跳、最优路由及 IP 路由表/FIB，别光看 BGP 邻居在线。
- iBGP 不会默认将从某个 iBGP 邻居学到的普通路由继续传给其他 iBGP 邻居。大型 AS 通常需要合理的全互联、路由反射器或其他设计。

**生产注意事项：** BGP 对外发布错误的路由比实验室里面 ping 不通严重得多。生产对接需明确双方授权的 ASN、IP 前缀，使用入/出方向前缀和路径过滤、最大前缀限制及必要的路由来源验证。不要照着教程在生产边界直接导入全部静态、直连或 IGP 路由，更不要无条件对外宣告默认路由；邻居必须按实际网络策略部署。先在可回退的环境验证。

确认配置和实际转发均正常后，再用 `copy running-config startup-config` 或 `save` 保存。如果 Packet Tracer 的设备不支持相关命令，请不要为了一个命令换掉本来正常的配置；换支持 BGP 的镜像/设备即可。

参考：[Cisco IOS 15M&T BGP 配置指导](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/15-mt/irg-15-mt-book.pdf) · [Huawei BGP](https://info.support.huawei.com/info-finder/encyclopedia/en/BGP.html) · [Huawei BGP 邻居排查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ar/en/content/ar/23_edesk_can_not_establish_bgp_neighbor/edesk_can_not_establish_bgp_neighbor_edesk005.html) · [H3C MSR Comware 7 IP Routing 命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/08/202210/1709603_294551_0.htm)
