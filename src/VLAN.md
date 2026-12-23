# VLAN 配置基础
---
假设你在办公室放了一台 48 口交换机，一半端口给研发部用，另一半给财务部用。难道非得为了隔开广播域，再搬一台交换机过来吗？

**倒也不用。** VLAN（Virtual LAN，虚拟局域网）就是干这个的。

## 先想清楚你打算怎么分

我们拿两台普通终端和一台支持 VLAN 的交换机举例：

| VLAN | 用途 | IP 网段（规划） |
|---|---|---|
| 10 | 研发 | 192.168.10.0/24 |
| 20 | 财务 | 192.168.20.0/24 |

VLAN 的编号与 IP 网段没有强制对应关系。10 号 VLAN 配 192.168.10.0/24 只是好记。一个 VLAN 是一个二层广播域，不是自动生成的 IP 网段。设置 VLAN 不会自动创建网关、地址池或访问控制规则。

## 创建 VLAN，然后把网口分进去

举例：G0/1 接研发电脑，G0/2 接财务电脑。下面假设使用普通二层交换口；接口名按实际设备改。

<details>
<summary>思科 (Cisco IOS)</summary>

```
enable
configure terminal
vlan 10
 name RND
exit
vlan 20
 name FINANCE
exit
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 20
 no shutdown
end
show vlan brief
```

如果交换机是三层设备，且该口已经被设为三层口，先确认能否安全移除原来的三层用途，再按照设备支持情况用 `switchport` 转回二层。

</details>

<details>
<summary>华为 (Huawei VRP)</summary>

```
system-view
vlan batch 10 20
interface GigabitEthernet0/0/1
 port link-type access
 port default vlan 10
 undo shutdown
quit
interface GigabitEthernet0/0/2
 port link-type access
 port default vlan 20
 undo shutdown
return
display vlan
```

</details>

<details>
<summary>华三 (H3C Comware 7)</summary>

```
system-view
vlan 10
quit
vlan 20
quit
interface GigabitEthernet1/0/1
 port link-type access
 port access vlan 10
 undo shutdown
quit
interface GigabitEthernet1/0/2
 port link-type access
 port access vlan 20
 undo shutdown
return
display vlan
```

</details>

> 注意：华为是 `port default vlan`，华三则是 `port access vlan`。别看前半句长得一样就直接复制。

## 搞完了，如何证明它生效了？

先别急着测跨 VLAN 通信。可以在实验环境临时把两台电脑放进同一 VLAN，分别配 192.168.10.11/24 和 192.168.10.12/24，不设置网关，确认防火墙允许 ICMP，应该可以 ping 通。保持 IP 不变，把第二台电脑的端口重新移到 VLAN 20，之后不应该还能通过这台交换机直接二层互通。实验结束，把第二台地址改回财务网段。

| 看什么？ | 思科 | 华为 / 华三 |
|---|---|---|
| VLAN 及接入口 | `show vlan brief` | `display vlan` |
| MAC 地址学习 | `show mac address-table` | `display mac-address` |
| 端口当前配置 | `show running-config interface Gi0/1` | 接口视图 `display this` |

跨交换机连接同一个 VLAN，则需要下一章所讲的 [Access、Trunk 等端口模式](SWPort.md)。而跨 VLAN 通信，需要 [三层路由](ipRouting.md)。

## 小提醒

- 留意思科 VTP 模式。不要把陌生交换机未经检查就接进生产网，VLAN 数据库有可能同步变化。
- 1 号 VLAN 通常已经存在。另有设备保留的 VLAN 编号，具体限制查型号手册。
- 删除仍有终端或上联在用的 VLAN 会造成断网；不要为了测试就把管理 VLAN 删了。
- VLAN 是二层隔离，不等于完整安全策略。如果网关允许三层转发，两个 VLAN 仍可能互通。

确认配置无误再保存，思科用 `copy running-config startup-config`，华为/华三在用户视图用 `save`。

---

参考：[Cisco Catalyst 3750-X / 3560-X VLAN 配置指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_2_e/configuration/guide/b_1522e_consolidated_3750x_3560X_cg/b_1522e_consolidated_3750x_3560X_cg_chapter_01101.html)、[华为端口 VLAN 配置示例](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_wlan/cn/content/wlan/11_edesk_ap_online_fail/edesk_ap_online_fail_edesk003.html)、[H3C Comware 7 二层配置命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/04/202210/1709591_294551_0.htm)。以上为参考配置，未经本项目实机复测。
