# 功能模块
---
有些朋友可能看到路由器尾部的一排挡板，又或者是交换机正面突然缺了一块，以为自己买到一台缺零件的设备。

很多时候那就是扩展槽。可别看见能塞进去就塞。

## 思科 2911

ISR G2 2900/3900 系列是模块化路由器，但不同机箱，槽位数量、板卡与功能都不一样。

| 常见名称 | 大概用处 |
| --- | --- |
| EHWIC | WAN/串行/以太网一类的接口扩充，如 EHWIC-4ESG |
| SM | Service Module 槽；某些型号提供交换、计算等服务模块 |
| ISM | Internal Service Module，内部扩展模块 |
| SRE | Services Ready Engine，一类服务计算模块；不是单纯的 RJ45 网卡 |

例如 EHWIC-4ESG 是以太网交换扩展卡，不能直接把每个口都当成独立的三层路由口；依型号看其二/三层功能、VLAN、内部连接能力。SRE 是否能跑某个系统还需要看处理器、内存、存储、固件与官方支持，别把单纯的插槽兼容当成系统兼容。

2911、2921、2951 以及 3925/3945 不是同一台主机。购买前看完整模块兼容表和安装手册，不要照抄大哥型号的配置。

## 思科 3560-X

这台交换机的扩展网络模块是前面板上联模块。比如：

| 模块 | 用处 |
| --- | --- |
| C3KX-NM-1G | 四个 1G SFP 槽 |
| C3KX-NM-10G | 1G/10G 光口组合，最多两个 10G SFP+；其四个物理插槽共享规则，不能想当然全部同时跑万兆 |
| C3KX-NM-10GT | 两个支持 1G/10G 的电口，依对应配置 |
| C3KX-SM-10G | 支持 1G/10G 上联的服务模块，含特定服务功能 |

2960-X 的后置堆叠模块属于另一系列；3560-X 是独立交换机，不能因为机身设计接近 3750-X 就把它当成 StackWise 机型。2960-X FlexStack-Plus 等选件按型号兼容表来选。

## 华为、华三设备

AR/MSR 路由器、模块化交换机也有接口卡、处理/业务板、交换网板、电源及风扇等扩展模块。具体槽位、卡型、板载资源配额、是否需许可与热插拔都由机箱决定，同品牌不同系列也不要混插。

## 装完了，如何确认？

Cisco 常用 `show inventory`、`show version`、`show interfaces`，再看所支持的 `show platform`、`show diag` 等。Huawei / H3C 常用 `display device`、`display version`、`display interface brief`，型号支持时查询电子标签与告警状态。

如果插卡后没出现新增接口：

1. 模块是否被识别，PID、VID 是否正确？
2. 对应槽位类型、软件版本是否支持？
3. 是否需要模块自身初始化、特性配置、许可或者在维护窗口重启？
4. 接口的名称和编号是否改变？别继续照着老的 G0/1 配。
5. 看告警、供电与散热状态，不要无依据热插拔。

**安全提示：** 热插拔能力取决于具体板卡、槽位、厂商安装步骤，不是整机支持热插拔就什么都可以带电拔。按安装说明断电或停用对应业务，注意静电防护、空挡板安装和电源容量。不要让 PoE 预算、双电源或冗余被忽略。

配置接口并验收业务后，Cisco 保存 `copy running-config startup-config`，VRP / Comware 保存 `save`。设备型号和槽位变化最好一并写入台账。

参考：[Cisco 2900/3900 硬件安装指南](https://www.cisco.com/c/en/us/td/docs/routers/access/2900/hardware/installation/guide/Hardware_Installation_Guide/Overview.html)、[Cisco 3750-X/3560-X 网络模块安装指南](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/hardware/install/notes/net_mod_note.html)。
