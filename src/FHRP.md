# 第一跳冗余协议（FHRP）
---
两台核心交换机，双机冗余，做梦都是美滋滋的。

等等，PC 的默认网关只填了其中一台的 IP。如果这台坏了，另一台怎么接班？

这就是第一跳（默认网关）冗余协议要解决的问题。

---

## 不妨让两台机器扮演同一个网关

```text
             上游网络
              /   \
            R1     R2
              \   /
            接入交换机
                 |
                PC
```

| 设备 | LAN 地址 |
| --- | --- |
| R1 | 192.168.10.2/24 |
| R2 | 192.168.10.3/24 |
| 虚拟网关 VIP | 192.168.10.1/24 |
| PC | 192.168.10.100/24，网关 192.168.10.1 |

两台设备仍然拥有彼此独立的真实 IP，但对终端呈现同一个虚拟网关的 IP 和虚拟 MAC。一般由一台负责转发，另一台等待接班。

注意两台设备都要有到上游网络的可用路由，以及上游到 LAN 网段的回程路径。下联需要处于同一 VLAN 中。

## 用什么？

| 协议 | 说明 |
| --- | --- |
| HSRP | Cisco 常用的方案，Active / Standby |
| VRRP | 标准协议，Master / Backup，跨厂商实验优先 |
| GLBP | Cisco 部分设备支持，可为多台转发器分担流量 |

不要让一台说 HSRP，另一个说 VRRP，然后期盼它们能谈妥。跨厂商使用 VRRP 还需确认版本、定时器、认证等兼容性。

## 思科 HSRP

这里使用 Cisco IOS 15.x 风格的路由接口 G0/0。三层交换机可先配好对应 SVI，如 `interface vlan 10`，再在 SVI 上配置 HSRP，前提是该型号和功能集支持。

R1：

```
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.10.2 255.255.255.0
 no shutdown
 standby 10 ip 192.168.10.1
 standby 10 priority 120
 standby 10 preempt
end
```

R2：

```
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.10.3 255.255.255.0
 no shutdown
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
end
```

数字 10 是 HSRP 组号，不是 VLAN 编号。这里两者相同只是好记。优先级高的 R1 优先当 Active，preempt 表示允许优先级更高的设备主动接替。

## 华为 VRRP

R1：

```
system-view
interface GigabitEthernet0/0/0
 ip address 192.168.10.2 24
 undo shutdown
 vrrp vrid 10 virtual-ip 192.168.10.1
 vrrp vrid 10 priority 120
return
```

R2：

```
system-view
interface GigabitEthernet0/0/0
 ip address 192.168.10.3 24
 undo shutdown
 vrrp vrid 10 virtual-ip 192.168.10.1
 vrrp vrid 10 priority 100
return
```

本例两台设备都不直接使用 192.168.10.1 作为真实接口地址。VRRP 中地址拥有者拥有特殊优先级，不能简单套用上面的选举条件。华为设备通常默认允许抢占，需核对实际版本的设置。

华三（MSR Comware 7）的例子可按同一套 VRRP 组号、虚拟 IP 和优先级配置，但接口可能为 GE1/0/1 等；三层交换机则通常用 `Vlan-interface 10`，华为叫 `Vlanif 10`。各家跟踪对象、抢占延时的写法不完全相同。

## 如果只是上联断了呢？

R1 的 LAN 口可能还好好的，也仍然在给 R2 发 HSRP/VRRP 通告。此时 R1 到上游不通，但它仍可能占着虚拟网关的位置。

这也是为什么还要跟踪上联接口或实际路由/探测结果。在 Cisco IOS 支持 Object Tracking 的设备上，可以做这样的实验（假设 G0/1 为 R1 的上联）：

```
configure terminal
track 1 interface GigabitEthernet0/1 line-protocol
interface GigabitEthernet0/0
 standby 10 track 1 decrement 30
end
```

上联失效后，R1 的有效优先级从 120 降为 90，R2 的 100 更大，可抢占。

物理链路状态正常不代表整个上游路径正常。需要进一步监测时，应根据拓扑选择 IP SLA、BFD、NQA 或其他 Track 特性，先弄清该设备支持什么；VRRP 的跟踪语法并不等同于 HSRP。

## 验收，不只是看主备状态

| 操作 | Cisco | Huawei / H3C |
| --- | --- | --- |
| 查看主备 | `show standby brief` | `display vrrp` |
| 查看详细状态 | `show standby` | `display vrrp verbose`（支持时） |
| 保存（验证后） | `copy running-config startup-config` | `save` |

在没有生产业务的实验网络里，让 PC 持续 ping 一个**上游地址**（不是只 ping 网关），分别测试主设备下线、上联失效、恢复上线。观察切换时延和实际丢包，再恢复所有链路。以上为实验方案，非实际设备的已测报告。

**有冗余不代表零丢包。** NAT、状态防火墙等会话也不是仅靠虚拟网关就可以自动同步。只有一台接入交换机的话，它仍可能是单点故障。

参考：[Cisco IOS 15 HSRP 配置指导](https://www.cisco.com/en/US/docs/ios-xml/ios/ipapp_fhrp/configuration/15-0s/fhp-hsrp.html) · [Huawei VRRP 状态异常排查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/en/content/s/12_edesk_Abnormal_VRRP_Status/edesk_Abnormal_VRRP_Status_edesk002.html) · [H3C MSR VRRP 命令参考](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Reference_Guides/Command_References/H3C_MSR_Comware_7_CR-R0615/16/202210/1709627_294551_0.htm)
