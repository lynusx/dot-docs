---
title: SystemMouseCursors
slug: SystemMouseCursors-class
---

系统 [MouseCursor] 的集合。

系统光标是当前平台提供的标准鼠标光标，无需外部资源即可使用。

[SystemMouseCursors] 是 Flutter 所支持的每个平台的系统光标的超集，因此其中一些对象可能会映射到相同的结果，或回退到 [basic] 箭头。此映射关系由 Flutter 引擎定义。

光标应根据其使用场景来命名，而非根据外观，因为不同平台针对同一使用场景（虽然不常见）可能会使用不同的形状。

## 静态属性

### alias

表示当前操作将创建该项目的别名或快捷方式的光标。

通常形状为带有快捷方式图标的箭头。

对应关系：

- Android：TYPE_ALIAS
- Web：alias
- Linux：alias
- macOS：dragLinkCursor

### allScroll

表示可向任意方向滚动的光标。

通常形状为由 4 个箭头环绕的一个点。

对应关系：

- Android：TYPE_ALL_SCROLL
- Windows：IDC_SIZEALL
- Windows UWP：CoreCursorType::SizeAll
- Web：all-scroll
- Linux：all-scroll

另请参阅：

- [move]，表示向任意方向移动。

### basic

平台相关的基本光标。

通常形状为箭头。

对应关系：

- Android：TYPE_DEFAULT、TYPE_ARROW
- Web：default
- Windows：IDC_ARROW
- Windows UWP：CoreCursorType::Arrow
- Linux：default
- macOS：arrowCursor

### cell

表示可选表格单元格的光标。

通常形状为一个空心加号。

对应关系：

- Android：TYPE_CELL
- Web：cell
- Linux：cell

### click

用于强调某个元素可点击（例如超链接）的光标。

通常形状为指向的手形。

对应关系：

- Android：TYPE_HAND
- Web：pointer
- Windows：IDC_HAND
- Windows UWP：CoreCursorType::Hand
- Linux：pointer
- macOS：pointingHandCursor

### contextMenu

表示此处可触发上下文菜单的光标。

通常形状为箭头，角上带有一个小菜单图标。

对应关系：

- Android：TYPE_CONTEXT_MENU
- Web：context-menu
- Linux：context-menu
- macOS：contextualMenuCursor

### copy

表示当前操作将复制该项目的光标。

通常形状为箭头，角上带有一个方框加号。

对应关系：

- Android：TYPE_COPY
- Web：copy
- Linux：copy
- macOS：dragCopyCursor

### disappearing

表示当前操作将导致该项目消失的光标。

通常形状为箭头，角上带有一团烟雾。

对应关系：

- macOS：disappearingItemCursor

### forbidden

表示某操作将不会被执行的光标。

通常形状为带斜线的圆圈。可能会回退到 [noDrop]。

对应关系：

- Android：TYPE_NO_DROP
- Web：not-allowed
- Windows：IDC_NO
- Windows UWP：CoreCursorType::UniversalNo
- Linux：not-allowed
- macOS：operationNotAllowedCursor

另请参阅：

- [noDrop]，表示此处当前项目不可放置。

### grab

表示可拖动某物的光标。

通常形状为张开的手。

对应关系：

- Android：TYPE_GRAB
- Web：grab
- Linux：grab
- macOS：openHandCursor

### grabbing

表示某物正在被拖动的光标。

通常形状为握拳的手。

对应关系：

- Android：TYPE_GRABBING
- Web：grabbing
- Linux：grabbing
- macOS：closedHandCursor

### help

表示帮助信息的光标。

通常形状为一个问号，或带问号的箭头。

对应关系：

- Android：TYPE_HELP
- Windows：IDC_HELP
- Windows UWP：CoreCursorType::Help
- Web：help
- Linux：help

### move

表示移动某物的光标。

通常形状为四向箭头。可能会回退到 [allScroll]。

对应关系：

- Android：TYPE_ALL_SCROLL
- Windows：IDC_SIZEALL
- Windows UWP：CoreCursorType::SizeAll
- Web：move
- Linux：move

### noDrop

表示此处当前项目不可放置的光标。

通常形状为手形，角上带有 [forbidden] 标志。可能会回退到 [forbidden]。

对应关系：

- Android：TYPE_NO_DROP
- Web：no-drop
- Windows：IDC_NO
- Windows UWP：CoreCursorType::UniversalNo
- Linux：no-drop
- macOS：operationNotAllowedCursor

另请参阅：

- [forbidden]，表示某操作将不会被执行。

### none

隐藏光标。

除 [none] 或 [MouseCursor.uncontrolled] 之外的任何光标都会取消隐藏光标。

### precise

表示精确选择的光标，例如在位图中选择一个像素。

通常形状为十字准星。

对应关系：

- Android：TYPE_CROSSHAIR
- Web：crosshair
- Windows：IDC_CROSS
- Windows UWP：CoreCursorType::Cross
- Linux：crosshair
- macOS：crosshairCursor

### progress

表示程序处于繁忙但仍可交互状态的光标。

通常形状为箭头，角上带有沙漏或手表图标。若不可用，*不会*回退到 [wait]。

对应关系：

- Web：progress
- Windows：IDC_APPSTARTING
- Linux：progress

另请参阅：

- [wait]，与 [progress] 类似，但程序不可交互。

### resizeColumn

表示水平调整列或项目大小的光标。

通常形状为左右指向的箭头，中间以一条竖线分隔。可能会回退到 [resizeLeftRight]。

对应关系：

- Android：TYPE_HORIZONTAL_DOUBLE_ARROW
- Web：col-resize
- Windows：IDC_SIZEWE
- Windows UWP：CoreCursorType::SizeWestEast
- Linux：col-resize
- macOS：resizeLeftRightCursor

### resizeDown

表示从底边调整对象大小的光标。

通常形状为向下指向的箭头。可能会回退到 [resizeUpDown]。

对应关系：

- Android：TYPE_VERTICAL_DOUBLE_ARROW
- Web：s-resize
- Windows：IDC_SIZENS
- Windows UWP：CoreCursorType::SizeNorthSouth
- Linux：s-resize
- macOS：resizeDownCursor

### resizeDownLeft

表示从左下角调整对象大小的光标。

通常形状为指向左下方的箭头。可能会回退到 [resizeUpRightDownLeft]。

对应关系：

- Android：TYPE_TOP_RIGHT_DIAGONAL_DOUBLE_ARROW
- Web：sw-resize
- Windows：IDC_SIZENESW
- Windows UWP：CoreCursorType::SizeNortheastSouthwest
- Linux：sw-resize

### resizeDownRight

表示从右下角调整对象大小的光标。

通常形状为指向右下方的箭头。可能会回退到 [resizeUpLeftDownRight]。

对应关系：

- Android：TYPE_TOP_LEFT_DIAGONAL_DOUBLE_ARROW
- Web：se-resize
- Windows：IDC_SIZENWSE
- Windows UWP：CoreCursorType::SizeNorthwestSoutheast
- Linux：se-resize

### resizeLeft

表示从左边调整对象大小的光标。

通常形状为向左指向的箭头。可能会回退到 [resizeLeftRight]。

对应关系：

- Android：TYPE_HORIZONTAL_DOUBLE_ARROW
- Web：w-resize
- Windows：IDC_SIZEWE
- Windows UWP：CoreCursorType::SizeWestEast
- Linux：w-resize
- macOS：resizeLeftCursor

### resizeLeftRight

表示从左边或右边双向调整对象大小的光标。

通常形状为左右指向的双向箭头。

对应关系：

- Android：TYPE_HORIZONTAL_DOUBLE_ARROW
- Web：ew-resize
- Windows：IDC_SIZEWE
- Windows UWP：CoreCursorType::SizeWestEast
- Linux：ew-resize
- macOS：resizeLeftRightCursor

### resizeRight

表示从右边调整对象大小的光标。

通常形状为向右指向的箭头。可能会回退到 [resizeLeftRight]。

对应关系：

- Android：TYPE_HORIZONTAL_DOUBLE_ARROW
- Web：e-resize
- Windows：IDC_SIZEWE
- Windows UWP：CoreCursorType::SizeWestEast
- Linux：e-resize
- macOS：resizeRightCursor

### resizeRow

表示垂直调整行或项目大小的光标。

通常形状为上下指向的箭头，中间以一条横线分隔。可能会回退到 [resizeUpDown]。

对应关系：

- Android：TYPE_VERTICAL_DOUBLE_ARROW
- Web：row-resize
- Windows：IDC_SIZENS
- Windows UWP：CoreCursorType::SizeNorthSouth
- Linux：row-resize
- macOS：resizeUpDownCursor

### resizeUp

表示从顶边调整对象大小的光标。

通常形状为向上指向的箭头。可能会回退到 [resizeUpDown]。

对应关系：

- Android：TYPE_VERTICAL_DOUBLE_ARROW
- Web：n-resize
- Windows：IDC_SIZENS
- Windows UWP：CoreCursorType::SizeNorthSouth
- Linux：n-resize
- macOS：resizeUpCursor

### resizeUpDown

表示从顶边或底边双向调整对象大小的光标。

通常形状为上下指向的双向箭头。

对应关系：

- Android：TYPE_VERTICAL_DOUBLE_ARROW
- Web：ns-resize
- Windows：IDC_SIZENS
- Windows UWP：CoreCursorType::SizeNorthSouth
- Linux：ns-resize
- macOS：resizeUpDownCursor

### resizeUpLeft

表示从左上角调整对象大小的光标。

通常形状为指向左上方的箭头。可能会回退到 [resizeUpLeftDownRight]。

对应关系：

- Android：TYPE_TOP_LEFT_DIAGONAL_DOUBLE_ARROW
- Web：nw-resize
- Windows：IDC_SIZENWSE
- Windows UWP：CoreCursorType::SizeNorthwestSoutheast
- Linux：nw-resize

### resizeUpLeftDownRight

表示从左上角或右下角双向调整对象大小的光标。

通常形状为指向左上方和右下方的双向箭头。

对应关系：

- Android：TYPE_TOP_LEFT_DIAGONAL_DOUBLE_ARROW
- Web：nwse-resize
- Windows：IDC_SIZENWSE
- Windows UWP：CoreCursorType::SizeNorthwestSoutheast
- Linux：nwse-resize

### resizeUpRight

表示从右上角调整对象大小的光标。

通常形状为指向右上方的箭头。可能会回退到 [resizeUpRightDownLeft]。

对应关系：

- Android：TYPE_TOP_RIGHT_DIAGONAL_DOUBLE_ARROW
- Web：ne-resize
- Windows：IDC_SIZENESW
- Windows UWP：CoreCursorType::SizeNortheastSouthwest
- Linux：ne-resize

### resizeUpRightDownLeft

表示从右上角或左下角双向调整对象大小的光标。

通常形状为指向右上方和左下方的双向箭头。

对应关系：

- Android：TYPE_TOP_RIGHT_DIAGONAL_DOUBLE_ARROW
- Windows：IDC_SIZENESW
- Windows UWP：CoreCursorType::SizeNortheastSouthwest
- Web：nesw-resize
- Linux：nesw-resize

### text

表示可选文本的光标。

通常形状为大写字母 I。

对应关系：

- Android：TYPE_TEXT
- Web：text
- Windows：IDC_IBEAM
- Windows UWP：CoreCursorType::IBeam
- Linux：text
- macOS：IBeamCursor

### verticalText

表示可选竖排文本的光标。

通常形状为旋转为水平方向的大写字母 I。可能会回退到 [text]。

对应关系：

- Android：TYPE_VERTICAL_TEXT
- Web：vertical-text
- Linux：vertical-text
- macOS：IBeamCursorForVerticalLayout

### wait

表示程序处于繁忙、因此不可交互状态的光标。

通常形状为沙漏或手表。

在 macOS 上，此光标不作为系统光标提供。虽然 macOS 在繁忙时会显示一个"旋转小球"光标，但它由操作系统处理，不对外提供给应用程序选择。

对应关系：

- Android：TYPE_WAIT
- Windows：IDC_WAIT
- Web：wait
- Linux：wait

另请参阅：

- [progress]，与 [wait] 类似，但程序仍可交互。

### zoomIn

表示放大的光标。

通常形状为带加号的放大镜。

对应关系：

- Android：TYPE_ZOOM_IN
- Web：zoom-in
- Linux：zoom-in

### zoomOut

表示缩小的光标。

通常形状为带减号的放大镜。

对应关系：

- Android：TYPE_ZOOM_OUT
- Web：zoom-out
- Linux：zoom-out
