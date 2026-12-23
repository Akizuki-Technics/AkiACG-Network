# 启用全局模式口令

---

这个标题其实说的是两件事：进入设备的 CLI，和拿到设备的管理权限。

思科这两步你应该已经见过了：登陆时提示符是 Switch>；敲 enable 以后变成 Switch#。只有具备相应权限，才能进一步 configure terminal。

## 思科：设置 enable secret

从已经授权的特权 EXEC 模式进入配置模式。以下示例中的 REPLACE_WITH_UNIQUE_SECRET 是占位词，请换成独立强口令，不要原样复制。

```
enable
configure terminal
enable secret REPLACE_WITH_UNIQUE_SECRET
end
```

### enable password 和 enable secret 有什么区别？

传统 `enable password` 可能按明文或弱混淆方式存储，而 `enable secret` 会使用单向口令散列，且两者同时存在时通常使用 secret 进行特权认证。

老 IOS 可能只能使用 Type 5（MD5，已不够强）；支持 Type 8/9 的新软件可使用对应的现代散列算法，例如支持的 IOS XE 版本上的 `enable algorithm-type scrypt secret <口令>`。先查设备帮助，不要把新版语法一股脑塞给 2911。

`service password-encryption` 的传统 Type 7 口令混淆并不是强加密。不要为了「配置中看不见明文」就把它当成安全措施。

## 华为和华三呢？

并不存在一条与 Cisco enable secret 完全对应的通用命令。

华为 VRP 通过用户级别、AAA 等方式授权。如果是本地 AAA 管理账户，可在 AAA 视图中使用该版本支持的口令散列方式，并指定权限。例如对一台支持以下语法的 AR（有预留管理路径，且尚未修改登录方式）：

```
system-view
aaa
 local-user labops password irreversible-cipher REPLACE_WITH_UNIQUE_SECRET
 local-user labops privilege level 15
quit
return
```

对应服务类型及登录方式见 [Telnet/SSH](TelnetSSH.md)。部分旧 VRP 版本只有不同的 password 子命令，新版本也可能使用用户组等授权方式，请按设备说明选择。

H3C Comware 7 主要使用角色（RBAC），例如 `network-admin` 是全局管理角色，而 `network-operator` 通常用于查看。为授权人员创建独立账户以后，在本地用户视图明确分配所需角色；不需要维护全网的人，不要一律赋予 network-admin。旧 Comware 及有 super 提权需求的设备应依据对应版本说明配置，不照抄 Cisco 的 enable secret。

## 配完以后

- Cisco：保留原有管理会话，另开低权限 SSH 会话，尝试 enable，确认密码有效且只能在授权后取得特权。
- 华为/H3C：验证新账号的服务类型和授权级别/角色，测试只读账号确实无法随意改配置。
- 确认无误再保存：Cisco `copy running-config startup-config`；华为、H3C 用户视图 `save`。

如果配置已经使用 TACACS+、HWTACACS 或 RADIUS 等 AAA 方式，登录与提权可能由外部服务器处理，单改本地口令并不一定改变登录结果。这种情况下先查原有认证方案，不要覆盖。

👉 只加 enable secret 而没有配置 Console/VTY 登录认证，不等于设备就安全了。

参考：[Cisco 口令与权限参考](https://www.cisco.com/c/en/us/td/docs/routers/secure-routers/sec-8100-series/software-config-guide/cisco-8100-series-secure-routers-software-configuration-guide/sec_router_access_pwd_privilege.html)、[华为 AAA 用户检查](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ar/en/content/ar/25_edesk_ssh_cannot_log_in/edesk_ssh_cannot_log_in_edesk003.html)、[H3C Comware 7 安全加固](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Switches/00-Public/Configure___Deploy/Security_Hardening/Hardening_H3C_Comware_7_Switches-Long/)。示例未逐设备实测。
