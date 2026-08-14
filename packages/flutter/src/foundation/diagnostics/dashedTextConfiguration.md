---
title: dashedTextConfiguration
slug: dashedTextConfiguration-variable
---

与 [sparseTextConfiguration] 相同，唯一区别是连接父节点与子节点的线条是虚线。

示例：

<root_name>: <root_description> │ <property1> │ <property2> │ ... │ <propertyN> ├─<normal_child_name>: <child_description> ╎ │ <property1> ╎ │ <property2> ╎ │ ... ╎ │ <propertyN> ╎ │ ╎ └─<child_name>: <child_description> ╎ <property1> ╎ <property2> ╎ ... ╎ <propertyN> ╎ ╎╌<dashed_child_name>: <child_description> ╎ │ <property1> ╎ │ <property2> ╎ │ ... ╎ │ <propertyN> ╎ │ ╎ └─<child_name>: <child_description> ╎ <property1> ╎ <property2> ╎ ... ╎ <propertyN> ╎ └╌<dashed_child_name>: <child_description>' <property1> <property2> ... <propertyN>

See also:

- [DiagnosticsTreeStyle.offstage], uses this style for ASCII art display.
