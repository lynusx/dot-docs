---
title: errorTextConfiguration
slug: errorTextConfiguration-variable
---

在节点周围绘制方框、忽略与父节点连接线的配置。

如果嵌套在树中，此节点最好显示在属性框内，而不是作为传统的子节点。

用于在异常的详细描述周围绘制装饰性方框。

示例：

══╡ <name>: <description> ╞═════════════════════════════════════ <body> ... ├─<normal_child_name>: <child_description> ╎ │ <property1> ╎ │ <property2> ╎ │ ... ╎ │ <propertyN> ╎ │ ╎ └─<child_name>: <child_description> ╎ <property1> ╎ <property2> ╎ ... ╎ <propertyN> ╎ ╎╌<dashed_child_name>: <child_description> ╎ │ <property1> ╎ │ <property2> ╎ │ ... ╎ │ <propertyN> ╎ │ ╎ └─<child_name>: <child_description> ╎ <property1> ╎ <property2> ╎ ... ╎ <propertyN> ╎ └╌<dashed_child_name>: <child_description>' ════════════════════════════════════════════════════════════════

See also:

- [DiagnosticsTreeStyle.error], uses this style for ASCII art display.
