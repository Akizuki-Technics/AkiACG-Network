# 链路容灾机制
---
有时候我们做链路聚合，压根就不是为了给网络增加带宽。

想一下，你家有一台 NAS，每次搬设备稍微拉到一根线，就断网了。如果有第二根正常工作的链路呢？**在一根聚合成员失效时，可以由剩余成员继续承载流量**，这也是链路聚合的一个非常重要的好处。

不过，我们得先说一下：LACP 不是一种可以保证永远不断网的魔法。

---

## 平时怎么工作？

```text
SW-A ============= SW-B
    1G    +    1G
```

正常情况下两根成员可以同时转发，相当于一个逻辑聚合接口。若其中一根线物理 Link Down，正常协议和硬件会将失效成员移出转发集合，重新将流量映射到剩余成员。

这时链路还在，带宽却从 2Gbps 降到了 1Gbps。如果业务原先就大于 1Gbps，仍然会有拥塞甚至丢包；切换过程中也可能短暂丢包、乱序或连接卡顿。切换速度受设备、故障性质和检测机制影响。

### LACP 与手动聚合有什么不同？

- 手动聚合没有 LACP 协商，物理链路 Down 通常仍能触发剔除。但是如果光模块、媒体转换器或对端故障让本端的链路状态保持 Up，可能产生黑洞。
- LACP 能通过协议帧交互检测成员状态、协商一致的转发集合。LACP 短周期通常是每秒发一个协议帧，长周期是每 30 秒；协议超时通常为相应周期的三倍，但物理掉线可能更快检测。配置支持与实际故障切换时长需查型号和实测，LACP 不是所有单向故障或数据平面故障的万能检测器。

---

## 什么时候宁可整个聚合都 Down？

如果系统需要至少 2Gbps 的聚合线速，掉一根就不达标，设备保留聚合口 Up 可能掩盖容量不足，导致大量流量被送到拥塞链路。

有些平台允许配置最少活动成员门槛。

| 厂商 | 最少活动成员配置（仅在实际支持的平台使用） | 查看 |
|---|---|---|
| Cisco | 部分 IOS/IOS XE 平台支持 Port-channel 下的 `port-channel min-links 2`，以实际型号命令参考为准；不能默认认定 3560-X 支持 | `show etherchannel summary` |
| Huawei S/CE 部分型号 | Eth-Trunk 下 `least active-linknumber 2` | `display eth-trunk 1` |
| H3C S5130 部分版本 | Bridge-Aggregation 下 `link-aggregation selected-port minimum 2` | `display link-aggregation verbose bridge-aggregation 1` |

这里只是配置示例。最低成组条件的意义是「不足就让整个逻辑口 Down」，不是提高单条成员的带宽或强制启用第二根链路。若聚合本来就只有两个成员，而你配的门槛为 2，那么断一根时整个聚合都会退出，不再有「一根还能撑着」的效果。

因此在多数普通家庭实验里不要盲目配置这样的门槛。生产环境根据容量和替代路径设计，并核对两端的相关阈值。在变更后验证正常和故障场景，通过后再保存（Cisco `copy running-config startup-config`，华为/华三 `save`），不是发现一边 Down 就强行改低阈值。

---

## 来一次故障演练

在独立、可控的实验网络里，先确认链路聚合的成员全部工作。准备持续 ping 与低负载的业务传输。不要直接拔正在提供生产业务的聚合上行；即使有测试计划，也要先确认通往管理设备的独立连接或本地 Console。

1. 记录两端的成员状态、接口错误计数和业务延迟。
2. 只断开其中**一根**活动成员，观察逻辑接口状态及 ping/实际业务是否恢复。
3. 查看剩余的成员是否仍处于转发状态，以及实际流量有无拥塞。
4. 重新接上这根线，确认它真的恢复到 bundled/Selected，别只看端口灯。
5. 记录中断时长与丢包数。若聚合整个掉线，先查门槛，再查成员是否原先就有一根没有成组。

常用命令：

| Cisco | Huawei | H3C |
|---|---|---|
| `show etherchannel summary` | `display eth-trunk 1` | `display link-aggregation verbose bridge-aggregation 1` |
| `show lacp neighbor` | `display eth-trunk 1`（看 Partner） | `display link-aggregation verbose`（看 Local/Remote） |
| `show interfaces port-channel 1` | `display interface Eth-Trunk 1` | `display interface Bridge-Aggregation 1` |

未做上述演练之前，请不要许诺「零丢包切换」。

---

## 如果坏的是整台交换机呢？

这就涉及设备冗余了。两根线都接到一台交换机上，单根线故障可能没事，交换机掉电却会让两根线一起失效。把一根线接 SW-A、另一根接 SW-B，并不能自动让这两台独立设备成为同一个 LACP 对端。这样接甚至可能带来环路或 MAC 地址漂移。

正确的跨设备方案取决于双方平台与网络架构：

- 支持跨堆叠聚合的堆叠设备（例如具备适用 FlexStack/FlexStack-Plus、StackWise、iStack、IRF 等能力的具体设备），可在官方手册允许的情况下跨成员组建逻辑聚合。3560-X 本身不是 3750-X 的 StackWise 可堆叠型号，别搞错了。
- 支持跨设备聚合技术的设备，可用经过设计的 M-LAG、vPC 等方案。它们不是只开一个 LACP 就能正确工作的普通双机。
- 不具备上述能力时，考虑独立二层上行与 STP，或三层路由与多路径设计，以及冗余网关。不要求两根独立线强行组成同一个聚合。

最后，冗余链路如果走同一个线槽、电源、机柜或同一故障域，物理事故仍然可能让所有链路同时失效。真正的容灾取决于设计，不只取决于端口数量。

参考：[Cisco EtherChannel 配置指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_3750x_3560x_cg/b_1524e_consolidated_3750x_3560x_cg_chapter_01000010.html)、[Huawei S 系列活动接口数目阈值](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/en/content/s/02_edesk_link_aggregation_Interconnection_failure/edesk_link_aggregation_Interconnection_failure_edesk004.html)、[H3C S5130-HI 聚合配置](https://www.h3c.com/en/Support/Resource_Center/HK/Switches/H3C_S5130/H3C_S5130_Series_Switches/Technical_Documents/Configure___Deploy/Configuration_Guides/H3C_S5130-HI_CG-Release_1312-6W101/03/202001/1265388_294551_0.htm)。
