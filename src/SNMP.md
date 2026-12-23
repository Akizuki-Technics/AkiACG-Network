# 简单监控配置
---
你有没有想过，每天登录几十台交换机看流量统计这件事，本来可以交给机器干？

这里介绍 SNMP（简单网络管理协议）。Zabbix、LibreNMS 等网管工具都能用它读取设备状态。不同型号支持的 MIB/OID 不一定一样。

| 版本 | 大致特点 |
| --- | --- |
| v1 / v2c | 依赖团体字，不能为数据提供加密；不建议新部署 |
| v3 | 支持身份认证及加密，推荐 authPriv |

轮询通常由网管向设备 UDP 161 发起；Trap/Inform 则是设备通知网管，通常用 UDP 162。接下来先把只读轮询做好。

假定网管服务器地址是 192.0.2.20，监控用户 monitor。以下 AUTH_SECRET 与 PRIV_SECRET 只是占位文本，要换成两个不同的高强度密码，不能原样部署。

## 思科 IOS（2960-X 15.2E 示例）

```
enable
configure terminal
ip access-list standard NMS-ONLY
 permit host 192.0.2.20
exit
snmp-server view MON-READ iso included
snmp-server group MON v3 priv read MON-READ access NMS-ONLY
snmp-server user monitor MON v3 auth sha AUTH_SECRET priv aes 128 PRIV_SECRET
end
show snmp group
show snmp user
```

这里没给组设置 write view，因此只提供普通只读轮询。SHA 是旧设备常见的 SHA-1 选项；新版本支持更强算法时，双方协商使用更强方案。设备型号/加密镜像不同，AES 等选项可能不支持。

小提醒：某些 IOS 版本不会在 running-config 中显示 SNMPv3 用户，别以为没配置成功，去看 show snmp user。

确认网管访问正常且其他地址被拒绝后，保存 `copy running-config startup-config`。

## Huawei VRP

以下是常见 S 系列的 v3 USM 配置思路（命令按版本分为交互密码和同行密码写法）。

```
system-view
acl number 2000
 rule 5 permit source 192.0.2.20 0
quit
snmp-agent sys-info version v3
snmp-agent mib-view included MON-READ iso
snmp-agent group v3 MON privacy read-view MON-READ acl 2000
snmp-agent usm-user v3 monitor group MON
snmp-agent usm-user v3 monitor authentication-mode sha
snmp-agent usm-user v3 monitor privacy-mode aes128
return
display snmp-agent group
display snmp-agent usm-user
```

认证、加密命令若提示请输入密码，按提示分别输入；旧版可能需要在同一条命令写入密码，使用 `?` 确认，别把真实密码记到公开文档。如果该型号要求设置 SNMP 监听源接口，选用管理接口，并确认管理 ACL 已生效。按设备提交机制生效，测试后 `save`。

## H3C Comware 7

Comware 的视图、ACL、用户组/RBAC 管理存在版本区别。在实际型号的 SNMP 指南中选择 v3 only、authPriv、只读视图/角色，加 ACL 限制网管 IP；可用 `display snmp-agent group`、`display snmp-agent usm-user` 检查配置。不要把 VRP 的组参数、密码输入方式直接当成 Comware 的语法。参考本页末尾的 H3C 官方指南，配置验证后 `save`。

## 如何验收？

从网管上新增设备，使用 v3 authPriv、用户名 monitor、相同算法和密码，尝试读取 sysName.0（1.3.6.1.2.1.1.5.0）。名称对上以后再逐步监控接口流量、错误与 CPU 等。

- Timeout：先查 IP、UDP 161、ACL、VRF、端口监听。
- Authentication error：核对用户名、认证和加密算法及密码，也检查 engine ID 变化。
- Some OIDs unavailable：检查视图和设备所支持的 MIB，不要随便扩大为读写权限。
- 监控数据突变：旧设备计数器可能溢出或重置，优先选适合高速口的 64 位计数器。
- 访问测试后再开 Trap；告警无法收到要检查目标地址、端口 162 与安全参数。

不要用 public/private 这类常见团体字，也不要将监控端口裸露在互联网。已经存在 v1/v2c 用户的环境应先完成迁移，再检查和移除原团体配置，避免悄无声息地破坏现网监控。

参考：[Cisco Catalyst 2960-X SNMP 配置](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960x/software/15-2_4_e/configurationguide/b_1524e_consolidated_2960x_cg/b_1524e_consolidated_2960x_cg_chapter_010110.html)、[Huawei SNMP 用户参数检查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/cn/content/s/32_SNMP_Interaction_Error/edesk_SNMP_Interaction_Error_edesk003.html)、[H3C Comware 7 交换机安全加固指南](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Switches/00-Public/Configure___Deploy/Security_Hardening/Hardening_H3C_Comware_7_Switches-Long/?CHID=1157741)。
