# 文件操作
---
对着设备敲了半天命令，好不容易配通了。突然断电。

恭喜，你想起来自己忘记保存了。

## 运行配置、启动配置、文件系统

Cisco 的 running-config 是正在生效的配置，startup-config 是启动时读取的配置。flash: 是常见的文件系统前缀，老设备存系统镜像的介质可能还有别的名字。Huawei VRP 和 H3C Comware 有当前配置、下次启动配置文件及 flash:/ 等存储位置。不要默认任何设备的目录结构都一样。

| 操作 | Cisco IOS | Huawei / H3C（常见命令） |
| --- | --- | --- |
| 列目录 | `dir flash:` | `dir` |
| 查看当前配置 | `show running-config` | `display current-configuration` |
| 查看启动配置 | `show startup-config` | `display saved-configuration` |
| 保存 | `copy running-config startup-config` | `save` |
| 查看将用的启动文件 | `show boot` / `show bootvar`（依平台） | `display startup` |

## 备份，再变更

Cisco IOS 在确认有空间且 flash 文件系统存在时，可执行：

```
dir flash:
copy running-config flash:access-before.cfg
copy startup-config flash:access-startup-before.cfg
dir flash:
```

这只是本地备份。把备份文件再传到受控的管理服务器（新版优先 SCP/SFTP）。IOS 支持 SCP 的版本，可以使用 `copy flash:access-before.cfg scp:`，按交互提示核对远端地址、账号和目标目录；不支持 SCP 的设备请使用该设备安全的导出途径。文件复制成功不代表远端备份能恢复，去服务器上确认大小和内容并登记版本。

VRP/Comware 设备先以 `display startup` 和 `dir` 确认配置文件及存储位置。合法的本地配置可在支持的型号上用 `save <备份文件名>` 另存，或者复制已保存的配置文件。先用 `save ?` 了解默认动作，避免改变下次启动文件；再次检查 `display startup`。通过该型号支持的 SFTP/SCP 导出。在实验隔离网里有时会遇到只会用 TFTP 的老机器，TFTP 没有加密认证，别在生产网发送含密钥、凭据的配置。

## 恢复配置需要留意什么

- Cisco `copy 文件 running-config` 会合并，而不一定清除旧配置。不要当它等价于覆盖或回滚。
- 指定配置为下次启动文件会影响设备重启后的行为，需要核对业务窗口和配置是否匹配设备。不要为了验证而随便 reload。
- 各厂商配置替换/回滚机制并不相同，请优先采用当前版本正式支持的方法，先在隔离环境验证。恢复前确认有 Console 或带外入口，避免把自己关在门外。
- 备份加密、访问控制与版本留存很重要。公开日志或提交 GitHub 前脱敏；有的密码看起来像乱码并不代表无法还原。

## 关于系统镜像

从官方渠道获取适用于准确 PID、内存和启动器版本的镜像，核验校验和、签名及升级前置条件。先检查空间、当前与下次启动目标，保留可回退版本。没有把握不要删镜像，也不要格式化设备的 flash。不要因为 flash 满了就【清理】整个文件系统；配置、VLAN 数据、许可、系统镜像可能都在那儿。

参考：[Cisco IOS Configuration Fundamentals：copy](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/Cisco_IOS_Configuration_Fundamentals_Command_Reference/C_commands.html)。
