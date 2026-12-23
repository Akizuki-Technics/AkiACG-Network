# Lic 管理与升级
---
~~好像只有 Cisco 用？~~

更正一下，华为和华三也有按特性、设备或资源发放的许可。不是所有设备所有功能都需要额外许可，具体看产品和软件版本。

同一台机器有些命令怎么都找不到，不一定是你记错了。有时候是软件镜像没带，有时候是许可没开，有时候纯粹是这硬件根本不支持。先分清楚这三件事。

## 先看本机到底有什么

以 Cisco 2911 ISR G2 为例，它采用通用 IOS 镜像与软件激活机制。常见技术包包括 IP Base、SEC、DATA、UC；不等于买一台旧路由器就自动具有全部技术包。不同 IOS 版本的永久许可、评估和 RTU 机制不同。

在特权模式下查看（型号须支持）：

```
show version
show license
show license feature
show license udi
```

- PID/SN 组成设备标识的一部分，许可证可能与设备绑定。别把含序列号的输出随意公开。
- 留意状态：是否永久、评估、是否实际使用，以及是否有到期时间。
- `show version` 对照当前和下次启动时的技术包或许可级别；有的版本不展示同样的字段。

对于 3560-X，LAN Base、IP Base、IP Services 是不同软件特性集。是否支持具体协议还要看 IOS 版本、硬件和对应版本的特性列表；例如不要把 HSRP 简单认为只有 IP Services 才有。2960-X LAN Base 也不是把名称改成 IP Services 就会变成 3560-X。

有些 Catalysts 版本还提供 `show license all`；Cisco IOS XE 的 Smart Licensing 又是另一套体系，不要把 ISR G2 的命令复制到 ISR 4K。

## 如何合法升级

1. 根据实际业务需求与平台特性表确认所需软件包，向官方或授权销售取得合法授权。
2. 确认设备标识、许可适用范围、权益有效性及版本相容性。
3. 备份原配置、当前许可信息和可用镜像。
4. 对支持传统授权文件的 Cisco IOS，按厂家交付方式拷贝文件到本机，在核实 `license install ?` 及型号安装步骤后，根据合法文件路径执行，例如 `license install flash:authorized.lic`。某些 RTU/Smart Licensing 平台不走该流程。
5. 切换启动级别或应用许可按型号正式文档执行；是否必须接受协议、保存、重启以及重启范围都要提前确认。必须实际持有对应权益，不能通过命令或评估许可当作永久授权。
6. 在维护窗口生效后检查软件版本、许可状态、目标功能、原有业务和可回退性。需要 reboot 或 reload 时会影响业务。

不要购买来源不明、声称能给任何机器通用的许可文件。也别在生产网络里为了看命令多没多就开启评估特性。

## Huawei / H3C

支持许可的 VRP/Comware 型号通常提供 `display license` 等查询命令，也可用 `display version` 查看软件与硬件信息。许可绑定方法、文件后缀、激活方式、到期影响和离线授权流程都取决于设备，先找到准确的产品许可管理指南。不要把另一家的激活命令硬敲进去。

参考：
- [Cisco 2900/3900 硬件安装指南（软件许可）](https://www.cisco.com/c/en/us/td/docs/routers/access/2900/hardware/installation/guide/Hardware_Installation_Guide/Software_Licenses.pdf/1000)
- [Cisco IOS 软件激活命令参考](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/csa/command/csa-cr-book/m_csa-s1.html)
- [Cisco Catalyst 3750-X/3560-X 产品规格与特性集](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-3560-x-series-switches/data_sheet_c78-584733.html)。
