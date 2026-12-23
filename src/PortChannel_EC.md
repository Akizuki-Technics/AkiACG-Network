# 负载均衡算法
---
两根线聚合成功了。你一打开监控，一根线快跑满了，另一根像是刚睡醒。

怎么回事？不是说链路聚合可以叠加带宽吗？

一般的链路聚合不是把每一帧轮流发到不同物理口，而是**按照报文中的某些字段算出一个哈希值，再映射到某个活动成员接口**。同一组输入通常选中同一成员，避免同一条业务流因为路径不同而频繁乱序。

---

## 我们究竟拿什么来算？

| 策略 | 举例 | 适合什么场景 |
|---|---|---|
| 源 MAC | 根据发包设备 MAC | 多终端向同一个服务器发送 |
| 目的 MAC | 根据收包设备 MAC | 单个上行发送给很多不同终端 |
| 源、目的 MAC | 同时考虑双方 MAC | 交换机之间二层业务较多 |
| 源、目的 IP | 同时考虑报文 IP | 经路由转发后 MAC 变化少而 IP 丰富 |
| 源、目的 TCP/UDP 端口（部分设备） | 以四层端口增加区分度 | 相同 IP 对之间存在很多独立连接 |

这里的源与目的都是**当前这个转发方向**。双向流量各自由发送端的设备选择出口，两端算法不必一模一样；即使两端都配置 src-dst-ip，也不保证两个方向选中同一根物理线。设备哈希实现、成员编号和流量构成都可能不同。

---

## 配置与查看

### Cisco：以手册里的 3560-X 为例

先查看现在的算法：

```text
show etherchannel load-balance
```

Catalyst 3560-X（IOS 15.2(4)E）的配置手册列出如下策略：

```text
port-channel load-balance ?
```

| 参数 | 含义 |
|---|---|
| src-mac / dst-mac / src-dst-mac | 源、目的或源目的 MAC |
| src-ip / dst-ip / src-dst-ip | 源、目的或源目的 IP |

举例：改成源目的 IP。

```text
configure terminal
port-channel load-balance src-dst-ip
end
show etherchannel load-balance
```

> ⚠️ 这条命令在这个平台是**全局配置**，影响设备所有 EtherChannel。改算法可能引起流量重新分配、短暂乱序或丢包，生产环境请在维护窗口操作，验证后再 `copy running-config startup-config`。

你可能在其他型号看到 `src-dst-port` 或更复杂的选项，但不要把它照抄到 3560-X：该版手册没有列出四层端口哈希。具体以实际 IOS 上的 `?` 及对应命令参考为准，也别把老 2950 的能力与 3560-X 混为一谈。

### Huawei：常见 S 系列

```text
display eth-trunk 1
```

关注 Hash arithmetic 字段。以设备支持 `src-dst-ip` 的 VRP 版本为例：

```text
system-view
interface Eth-Trunk 1
load-balance ?
```

确认支持后设置：

```text
load-balance src-dst-ip
quit
return
display eth-trunk 1
```

部分型号支持增强负载分担模板，具体字段及命令位置随设备而异。不要仅凭 CE 系列手册判断老 S 系列能力。验证通过再 `save`。

### H3C：以 S5130-WiNet Comware 7 为例

先检查当前模式：

```text
display link-aggregation load-sharing mode
```

该系列 R3116 手册列出全局模式配置，例如：

```text
system-view
link-aggregation global load-sharing mode source-ip destination-ip
return
display link-aggregation load-sharing mode
```

支持的字段与全局/聚合口级别策略可能随型号、版本变化；使用 `?` 检查。验证各聚合组都未受影响再 `save`。

---

## 为什么跑不满？

假设两台机器之间做很多 TCP 连接，源 IP、目的 IP 都相同，而交换机使用 src-dst-ip。那么新开的连接并没有增加哈希输入的变化。你把 iperf3 的并行数从 1 改成 100，它们仍可能走同一根线。只使用 MAC 时也一样。

如果中间经过路由，那么以以太网帧为例，下一跳路由器的 MAC 可能一直是同一个。这个时候基于 MAC 的哈希不一定是适合你的方案。但别忘了，如果 IP 对也相同，换成 IP 哈希依然没用。

多个具有不同源/目的 IP 的流会增加散列的机会，不保证每个成员都有均等业务量。例如 20 条小流与 1 条大流即使散列均匀，实际字节数也可能很不均匀。

用比喻来说，就像食堂按学号尾数让人排队。不是每条队伍一定同样长，更不保证买同样多的包子。

---

## 怎么证实呢？

1. 查看聚合状态，确认每个预期成员都已加入且转发。
2. 读取当前哈希算法。别第一时间改。
3. 同时观察两个物理接口的发送速率与计数变化。接收方向要看对端的发送决策。
4. 先用单流作为基线，再更换不同 IP 对、不同终端进行并行测试。
5. 比较流量是否重新分布。设备支持预测 EtherChannel 出口的诊断命令时才使用，先核对型号帮助。

```text
# Cisco
show interfaces GigabitEthernet0/1
show interfaces GigabitEthernet0/2
# Huawei
display interface GigabitEthernet 0/0/1
display interface GigabitEthernet 0/0/2
# H3C
display interface GigabitEthernet 1/0/1
display interface GigabitEthernet 1/0/2
```

以上为三台设备的独立命令示意，带 # 的说明不是设备命令。计数器有采样时间且可能是长期累计值，宜记录两次读数并求差，别拿整机总吞吐直接推断成员利用率。

参考：[Cisco 3560-X EtherChannel 配置指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_3750x_3560x_cg/b_1524e_consolidated_3750x_3560x_cg_chapter_01000010.html)、[Huawei S 系列负载分担故障排查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/en/content/s/29_edesk_load_balancing_incorrect/edesk_load_balancing_incorrect_edesk001.html)、[H3C S5130-WiNet R3116 链路聚合配置](https://www.h3c.com/cn/d_201901/1149701_30005_0.htm)。
