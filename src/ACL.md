# ACL访问控制

---

ACL（Access Control List）说白了就是给设备列一张单子：遇到符合这些条件的数据包，是让它过去，还是丢掉。

在 [NAT](NAT.md) 里面我们已经见过 ACL 了。但那时候 ACL 是用来匹配需要转换的流量。**定义 ACL 不代表流量自动被拦截。你还要在正确的功能和方向引用它。**

## 基本与高级

| 功能 | Cisco IOS | 华为 VRP / H3C Comware |
|---|---|---|
| 仅匹配源 IPv4 地址 | 标准 ACL（1–99、1300–1999） | 基本 ACL（2000–2999） |
| 匹配源、目的、协议、端口等 | 扩展 ACL（100–199、2000–2699） | 高级 ACL（3000–3999） |

注意，是反掩码，不是子网掩码。

| 地址范围 | 通配符 |
|---|---|
| 192.168.10.0/24 | 0.0.0.255 |
| 192.168.10.64/26 | 0.0.0.63 |
| 192.168.10.11 单个主机 | 0.0.0.0 |

常规配置顺序下，一条流量匹配到第一条符合条件的规则，后面的规则就不看了。Cisco ACL 末尾有隐式拒绝；华为和华三的未命中处理要看引用方式和设备配置，别照搬思科的结论。

## 实战：禁止访客访问办公网

假设访客网络为 192.168.20.0/24，办公网为 192.168.10.0/24。希望访客仍能访问其他网络，但不能进入办公网。

路由器或三层交换机的访客侧三层接口作为入口。已有正确的 VLAN、地址和路由。接口编号需按照你的设备修改。这里不改现有路由，只过滤访客发来的 IPv4 流量。

<details>
<summary>思科 Cisco IOS</summary>

```
enable
configure terminal
ip access-list extended GUEST-IN
 10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 20 permit ip any any
exit
interface GigabitEthernet0/0
 ip access-group GUEST-IN in
end
```

如果访客网关是 SVI，应在支持三层 ACL 的对应 VLAN 接口上应用，而不是随便找一个物理上联端口。

检查：

```
show ip access-lists GUEST-IN
show ip interface GigabitEthernet0/0
```

</details>

<details>
<summary>华为 VRP</summary>

```
system-view
acl 3000
 rule 5 deny ip source 192.168.20.0 0.0.0.255 destination 192.168.10.0 0.0.0.255
 rule 10 permit ip
quit
interface GigabitEthernet0/0/0
 traffic-filter inbound acl 3000
quit
return
display acl 3000
display current-configuration interface GigabitEthernet0/0/0
```

</details>

<details>
<summary>华三 H3C Comware 7</summary>

```
system-view
acl advanced 3000
 rule 5 deny ip source 192.168.20.0 0.0.0.255 destination 192.168.10.0 0.0.0.255
 rule 10 permit ip
quit
interface GigabitEthernet1/0/1
 packet-filter 3000 inbound
quit
return
display acl 3000
display packet-filter
```

不同版本对 ACL 视图的完整输入、硬件统计命令等有差异，请先查对应型号的帮助。

</details>

注意：这是一个「拒绝指定网段、放行其余」的策略，不是全面的访客隔离方案。仍要按实际需要阻断其他内网及设备管理地址；若 DNS 等必要服务部署在办公网，需要按设计先明确允许访问对应服务器和端口。IPv6 应另行配置对应的 IPv6 策略。

## 如何验证

- 访客 PC 访问办公网的授权测试主机，应当失败。
- 访客 PC 访问其他允许的测试网络，应当成功。
- 查看 ACL 规则与接口引用，若设备支持对应的命中统计，再核对命中数是否增长。
- 检查回程是否符合设计。普通 ACL 是无状态过滤，禁止访客发往办公网会连同其对办公网请求的回包一起阻断；如果需要区分新建连接和回包，应采用支持状态检测的防火墙等功能。

### 常见坑

- in/out 是相对于设备接口，不是相对于你坐着的电脑。
- 如果两个主机在同一个 VLAN，流量通常不经过三层网关，网关 ACL 自然管不到它。可按需求使用交换机支持的端口 ACL、VLAN ACL 或进一步分段。
- 用 ACL 匹配 NAT、QoS 这样的功能时，permit/deny 的意义不完全等于转发放行/拒绝。
- 修改前先查询接口已有的规则。一把覆盖不是好办法。

验证完成，Cisco 使用 `copy running-config startup-config`；华为、华三在用户视图使用 `save` 并确认。

参考：[Cisco IOS 15E Named ACL](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/15-e/sec-data-acl-15-e-book/sec-acl-named.html)、[华为 ACL 原理](https://info.support.huawei.com/info-finder/encyclopedia/en/ACL.html)、[H3C MSR Comware 7 ACL 配置举例](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Routers/00-Public/Configure___Deploy/Configuration_Examples/H3C_CE-17339/12/202403/2058648_294551_0.htm)。示例为文档整理，非实机测试记录。
