# 启用Telnet/SSH管理

---

嫌 Console 线短？又或者设备和你根本不在同一个房间？

给设备配管理 IP，设置远程登录，然后就不必每次去机房了。

> 首选 SSHv2。Telnet 的用户名、密码和终端内容没有传输加密，只用于隔离的实验网络或极少数暂时无法更换的老设备。不要把这些设备的管理端口映射到公网。

## 前置条件

- 设备管理地址（这里以 192.168.99.1/24 为例）已经配置，管理 PC 192.168.99.10 可以到达它。
- 已有 Console 或另一条可用的管理路径，不要在唯一远程会话里直接替换认证配置。
- 以下使用示例账号 labops 和口令占位词 REPLACE_WITH_UNIQUE_SECRET，按自己设备的要求设置强口令。示例为本地认证实验；企业使用 AAA 时不要直接覆盖既有方案。

## SSHv2 配置

<details>
<summary>思科 Cisco IOS（以常见支持 SSH 的 IOS 15 为例）</summary>

```
enable
configure terminal
hostname LAB-R1
ip domain-name lab.example
username labops privilege 15 secret REPLACE_WITH_UNIQUE_SECRET
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
end
```

部分老 IOS 可能需要先输入 `crypto key generate rsa`，再按提示选择长度；若设备已有适用密钥不要随意重新生成，以免改变客户端看到的主机指纹。

VTY 不一定只有 0–4，先通过 `show line` 确认设备实际范围。若还有 5–15 等远程线路，采用一致的认证、协议和来源限制。

可在适配设备与拓扑后增加管理来源限制，例如只允许示例管理网：

```
configure terminal
ip access-list standard MGMT-SOURCES
 permit 192.168.99.0 0.0.0.255
exit
line vty 0 4
 access-class MGMT-SOURCES in
end
```

迁移时先确认现有跳板、VPN 及管理员的真实源地址，不要未经测试就套用。

验证：`show ip ssh`、`show users`。确认新 SSH 会话正常，其他 VTY 都已限制，再 `copy running-config startup-config`。

</details>

<details>
<summary>华为 VRP（常见 AR/S 系列）</summary>

华为把 SSH 终端登录服务称为 STelnet。不是普通 Telnet。

```
system-view
rsa local-key-pair create
aaa
 local-user labops password irreversible-cipher REPLACE_WITH_UNIQUE_SECRET
 local-user labops privilege level 15
 local-user labops service-type ssh
quit
ssh user labops
ssh user labops authentication-type password
ssh user labops service-type stelnet
stelnet server enable
user-interface vty 0 4
 authentication-mode aaa
 protocol inbound ssh
 idle-timeout 10 0
quit
return
```

密钥生成通常会提示输入长度，依据设备支持范围选择至少 2048 位的 RSA（若版本支持更合适的算法可使用相应算法）。部分版本需要指定 SSH 服务源接口；应用前查型号的 SSH 配置指南。已有密钥不要覆盖。

查看 `display ssh server status`、`display users` 与 VTY 配置。需要限制 VTY 来源时可在支持的平台依据已有的基本 ACL 使用 VTY 的 `acl <编号> inbound`。先核对源 IP。

完成验证以后 `save`。

</details>

<details>
<summary>华三 H3C Comware 7（MSR 等）</summary>

```
system-view
public-key local create rsa
ssh server enable
local-user labops class manage
 password simple REPLACE_WITH_UNIQUE_SECRET
 service-type ssh
 authorization-attribute user-role network-admin
quit
ssh user labops service-type stelnet authentication-type password
line vty 0 4
 authentication-mode scheme
 protocol inbound ssh
 idle-timeout 10 0
quit
return
```

这里的 password simple 表示命令输入明文口令供设备按自身方式处理，不代表 SSH 传输明文。不同版本的密码子命令、存储格式、线路数量和密钥支持不同；先核对现场设备对应的 Comware 文档，勿把密钥及账号配置输出随意公开。

查看 `display ssh server status`、`display users`。验证后 `save`。

</details>

## 客户机怎么登录？

在 Windows、Linux、macOS 的 OpenSSH 客户端：

```
ssh labops@192.168.99.1
```

首次连接的主机指纹要通过独立可信的路径核对。若以后提示主机密钥发生改变，先检查是不是授权的换机、重置或密钥轮换，不要养成直接接受未知指纹的习惯。

## 那 Telnet 呢？

学习 Packet Tracer 或维护不支持现代 SSH 的旧设备时，在**隔离且有明确授权的实验环境**内才考虑启用 Telnet。

Cisco VTY 命令中的协议选项可设为 transport input telnet（仍需配置合法登录认证），华为/华三为 protocol inbound telnet，并可能需要另行启用 Telnet server 和用户服务类型。不推荐在日常管理使用，更不要将明文口令与业务网共享。

实验结束关闭 Telnet 服务并把 VTY 协议限制回 SSH，确认不再接受 Telnet 后保存。

## 排查：能 ping 通，但 SSH 连不上？

1. 客户端先判断是连接超时、拒绝连接、认证失败还是协商失败。每种错法排查方向都不同。
2. 检查服务状态、密钥是否存在、是否启用正确版本，以及 VTY 是否还有空闲、允许 SSH。
3. 检查管理地址是否监听、路由和 ACL 是否放行实际的管理来源。
4. 若用户名或口令认证错误，查看本地用户服务类型、AAA 方案、用户角色与日志。
5. 若旧硬件只支持过时算法，不要为了连上它而全局降低客户端安全设置；优先升级设备/软件，迁移至隔离管理网。

参考：[Cisco IOS 15M&T SSHv2](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_ssh/configuration/15-mt/sec-usr-ssh-15-mt-book/sec-secure-shell-v2.html)、[华为 AR VTY 检查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ar/en/content/ar/25_edesk_ssh_cannot_log_in/edesk_ssh_cannot_log_in_edesk002.html)、[华为 AAA SSH 服务类型](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ar/en/content/ar/25_edesk_ssh_cannot_log_in/edesk_ssh_cannot_log_in_edesk003.html)、[H3C MSR SSH 配置举例](https://www.h3c.com/en/d_202403/2058579_294551_0.htm)。本章为文档参考配置，未逐设备联机验证。
