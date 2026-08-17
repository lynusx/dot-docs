---
title: SemanticsRole
slug: SemanticsRole-enum
---

用于描述某个语义节点角色的枚举。

这些角色会被翻译为各平台各自的原生无障碍角色。

## 枚举值

### none

不代表任何角色。

### tab

一个标签页按钮。

另请参阅：

- [tabBar]，标签页按钮容器所对应的角色。

### tabBar

包含各个标签页按钮。

另请参阅：

- [tab]，标签页按钮所对应的角色。

### tabPanel

某个标签页的主要显示区域。

### dialog

一个弹出对话框。

### alertDialog

一个警告对话框。

### table

一种包含按行列排列数据的表格结构。

另请参阅：

- 表格相关角色 [cell]、[row]、[columnHeader]。

### cell

[table] 中一个不包含列或行标题信息的单元格。

另请参阅：

- 表格相关角色 [table]、[row]、[columnHeader]。

### row

[table] 中一行 [cell] 或 [columnHeader]。

另请参阅：

- 表格相关角色 [table]、[cell]、[columnHeader]。

### columnHeader

[table] 中包含某一列标题信息的单元格。

另请参阅：

- 表格相关角色 [table]、[cell]、[row]。

### dragHandle

用于在内容间拖动的控件。

例如 [ReorderableList] 的拖动手柄。

### spinButton

一个点按即可在内容间循环切换的控件。

例如 [CalendarDatePicker] 的上一月/下一月按钮。

### comboBox

一个带有下拉列表框的输入字段。

例如 [DropdownMenu]。

### menuBar

[menu] 的一种展现形式，通常保持可见，通常水平排列。

例如 [MenuBar]。

### menu

一个始终可见的控件列表，或一个可以打开和关闭的组件。

例如 [MenuAnchor] 或 [DropdownButton]。

### menuItem

由 [menu] 或 [menuBar] 创建的下拉列表中的一项。

另请参阅：

- [menuItemCheckbox]，带复选框的菜单项，也可在 [menu] 和 [menuBar] 中使用。
- [menuItemRadio]，带单选按钮的菜单项，同样由 [menu] 或 [menuBar] 使用。

### menuItemCheckbox

由 [menu] 或 [menuBar] 创建的下拉列表中一个带复选框的项。

另请参阅：

- 菜单相关角色 [menuItem] 和 [menuItemRadio]。

### menuItemRadio

由 [menu] 或 [menuBar] 创建的下拉列表中一个带单选按钮的项。

另请参阅：

- 菜单相关角色 [menuItem] 和 [menuItemCheckbox]。

### list

一个以垂直或水平布局显示多个 [listItem] 的容器。

例如 [LisView] 或 [Column]。

### listItem

[list] 中的一项。

### form

表示一个表单的区域。

### tooltip

悬停在某个组件上时显示的、提供上下文说明的弹出框。

### loadingSpinner

一个旋转的图形对象，表示应用正忙。

例如 [CircularProgressIndicator]。

### progressBar

一个以数字显示进度的图形对象。

例如 [LinearProgressIndicator]。

### hotKey

一个允许用户输入组合键或按键序列的键盘快捷键字段。

例如 [Shortcuts]。

### radioGroup

一组单选按钮。

### status

一个提供参考性信息、但不足以构成 [alert] 的组件。

例如网页的加载消息。

### alert

一个提供重要且通常具有时效性信息的组件。

alert 角色只应用于需要用户立即关注的信息，例如：

- 表单字段中输入了无效值。
- 用户的登录会话即将过期。
- 与服务器的连接已断开，因此本地更改将不会被保存。

### complementary

一个与主要内容相关的辅助性区块。

complementary 是地标（landmark）角色之一，可用于描述侧边栏或信息突出框。

更多信息参阅：https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/complementary_role

### contentInfo

一个用于页脚的区块，包含版权信息、导航链接、隐私声明等标识性信息。

contentInfo 是地标（landmark）角色之一。更多信息参阅：https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role

### main

文档的主要内容。

此区块由与文档核心主题直接相关或对其加以展开的内容，或应用的主要功能构成。

此角色是地标（landmark）角色之一。更多信息参阅：https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/main_role

### navigation

网页中包含导航链接的区域。

此角色是地标（landmark）角色之一。更多信息参阅：https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/navigation_role

### region

一段足够重要、但无法用 main、contentinfo、complementary 或 navigation 等其他地标角色描述的内容区块。

更多信息参阅：https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/region_role
