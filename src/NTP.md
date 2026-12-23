# 联网同步时间
---
去年十二月的日志和今天的日志混在一起，究竟是设备从未来穿越过来了，还是它压根没对过时间？

大概率是后者。

## NTP 是干什么的？

NTP（Network Time Protocol）通过网络同步时钟，一般使用 UDP 123。时区只是显示时间的规则，不等于时钟已经同步。建议内网部署可靠的上游 NTP 服务，让一整个机房的设备使用共同时间基准。

假设我们实验网的时间服务器地址为 192.0.2.123（文档示例地址，换成你实际可达的服务器）；设备已经有管理 IP 与正确路由。

<details>
<summary>思科 Cisco IOS</summary>

```
enable
configure terminal
clock timezone CST 8
ntp server 192.0.2.123
end
show clock detail
show ntp associations
show ntp status
```

如果有多个可靠服务器，可以另外配置。CST 只是这里自定义的时区名，UTC+8 靠的是后面的数字。

确认同步后执行 `copy running-config startup-config`。

不要为了让状态看上去正常随手加 `ntp master`；它会使本机成为时间源，并不意味着时间真的准确。

</details>

<details>
<summary>华为 Huawei VRP</summary>

以常见 S/AR 系列旧 VRP 为例：

```
system-view
clock timezone CST add 08:00:00
ntp-service unicast-server 192.0.2.123
return
display clock
display ntp-service sessions
display ntp-service status
```

某些版本使用 `ntp unicast-server` 与相应的 `display ntp` 命令，另有全局启用/禁用及源接口限制。先用 `ntp-service ?`、`ntp ?` 确认当前设备的写法。部分新设备采用候选配置，需要 commit 才生效。

确认状态正常后保存 `save`。

</details>

<details>
<summary>华三 H3C Comware 7（以 MSR 路由器为例）</summary>

```
system-view
clock protocol ntp
clock timezone CST add 08:00:00
ntp-service enable
ntp-service unicast-server 192.0.2.123
return
display clock
display ntp-service sessions
display ntp-service status
```

确认当前版本是否需要选择 clock protocol、显式启用 NTP；若不识别，查该型号命令手册，不能生搬硬套。确认同步再 `save`。

</details>

## 没同步咋办？

1. 先从管理地址检查路由和服务器可达性。Ping 得通也不代表 UDP 123 得通。
2. 核对防火墙、ACL、VRF/VPN 实例以及请求的源地址。回程也要通。
3. 确认服务器真的提供 NTP 服务、它自身已同步，而不是仅仅拥有一个能 Ping 的 IP。
4. 别敲完命令一秒就下结论。多看几次关联状态及 reach 数值，等待设备完成时钟选择。
5. 如果时钟偏差特别大，依对应平台维护流程校正，生产设备不可随意跳变时间。

成功标准是状态显示已经同步并且选中预期时间源，时间正确；不是命令没有报错。

内网服务不要无条件开放到公网。允许设备访问可信服务器，条件允许时配置 NTP 认证（两端密钥 ID、算法、密钥须一致）。

参考：[Cisco 2960-X 系统管理/NTP 配置](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960x/software/15-2_7_e/configuration_guide/b_1527e_consolidated_2960x_cg/m_sm_swadmn_cg.html)、[H3C MSR Comware 7 NTP 示例](https://www.h3c.com/en/d_202403/2058664_294551_0.htm)。
