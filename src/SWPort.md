# 交换口的模式
---
上回我们把用户划成了几个 VLAN。好，那么现在有两台交换机，它们之间只有一根网线，却要让 VLAN 10 和 VLAN 20 都通过。

是不是还得给每个 VLAN 再拉一根线？

不是。欢迎认识 Trunk。

## 三种端口分别干什么？

| 模式 | 一般接什么？ | 常规行为 |
|---|---|---|
| Access | 普通电脑、打印机 | 入方向无标签流量归入一个 VLAN；出方向通常去标签 |
| Trunk | 交换机、会打标签的服务器/AP | 通过多个 VLAN；通常使用 802.1Q 标签，Native VLAN / PVID 可处理无标签帧 |
| Hybrid | 按需混合带标签、不带标签业务的设备 | 允许分别指定哪些 VLAN 出口带标签、哪些不带 |

Hybrid 是华为、华三常见叫法，不是 Cisco IOS Catalyst 普通交换口的第三种可直接配置模式。Cisco 还有 DTP 自动协商以及 Voice VLAN 等不同特性的组合，别混为一谈。

## 实战：两台交换机之间通行 VLAN 10 和 20

假设两端已经 [创建了 VLAN](VLAN.md)，用各自的 24 号端口连接对方。先确认这是实验环境，生产网改变上联模式和允许列表会影响业务。

<details>
<summary>思科 (Cisco IOS)</summary>

```
enable
configure terminal
interface GigabitEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport nonegotiate
 no shutdown
end
show interfaces trunk
```

某些老型号同时支持 ISL 和 802.1Q，可能需要先执行 `switchport trunk encapsulation dot1q` 再设为 trunk；如果设备只支持 802.1Q，一般就没有这个命令。对接非 Cisco 设备则不需要 DTP 协商，静态设置 trunk 并在支持的设备上关闭 DTP。

</details>

<details>
<summary>华为 (Huawei VRP)</summary>

```
system-view
interface GigabitEthernet0/0/24
 port link-type trunk
 port trunk allow-pass vlan 10 20
 undo shutdown
return
display port vlan
```

</details>

<details>
<summary>华三 (H3C Comware 7)</summary>

```
system-view
interface GigabitEthernet1/0/24
 port link-type trunk
 port trunk permit vlan 10 20
 undo shutdown
return
display vlan
```

</details>

另一端要做对应配置。请记住：Cisco 的 `switchport trunk allowed vlan 10,20` 会替换原允许列表；增加 VLAN 通常用 `switchport trunk allowed vlan add 30`。华为/华三的放行命令一般为增量式，原有 VLAN 不一定被清掉，需要按设备实际配置核查。生产网络原来还有其他 VLAN 的话，千万别复制一串命令就把其他人的网给断了。

## Native VLAN、PVID 是什么？

收到未打 VLAN 标签的以太网帧时，交换机需要知道把它放到哪个 VLAN 里。通常以 Native VLAN（Cisco 802.1Q Trunk）或端口 PVID（华为/华三）为依据；默认情况下两端经常是 VLAN 1。

如果需要一条 Trunk 让 VLAN 10 以无标签方式通行，应把两端 Native VLAN / PVID 都设为 10，还要确认 VLAN 10 已获准通过。

| 操作 | Cisco | Huawei | H3C |
|---|---|---|---|
| Trunk Native 或 PVID | `switchport trunk native vlan 10` | `port trunk pvid vlan 10` | `port trunk pvid vlan 10` |

有的设备可以开启 Native VLAN 也打标签的特殊配置，因此不能只对 PVID 数字，要核对实际收发行为。不要随意将业务 VLAN 设成 Native VLAN，也不要忘了对端。

### Hybrid 例子（华为 / 华三）

在已经建立 VLAN 10、20 的端口上，假设下游设备的管理报文属于无标签 VLAN 10，其他业务 VLAN 20 为带标签帧。

```
system-view
interface GigabitEthernet0/0/1
 port link-type hybrid
 port hybrid pvid vlan 10
 port hybrid untagged vlan 10
 port hybrid tagged vlan 20
quit
```

华三对应的配置通常是 `port hybrid vlan 10 untagged`、`port hybrid vlan 20 tagged`；接口编号也不同。执行前用配置帮助和型号文档确认，再根据原有允许列表删除不需要的 VLAN。

## 看起来链路已经亮了，为什么还是不通？

- 两端都建立 VLAN 了吗？两边 Trunk 实际允许列表都包含它吗？
- 端口模式真的是 Trunk 吗？别只看线插着。
- Native VLAN / PVID 是否一致？有没有把接入口误配成 Trunk？
- 有无 STP 阻塞、链路聚合成员状态异常？查询拓扑，不要随便关 STP。

思科可用 `show interfaces trunk`、`show interfaces switchport`；华为用 `display port vlan`、`display vlan`；华三用 `display vlan`、接口视图 `display this`。再从不同交换机上各找一台相同 VLAN 和网段的测试机验证通信。不同 VLAN 互通仍要配置路由。

确认正常后，Cisco 执行 `copy running-config startup-config`，华为/华三执行 `save`。

---

参考：[Cisco Catalyst 3560-X VLAN 配置](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_2_e/configuration/guide/b_1522e_consolidated_3750x_3560X_cg/b_1522e_consolidated_3750x_3560X_cg_chapter_01101.html)、[华为 AP 对接端口配置](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_wlan/cn/content/wlan/11_edesk_ap_online_fail/edesk_ap_online_fail_edesk003.html)、[H3C 二层命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/04/202210/1709591_294551_0.htm)。以上为参考配置，未经本项目实机复测。
