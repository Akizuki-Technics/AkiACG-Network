# Banner

---

当你登录一个设备的时候，有时会看到一段欢迎词，或者一句「非授权人员禁止登录」。

这东西就是 Banner。好看归好看，但在公司里它通常还有一个用途：提醒维护人员这里是哪里的设备、使用规则是什么。

## 思科 Cisco

思科有几种经常用到的 Banner：

| 类型 | 用途 |
|---|---|
| motd | 日常公告 |
| login | 登录认证前的提示 |
| exec | 成功进入 EXEC 后的提示 |

举个例子，你想要所有连接设备的人看到一段使用提醒：

```
enable
configure terminal
banner login %
Authorized access only.
%
banner exec %
Welcome to the network laboratory.
%
end
```

百分号不是固定语法，它是这次选择的分隔符。第一个 % 表示开始，第二个 % 表示结束。正文里面如果也打了 %，会在你意想不到的地方结束。

再开一个新的登录会话检查效果。删除对应提示可使用 `no banner login` 与 `no banner exec`。

## 华为与华三

华为 VRP 的常见语法是：

```
system-view
header login information "Authorized access only."
header shell information "Welcome to the network laboratory."
return
```

H3C Comware 的常见语法是：

```
system-view
header login "Authorized access only."
header shell "Welcome to the network laboratory."
return
```

VRP 某些版本支持文本方式及文件方式，Comware 还可能有 motd、legal、incoming；各版本对引号或分隔符的解析有区别。如果设备提示继续输入内容，按照屏幕提示输入正文及结束字符。

## 注意

- 中文字符或 ASCII Art 是否能正确显示还取决于设备和终端字符集。出现问号和错位时先试试简单的 ASCII 字符。
- Banner 在认证之前可能被未授权人员看见。不要把设备内部 IP、联系方式（除非打算公开）、账号、口令或详细设备型号写进去。
- Banner 不是一道安全防线，不会代替 ACL、账号或加密协议。
- 在另一个终端实际重新连接，验证内容和显示阶段正常，再保存（Cisco `copy running-config startup-config`，华为及华三用户视图 `save`）。

参考：[Cisco IOS Banner 命令](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/Cisco_IOS_Configuration_Fundamentals_Command_Reference/A_through_B.html)、[H3C MSR CLI 配置指南](https://www.h3c.com/en/d_202004/1283136_294551_0.htm)。示例未逐设备实测，华为语法以实际 VRP 版本的帮助及命令参考为准。
