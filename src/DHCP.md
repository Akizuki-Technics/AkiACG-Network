# 设置 DHCP
---
前边我们手动配过 IP 了。现在假设你有几百台终端，一台台去填 IP、网关和 DNS，填到晚上估计也没下班。

那咋办？让服务器来发。

DHCP（Dynamic Host Configuration Protocol）负责自动提供 IPv4 地址、子网掩码、网关、DNS 等配置。一次典型的新租约获得过程俗称 DORA：

1. Discover：谁是 DHCP 服务器？
2. Offer：我这有地址可以分配。
3. Request：客户端请求选中的地址。
4. ACK：服务器确认租用。

这不是永久把地址送给别人，而是有租期的。租期、保留地址、网关和 DNS 都要提前规划。

## 让三层设备自己给 VLAN 10 的电脑分地址

沿用前文：192.168.10.0/24，网关 192.168.10.1，前 49 个地址留给网关和静态设备，末尾 200～254 也不参与动态分配；实际池为 .50～.199。DNS 示例采用假设已部署且可访问的内网 DNS 192.168.10.2，按你自己的网络修改。

<details>
<summary>思科 (Cisco IOS)</summary>

假设 `interface vlan 10` 已配网关地址、可用且路由功能正常。

```
enable
configure terminal
service dhcp
ip dhcp excluded-address 192.168.10.1 192.168.10.49
ip dhcp excluded-address 192.168.10.200 192.168.10.254
ip dhcp pool OFFICE10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.2
 lease 1
exit
end
show ip dhcp pool
show ip dhcp binding
```

</details>

<details>
<summary>华为 (Huawei VRP 接口地址池)</summary>

```
system-view
dhcp enable
interface Vlanif10
 dhcp select interface
 dhcp server excluded-ip-address 192.168.10.2 192.168.10.49
 dhcp server excluded-ip-address 192.168.10.200 192.168.10.254
 dhcp server dns-list 192.168.10.2
 dhcp server lease day 1
quit
return
display ip pool interface Vlanif10
```

接口地址池使用 Vlanif10 已配置的地址、掩码推导子网和默认网关，接口自身的网关地址不应参与分配。华为另有全局地址池，可以使用 `ip pool` 创建地址池并在接口使用 `dhcp select global`，适合其他场景。

</details>

华三 Comware 7 常见写法与华为并不完全一样：全局 `dhcp enable`，用 `dhcp server ip-pool OFFICE10` 创建池，池内配置 `network 192.168.10.0 mask 255.255.255.0`、`gateway-list 192.168.10.1`、`dns-list 192.168.10.2`，具体动态范围命令 `address range`、租期及接口选池命令随设备版本确认，不要直接把华为的接口地址池命令丢进去。

也不是所有所谓“三层”的交换机都具备 DHCP Server 能力，先看型号手册与命令帮助。

## 如果 DHCP Server 在另一个 VLAN 呢？

DHCP Discover 一般是广播，路由器不会像在二层交换机里那样直接把它送过其他广播域。此时就需要 DHCP Relay（中继）。

假设专门运行 DHCP 的服务器 IP 是 192.168.30.2，用户在 VLAN 10；网关还是 192.168.10.1。服务器要有 VLAN 10 网段对应的地址作用域（池子），以及到用户网关的回程路由。服务器自身也应该设置正确的网关。在用户 VLAN 的三层接口上配置 Relay，切换前先停止原来负责此网段的 DHCP Server，避免双 DHCP。

<details>
<summary>思科 (Cisco IOS)</summary>

```
enable
configure terminal
service dhcp
interface vlan 10
 ip helper-address 192.168.30.2
exit
end
show running-config interface vlan 10
```

`ip helper-address` 默认还可能转发其他 UDP 服务，生产网应检查 `ip forward-protocol` 的实际设置及安全需求。

</details>

<details>
<summary>华为 (Huawei VRP)</summary>

```
system-view
dhcp enable
interface Vlanif10
 dhcp select relay
 dhcp relay server-ip 192.168.30.2
quit
return
display dhcp relay configuration
```

部分平台使用 `ip relay address` 指定服务器，按所用版本的命令参考检查。

</details>

<details>
<summary>华三 (H3C Comware 7)</summary>

```
system-view
dhcp enable
interface Vlan-interface10
 dhcp select relay
 dhcp relay server-address 192.168.30.2
quit
return
display dhcp relay server-address
```

</details>

中继会向服务器转发请求并提供客户端所在网段的信息，让服务器能选对作用域。若服务器配置 Windows DHCP，记得激活作用域，并根据 AD 环境完成必要的授权操作。

## 居然分配了 169.254.x.x？

这通常是 Windows 等终端在没有拿到 IPv4 DHCP 租约时自行分配的链路本地地址，并不表示交换机正在派发这个段。

按这个顺序排查，比盲目重启强：

- 确认线通、端口的实际 VLAN 正确、Trunk 允许该 VLAN、客户端没有停在生成树等待转发的阶段。
- 确认 VLAN 网关三层接口协议状态和路由正常；若用 Relay，核对服务器地址、回程路由和 UDP 67/68 的必要放行。
- 检查作用域是否激活、地址池是否还有空余地址、是否被其他 DHCP Server 抢先答复。
- 检查 DHCP Snooping：信任口通常应该朝向合法服务器或中继方向，别把所有接入口都设成可信。
- 从测试终端执行 Windows `ipconfig /release`、`ipconfig /renew`、`ipconfig /all` 查看实际租约信息（会短暂断开，不要拿承载远程维护的主机做测试）。必要时在授权实验链路抓包判断 DORA 断在哪一步。
- 查 Cisco 的 `show ip dhcp pool`、`show ip dhcp binding`，华为的 `display ip pool`、`display dhcp relay configuration`，华三的 `display dhcp server ip-in-use` 等。具体命令以设备支持为准。

分到地址只是第一步。再 ping 网关、访问受控测试目的地址、测试 DNS 解析，看能否真正工作。确认正常之后别忘了保存（Cisco：`copy running-config startup-config`，华为/华三：`save`）。

---

参考：[Cisco Catalyst 3560-X DHCP 配置说明](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_3750x_3560x_cg/b_1524e_consolidated_3750x_3560x_cg_chapter_0100001.html)、[华为 S 系列 DHCP 配置](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/en/content/s/18_edesk_pc_fails_to_obtain_an_ip_address/edesk_pc_fails_to_obtain_an_ip_address_edesk003.html)、[华为 DHCP 中继示例](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_wlan/cn/content/wlan/24_edesk_sta_ip_failure/edesk_sta_ip_failure_edesk003.html)、[H3C Comware 7 DHCP 命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/07/202210/1709600_294551_0.htm)。以上参考配置未经本项目实机复测。
