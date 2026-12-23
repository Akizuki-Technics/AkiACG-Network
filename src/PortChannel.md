# 链路聚合（Link Aggregation）
---
你手上有两台千兆交换机，中间用一根网线连着。此时你发现，上行只有1Gbps，楼下一群人拷个文件就占满了。

那咋办捏？~~再插一根线~~。

直接把第二根网线插在两台交换机之间，可能会造成二层环路，或者被生成树协议阻断。我们真正想要的是把两根物理链路当作**一根逻辑链路**使用。这就是链路聚合。

注意，这里的「聚合」和「Trunk」不是一回事。前者把多个接口合在一起，后者是让一个二层接口通过多个 VLAN 的报文。当然，聚合口本身也可以设为 Trunk。

---

## 三家叫法不一样

| 厂商 | 逻辑接口 | 手动聚合 | LACP 协商聚合 |
|---|---|---|---|
| Cisco IOS | Port-channel | on | active / passive |
| Huawei VRP（常见 S 系列） | Eth-Trunk | manual load-balance | lacp-static |
| H3C Comware 7（常见 S 系列） | Bridge-Aggregation | static（通常是缺省值） | dynamic |

LACP（现由 IEEE 802.1AX 定义，早期属于 802.3ad）会交换协议报文，确认对端与成员链路的状态。Cisco 还有自家的 PAgP（desirable / auto），跨厂商建议选择 LACP。Cisco 的 active + active 或 active + passive 均可协商；passive + passive 则没有一端主动发起。

华为的 lacp-static 名字带有 static，但它仍然使用 LACP。不要把它理解成思科的 on。

---

## 我们先来搞两台交换机

假定我们已有两个 VLAN（10、20），打算用两根千兆链路做一个二层聚合 Trunk。

```text
SW-A                SW-B
Gi0/1 ------------- Gi0/1
Gi0/2 ------------- Gi0/2
      Port-channel 1
```

具体端口请按实际设备修改。以下是新建的实验拓扑，预先确认端口无旧业务、同速率与双工、VLAN 已建立；生产链路要在维护窗口改，先断开冗余线缆，避免配置过程中形成环路。两端都配置完成再逐条接通。

<details>
<summary>思科 Cisco（以 Catalyst 3560-X IOS 15.2(4)E 为例）</summary>

```text
enable
configure terminal
vlan 10
exit
vlan 20
exit
interface range gigabitethernet0/1 - 2
switchport
channel-group 1 mode active
exit
interface port-channel 1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20
end
```

两台做同样的配置。这里假设接口原本没有冲突的配置，聚合接口的属性会下发到成员。部分只支持 802.1Q 的交换机（比如很多 2960 系列）根本不提供 encapsulation 这个命令，跳过该行即可。

```text
show etherchannel summary
show lacp neighbor
show interfaces trunk
show interfaces port-channel 1
```

常见状态举例（不是实机输出）：

```text
Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Gi0/1(P) Gi0/2(P)
```

S = 二层，U = 正在使用，P = 成员已捆绑。两端都要确认。验证通过再执行 `copy running-config startup-config`。

</details>

<details>
<summary>华为 Huawei（常见 S 系列 VRP）</summary>

```text
system-view
vlan batch 10 20
interface Eth-Trunk 1
mode lacp-static
port link-type trunk
port trunk allow-pass vlan 10 20
undo port trunk allow-pass vlan 1
quit
interface GigabitEthernet 0/0/1
eth-trunk 1
quit
interface GigabitEthernet 0/0/2
eth-trunk 1
quit
return
```

```text
display eth-trunk 1
display interface Eth-Trunk 1
```

WorkingMode 应为 LACP，成员应为 Selected，并检查 Partner 所指的系统与端口。两端都正常才算数，然后 `save`。

</details>

<details>
<summary>华三 H3C（以 Comware 7 S5130S 系列为例）</summary>

```text
system-view
vlan 10
quit
vlan 20
quit
interface Bridge-Aggregation 1
link-aggregation mode dynamic
quit
interface GigabitEthernet 1/0/1
port link-aggregation group 1
quit
interface GigabitEthernet 1/0/2
port link-aggregation group 1
quit
interface Bridge-Aggregation 1
port link-type trunk
port trunk permit vlan 10 20
undo port trunk permit vlan 1
quit
return
```

```text
display link-aggregation verbose bridge-aggregation 1
display interface Bridge-Aggregation 1
```

成员状态应该是 Selected（S），而不是 Unselected（U）或 Individual（I）。验证正常后 `save`。注意华三使用 permit，华为使用 allow-pass。

</details>

上面是按所列平台手册整理的实验示例，并非逐台实机测试结果。旧款华为、华三及思科路由器的内置接口、可插拔交换模块，不一定都支持这里的命令。比如 2911 的不同模块有不同限制，不能因为 3560-X 能做就直接照抄。

---

## 注意事项

- 聚合成员要接到同一个逻辑对端。两台独立交换机不能随便当成一个对端。
- VLAN 列表、Trunk/Access 模式、PVID（Cisco native VLAN）、MTU、速率、双工、LACP 模式都要核对。建议在聚合接口统一配置业务属性。
- 如果发现成员没有加入，要先查看状态、配置和对端协商信息，而不是直接关闭 STP 或 EtherChannel Guard。
- 组号是本地的，SW-A 的 Po1 可以接 SW-B 的 Po2，双方组号不必相同。线插错、Partner 不同才是大问题。
- 完成之后别忘了在两个 VLAN 内分别测试连通性。光看接口 Up 还不够。

两根线都亮了，怎么知道流量有没有真正分摊？[下一节讲负载均衡算法](PortChannel_EC.md)。

参考：[Cisco 3560-X IOS 15.2(4)E EtherChannel 配置指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_3750x_3560x_cg/b_1524e_consolidated_3750x_3560x_cg_chapter_01000010.html)、[Huawei S 系列聚合模式排查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/en/content/s/02_edesk_link_aggregation_Interconnection_failure/edesk_link_aggregation_Interconnection_failure_edesk003.html)、[H3C Comware 7 链路聚合配置指南](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Switches/00-Public/Configure___Deploy/Configuration_Guides/H3C_S5130S-HI%5BEI%5D_S5110V2_S3100V3-EI-6W103/03/201909/1227586_294551_0.htm)。
