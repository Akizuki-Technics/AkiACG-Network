# 管理维护
---
网配通了就完事了？想多了。

假设过了半年，有同事说三楼网络会随机掉线。你打开终端，发现时间不对、日志早被刷没了、上次是谁改过配置也不知道。这个时候，懂再多路由协议也不一定救得了你。

所以趁着网络还正常，先把维护的基础设施搭好。有事情发生时才有东西可查。

## 建议你先做的几件事

- 为设备分配管理地址，限制 SSH 与网管的访问来源，最好另设管理 VLAN 或带外管理网络。
- [同步时间](NTP.md)：日志上的时间要对得起来。
- [简单监控](SNMP.md)：让服务器定期记录设备、接口的状态。
- [备份配置](File.md)：改之前和改之后都留一份，备份别只放在原设备上。
- 确认 [软件许可](LicMgmt.md) 和版本，而不是看见某条命令不能敲就马上升级。
- [看日志、排故](Debug.md)：有条件再做调试，不要一开局就 debug all。

## 建议做个设备台账

| 记录项 | 举个例子（非实际设备地址） |
| --- | --- |
| 设备名 | access-sw-03 |
| 管理地址 | 192.0.2.13 |
| 位置 | 3F 弱电井 |
| 设备型号/软件版本 | 对照 show version 或 display version |
| 上联网口/对端 | Gi1/0/48 → core-sw-01 |
| 最近备份及变更 | 记录日期、变更人及回退方案 |
| 备件/许可 | 模块型号、许可证状态、供电预算 |

地址用的是文档示例网段，实际部署时换成你自己的。台账内的密码、密钥请另外妥善保管，不要明文放表格里。

## 配置前后简单核对

| 想看什么 | Cisco IOS | Huawei VRP / H3C Comware（依版本） |
| --- | --- | --- |
| 软件版本 | `show version` | `display version` |
| 正在生效的配置 | `show running-config` | `display current-configuration` |
| 保存的配置 | `show startup-config` | `display saved-configuration` |
| 日志 | `show logging` | `display logbuffer` |
| 接口状态 | `show interfaces` | `display interface` |
| 保存确认过的配置 | `copy running-config startup-config` | `save`（用户视图，阅读提示） |

注：查看配置时注意敏感信息，保存前先确认没有别人的未完成修改。并不是每个版本都具备同样的命令。

---

如果你只有一台交换机，没事，今天就开始。不要等机柜里的设备多到自己数不过来再补作业。

参考：[Cisco Catalyst 2960-X 系统管理配置指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960x/software/15-2_7_e/configuration_guide/b_1527e_consolidated_2960x_cg/m_sm_swadmn_cg.html)。
