# 系统变量

---

这里的「系统变量」不一定是你在 Linux 里见到的环境变量。

我们只是想让 CLI 用起来稍微顺手一些。有些是当前终端的设置，有些是设备永久配置，千万不要弄反。

## 1. 关闭分页

当你查看一份几百行的配置时，显示到一半，它突然给你来一个 More。

其实这是为了让你有时间看清楚。如果你正在把配置保存到本地整理，可以临时关掉。

| 操作 | 思科 | 华为 VRP | 华三 Comware 7 |
|---|---|---|---|
| 当前会话关闭分页 | terminal length 0 | screen-length 0 temporary | screen-length disable |
| 恢复分页 | terminal length 24（示例） | 恢复原来的行数或重新登录 | undo screen-length disable |

Cisco 和华为执行示例时请先回到用户/特权视图。这里 24 是示例，恢复时应使用原配置的值。华三用 undo 取消当前会话的临时禁用设置。

在当前会话临时设置，不需要专门保存。这种干净的办法比强制所有用户永久关闭分页好多了。

## 2. 设置终端的空闲超时时间

去接杯咖啡回来，SSH 连接被关闭了。

这一般不是什么故障，是超时机制。生产环境的远程终端不应该一直挂着不退出，可以按公司的要求设成合理的时间，例如 10 分钟。

| 厂商 | 对应设置（VTY 线路视图内） |
|---|---|
| Cisco | exec-timeout 10 0 |
| 华为 | idle-timeout 10 0 |
| 华三 | idle-timeout 10 0 |

后面两个数分别代表分钟和秒。实际视图、支持范围与默认值查型号文档；只配置了 VTY 0–4 并不意味着设备的其余线路也设置好了。

Cisco 示例：

```
configure terminal
line vty 0 4
 exec-timeout 10 0
end
```

华为：

```
system-view
user-interface vty 0 4
 idle-timeout 10 0
quit
return
```

华三 Comware 7：

```
system-view
line vty 0 4
 idle-timeout 10 0
quit
return
```

核对设备 VTY 实际数量与既有配置。不要把 0 分 0 秒当成「立即退出」使用，它在常见版本中反而会禁用超时。

## 3. 为什么我的命令输入到一半被日志打断了

Cisco 在 Console 或 VTY 线路视图支持 `logging synchronous`，用于避免提示和系统日志影响 CLI 输入体验；并不是关闭系统日志。

例如需要调整 Console 0：

```
configure terminal
line console 0
 logging synchronous
end
```

其他厂商的终端监视与信息中心命令体系并不一样，先查看当前设备版本相关的终端命令。生产设备不要为美观随手把日志功能关了，故障排查时还指望这些信息呢。

## 4. 拼错命令以后卡了半天？

老 Cisco IOS 上敲错一个命令时可能会把它当作待解析的主机名，出现 Translating... 的提示。可用支持的中断快捷键 Ctrl+Shift+6 停止等待。

如果是独立实验室且确实不需要设备的 DNS 查询，才考虑全局 `no ip domain-lookup`（命令形式视版本而定）。生产环境禁用 DNS 可能影响依赖主机名解析的业务，别随便改。

## 5. 最后别忘了检查

- Cisco `show terminal`、`show line`、`show running-config`。
- 华为、华三 `display current-configuration` 与对应用户线路信息，具体命令参照版本帮助。

临时终端修改可在新会话核对其作用范围；永久修改确认另一连接仍可登录、超时符合要求，再 Cisco `copy running-config startup-config` 或华为/华三 `save`。

参考：[Cisco IOS exec-timeout 参考](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/cf_command_ref/D_through_E.html)、[H3C Comware 7 CLI](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Security/00-Public/Reference_Guides/Command_References/H3C_IPS_Comware_7_CR%28R8560_R8660%29/01/202205/1607534_294551_0.htm)、[H3C MSR Comware 7 基础配置](https://www.h3c.com/en/d_202004/1283136_294551_0.htm)。文档示例，非逐型号实测。
