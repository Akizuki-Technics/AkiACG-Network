# SFP 与光口
---
你买了个光模块，快乐地塞进设备，接上光纤。灯不亮。

先别骂设备。

## SFP 不是速率单位

SFP、SFP+ 是常见可插拔模块的形态/接口体系，SFP 多见于千兆，SFP+ 多见于万兆。能插进去不代表端口支持该模块的速率或编码。还有 SFP 电口模块、DAC 铜缆直连线，不是每个长得像 SFP 的东西都用光纤。

常见以太网光模块示意：

| 常见标准 | 速率 | 一般波长/介质 |
| --- | --- | --- |
| 1000BASE-SX | 1G | 850nm，多模 |
| 1000BASE-LX | 1G | 1310nm，通常单模（特定条件可多模） |
| 10GBASE-SR | 10G | 850nm，多模 |
| 10GBASE-LR | 10G | 1310nm，单模 |

距离要按模块规格和光纤类型核实。单纤 BiDi 则需要互补的收发波长配对，不能拿两只完全相同的方向型号直接连。端面（PC/UPC/APC）、跳线、连接器同样要匹配；别仅凭外壳颜色识别。长距离光模块接太短的光纤也可能因过强的接收光功率导致问题。

## 插上之前

- 确认设备端口、扩展模块、接口速率和软件对具体 PID 的兼容性。
- 确认两端速率、光学标准、波长和介质匹配。
- 确认收发方向，双纤连接通常让 A 的 Tx 接 B 的 Rx。
- 注意设备的组合口/共享通道限制，特别是 3560-X 的 C3KX-NM-10G。
- 选合适长度与功率预算；不要盲目更改兼容限制或购买无法确认规格的模块。

## 如何排查？

Cisco Catalyst 2960-X 示例（用实际端口替换 Gi1/0/49）：

```
show interfaces gigabitethernet1/0/49
show interfaces transceiver detail
show inventory
```

Huawei VRP 示例：

```
display interface GigabitEthernet 0/0/1
display transceiver interface GigabitEthernet 0/0/1 verbose
```

H3C Comware 示例：

```
display interface GigabitEthernet 1/0/1
display transceiver interface GigabitEthernet 1/0/1
display transceiver diagnosis interface GigabitEthernet 1/0/1
```

部分光模块不支持数字诊断（DDM/DOM），读不到功率不代表它坏了。温度、电压、偏置电流、Tx/Rx 功率要结合各自模块的门限来看。

举例：设备 A 的发送光功率是 -3dBm，设备 B 收到 -8dBm，那么这个方向的估算链路损耗为 5dB（这是说明 dBm 与 dB 的区别，不代表合格）。检查 B 的接收灵敏度、过载上限以及链路预算，再看另一方向。

- RX 低或没有信号：检查对端发送状态、方向、跳纤弯折、连接器清洁、光衰及模块兼容。
- 光功率看着正常但链路不通：查两端速率、协商、端口模式、是否被 shutdown、模块识别及错误日志。
- Link UP 但业务不通：再去查 VLAN、STP、IP 路由。光口不等于万事大吉。

排查过程中不要把眼睛对着光模块或光纤端面；不可见激光也可能伤眼。按现场规范关闭光源，使用合适的清洁与测量工具，维护业务光纤要先协调。

参考：[Cisco 2960-X 接口及硬件命令参考](https://spg.xgslb-v3.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960x/software/15-2_2_e/consolidated_guide/command_reference/b_consolidated_2960x_1522e_cr/b_consolidated_152ex_2960-X_cr_chapter_01010.html)、[Huawei 光口无法 UP：检查模块](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_s/en/content/s/01_edesk_optical_interface_cannot_up/edesk_optical_interface_cannot_up_edesk002.html)、[H3C Comware 7 光模块排查说明](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Security/00-Public/Diagnose___Maintain/Troubleshooting/H3C_SecPath_Security_Products_Comware_7_TG-10436/)。
