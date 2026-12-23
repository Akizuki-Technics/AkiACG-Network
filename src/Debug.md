# 自行 Debug
---
设备不通。重启？

别。

网络故障不会因为你重启设备而自动告诉你原因。恰恰相反，有时候你会把最有用的日志清掉，还让其他人一起断网。

## 先看状态，再去想命令

| 层次 | Cisco IOS | Huawei / H3C 常用 |
| --- | --- | --- |
| 设备负载/版本 | `show processes cpu`、`show version` | `display cpu-usage`、`display version` |
| 端口/错误计数 | `show interfaces <端口>` | `display interface <端口>` |
| MAC 表 | `show mac address-table` | `display mac-address` |
| ARP | `show ip arp` | `display arp` |
| 路由 | `show ip route` | `display ip routing-table` |
| 日志 | `show logging` | `display logbuffer` |

命令依平台而异，使用 `?` 查找具体语法。在生产环境不要频繁执行包含大量信息的综合诊断命令。

## 一个案例：我连不上网关了

假设 PC 应在 VLAN 10，网关 192.0.2.1（例子地址）。

1. 先排除客户端 IP、掩码与网关配置错误。
2. 确认接入交换机端口物理状态，观察接收/发送计数、CRC 是否不断增长。
3. 查该 MAC 是否学习在正确端口、正确 VLAN 下；核对上联 Trunk 的允许列表及 STP 状态。
4. 查网关 ARP、对应 VLAN 三层接口是否 UP，确认管理或路由实例是否正确。如果是跨网段，再查正反向路由及 ACL。
5. 每次只改一处，记录原值，验证恢复与旁路业务，再决定是否保存。别一口气改三个地方，然后发现根本不知道哪个才是真正的问题。

Ping 不通不代表路由一定坏了（也可能禁止 ICMP）。Ping 过了也不代表 TCP/UDP 业务都通。

## 真需要 debug 的时候

先试日志、统计和必要的抓包。如果确实无法定位并且得到了维护授权，在隔离实验环境或维护窗口只开启目标协议的必要调试。

Cisco：先 `show debugging`（确认当前状态），用 `debug ?` 选择该型号、协议支持的具体项目，限定条件、时间与采样量。远程 VTY 有时需要 `terminal monitor` 才能收到日志，结束顺序：

```
undebug all
terminal no monitor
show debugging
```

VRP / Comware 常见停止方式为 `undo debugging all`，远程调试显示对应终端的 `undo terminal debugging` 或 `undo terminal monitor`，由型号支持的语法决定；使用帮助确认并查看当前 debugging 状态。

**不要在生产设备上随手开 debug all、全量数据包调试或打开大量 Console 实时输出。** 调试信息可能令 CPU 飙升或阻塞管理操作，并可能含有敏感业务数据。

如果别人已经打开调试，先协调现场管理员再关闭，以免和他们的工作互相影响。截取必要的时间、错误码、拓扑和最小日志，敏感地址、账号及密钥按需脱敏。

参考：[Cisco Catalyst 2960 系列软件故障排查指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_2960p_2960c_cg/m_1522e_sm_trbl_2960_2960s_2960c_cg.html)。
