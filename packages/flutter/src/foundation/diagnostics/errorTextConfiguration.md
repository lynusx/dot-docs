---
title: errorTextConfiguration
slug: errorTextConfiguration-variable
---

Configuration that draws a box around a node ignoring the connection to the parents.

If nested in a tree, this node is best displayed in the property box rather than as a traditional child.

Used to draw a decorative box around detailed descriptions of an exception.

Example:

══╡ <name>: <description> ╞═════════════════════════════════════ <body> ... ├─<normal_child_name>: <child_description> ╎ │ <property1> ╎ │ <property2> ╎ │ ... ╎ │ <propertyN> ╎ │ ╎ └─<child_name>: <child_description> ╎     <property1> ╎     <property2> ╎     ... ╎     <propertyN> ╎ ╎╌<dashed_child_name>: <child_description> ╎ │ <property1> ╎ │ <property2> ╎ │ ... ╎ │ <propertyN> ╎ │ ╎ └─<child_name>: <child_description> ╎     <property1> ╎     <property2> ╎     ... ╎     <propertyN> ╎ └╌<dashed_child_name>: <child_description>' ════════════════════════════════════════════════════════════════

See also:

- [DiagnosticsTreeStyle.error], uses this style for ASCII art display.

