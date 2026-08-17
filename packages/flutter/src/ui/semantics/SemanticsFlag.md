---
title: SemanticsFlag
slug: SemanticsFlag-class
---

一个可以与某个语义节点关联的布尔值。

## 静态属性

### hasCheckedState

{@template dart.ui.semantics.hasCheckedState}
该语义节点具有"已勾选"或"未勾选"的性质。

此标志与 [hasToggledState] 互斥。

例如，复选框或单选按钮组件具有勾选状态。

另请参阅：

- [SemanticsFlag.isChecked]，控制该节点是"已勾选"还是"未勾选"。
  {@endtemplate}

### hasEnabledState

{@template dart.ui.semantics.hasEnabledState}
该语义节点具有"启用"或"禁用"的性质。

例如，按钮可以启用或禁用，因此具有"启用"状态；静态文本通常既非启用也非禁用，因此不具有"启用"状态。
{@endtemplate}

### hasExpandedState

{@template dart.ui.semantics.hasExpandedState}
该语义节点具有"展开"或"折叠"的性质。

例如，[SubmenuButton] 组件具有展开状态。

另请参阅：

- [SemanticsFlag.isExpanded]，控制该节点是"展开"还是"折叠"。
  {@endtemplate}

### hasImplicitScrolling

{@template dart.ui.semantics.hasImplicitScrolling}
当用户尝试将焦点移动到屏幕外的子节点时，平台是否可以滚动此语义节点。

例如，[ListView] 组件具有隐式滚动，使用户能轻松将无障碍焦点移动到下一组子节点；[PageView] 组件没有隐式滚动，因此用户在到达当前页末尾时不会导航到下一页。
{@endtemplate}

### hasRequiredState

{@template dart.ui.semantics.hasRequiredState}
该语义节点具有是否为必填的性质。

另请参阅：

- [SemanticsFlag.isRequired]，控制该节点是否为必填。
  {@endtemplate}

### hasSelectedState

{@template dart.ui.semantics.hasSelectedState}
该语义节点具有"已选中"或"未选中"的性质。

此节点对应的组件当前是否被选中，由 [isSelected] 标志决定。

未设置此标志时，用户无法选中对应的组件，此时 [isSelected] 是否存在都不具有任何意义。
{@endtemplate}

### hasToggledState

{@template dart.ui.semantics.hasToggledState}
该语义节点具有"开"或"关"的性质。

此标志与 [hasCheckedState] 互斥。

例如，开关具有切换状态。

另请参阅：

- [SemanticsFlag.isToggled]，控制该节点是"开"还是"关"。
  {@endtemplate}

### isButton

{@template dart.ui.semantics.isButton}
该语义节点是否代表一个按钮。

各平台对按钮有特殊处理，例如 Android 的 TalkBack 和 iOS 的 VoiceOver 在聚焦对象为按钮时，会提供额外的提示。
{@endtemplate}

### isCheckStateMixed

{@template dart.ui.semantics.isCheckStateMixed}
一个三态复选框是否处于混合状态。

如果此值为 `true`，此语义节点所代表的复选框处于混合状态。

例如，[Checkbox.tristate] 设为 `true` 的 [Checkbox] 可以有已勾选、未勾选或混合三种状态。

当复选框处于已勾选或未勾选状态时，此值必须为 `false`。
{@endtemplate}

### isChecked

{@template dart.ui.semantics.isChecked}
一个 [hasCheckedState] 的语义节点是否已被勾选。

如果为 `true`，此语义节点为"已勾选"；如果为 `false`，此语义节点为"未勾选"。

例如，如果一个复选框显示了勾选标记，[isChecked] 为 `true`。

另请参阅：

- [SemanticsFlag.hasCheckedState]，启用勾选状态。
  {@endtemplate}

### isEnabled

{@template dart.ui.semantics.isEnabled}
一个 [hasEnabledState] 的语义节点当前是否已启用。

禁用的元素不响应用户交互。例如，一个当前不响应用户交互的按钮应被标记为禁用。
{@endtemplate}

### isExpanded

{@template dart.ui.semantics.isExpanded}
某个语义节点是否已展开。

如果为 `true`，此语义节点为"已展开"；如果为 `false`，此语义节点为"已折叠"。

例如，如果 [SubmenuButton] 显示了其子项，[isExpanded] 为 `true`。

另请参阅：

- [SemanticsFlag.hasExpandedState]，启用展开/折叠状态。
  {@endtemplate}

### isFocusable

{@template dart.ui.semantics.isFocusable}
该语义节点是否能够持有用户焦点。

拥有焦点的元素通常是键盘输入的当前接收方。
{@endtemplate}

### isFocused

{@template dart.ui.semantics.isFocused}
该语义节点当前是否持有用户焦点。

拥有焦点的元素通常是键盘输入的当前接收方。
{@endtemplate}

### isHeader

{@template dart.ui.semantics.isHeader}
某个语义节点是否是一个将内容划分为若干区块的标题。

例如，在许多通讯录应用中，标题可用于将按字母排序的单词列表划分为 A、B、C 等区块。
{@endtemplate}

### isHidden

{@template dart.ui.semantics.isHidden}
该语义节点是否被视为隐藏。

隐藏元素当前在屏幕上不可见，它们可能被其他元素遮挡，或位于视口的可见区域之外。

隐藏元素无法通过常规触摸获得无障碍焦点，唯一能让它们获得焦点的方式是通过线性导航将焦点移动到它们身上。

平台可以自由地完全忽略隐藏元素，也鼓励新平台这样做。

通常应将某个元素从语义树中完全排除，而不是将其标记为隐藏。隐藏元素之所以被包含在语义树中，只是为了绕过平台的某些限制，主要用于在 iOS 上实现无障碍滚动。

另请参阅：

- [RenderObject.describeSemanticsClip]
  {@endtemplate}

### isImage

{@template dart.ui.semantics.isImage}
该语义节点是否代表一张图像。

TalkBack 和 VoiceOver 都会告知用户此语义节点代表一张图像。
{@endtemplate}

### isInMutuallyExclusiveGroup

{@template dart.ui.semantics.isInMutuallyExclusiveGroup}
某个语义节点是否处于一个互斥组中。

例如，单选按钮就处于一个互斥组中，因为该组中只能有一个单选按钮被标记为 [isChecked]。
{@endtemplate}

### isKeyboardKey

{@template dart.ui.semantics.isKeyboardKey}
该语义节点是否代表一个键盘按键。
{@endtemplate}

### isLink

{@template dart.ui.semantics.isLink}
该语义节点是否是一个可交互链接。

各平台对链接有特殊处理，例如 iOS 的 VoiceOver 在聚焦对象为链接时会提供额外的提示，并支持通过另一个导航菜单解析这些链接。
{@endtemplate}

### isLiveRegion

{@template dart.ui.semantics.isLiveRegion}
该语义节点是否是一个实时区域（live region）。

实时区域表示该语义节点的更新很重要。平台可能会利用这一信息，向用户发出委婉的播报，告知其此节点已更新。

[SnackBar] 组件就是实时区域的一个例子。在 Android 和 iOS 上，即使该组件没有无障碍焦点，实时区域也会自动生成一条委婉的播报。如果操作系统的无障碍服务当时正在播报其他内容（例如朗读某个已获焦组件的标签，或提供系统播报），此播报可能不会被朗读出来。
{@endtemplate}

### isMultiline

{@template dart.ui.semantics.isMultiline}
该语义节点的值是否来自一个多行文本框。

用于让文本框区分单行文本框和多行文本框。
{@endtemplate}

### isObscured

{@template dart.ui.semantics.isObscured}
该语义节点的值是否被遮蔽。

通常用于文本框，以表示其内容是密码或包含其他敏感信息。
{@endtemplate}

### isReadOnly

{@template dart.ui.semantics.isReadOnly}
该语义节点是否为只读。

仅在 [isTextField] 为 `true` 时适用。
{@endtemplate}

### isRequired

{@template dart.ui.semantics.isRequired}
某个语义节点是否为必填项。

如果为 `true`，在表单可以提交之前，必须在此语义节点上完成用户输入。

例如，登录表单要求其邮箱文本框不能为空。

另请参阅：

- [SemanticsFlag.hasRequiredState]，启用必填状态。
  {@endtemplate}

### isSelected

{@template dart.ui.semantics.isSelected}
某个语义节点是否已被选中。

此标志只在设置了 [hasSelectedState] 标志的节点上才有意义。

如果为 `true`，此语义节点为"已选中"；如果为 `false`，此语义节点为"未选中"。

例如，标签栏中处于激活状态的标签页，其 [isSelected] 为 `true`。
{@endtemplate}

### isSlider

{@template dart.ui.semantics.isSlider}
该语义节点是否代表一个滑块。
{@endtemplate}

### isTextField

{@template dart.ui.semantics.isTextField}
该语义节点是否代表一个文本框。

文本框会被相应地播报，并支持通过无障碍功能进行文本输入。
{@endtemplate}

### isToggled

{@template dart.ui.semantics.isToggled}
如果为 `true`，此语义节点为"开"；如果为 `false`，此语义节点为"关"。

例如，如果某个开关处于打开位置，[isToggled] 为 `true`。

另请参阅：

- [SemanticsFlag.hasToggledState]，启用切换状态。
  {@endtemplate}

### namesRoute

{@template dart.ui.semantics.namesRoute}
该语义节点的标签是否是某个视觉上独立路由的名称。

某些组件（如抽屉和对话框）会用此标志，来表示该节点的语义标签可用于播报一次由边缘触发的语义更新。

标注了此标志的语义节点仍会获得无障碍焦点。

在同一个活动路由子树内更新此标签，不会引发额外的播报。
{@endtemplate}

### scopesRoute

{@template dart.ui.semantics.scopesRoute}
该语义节点是否是某个应播报路由名称子树的根节点。

当带有此标志的节点从语义树中移除时，框架会按深度优先、绘制顺序选择最后一个带此标志的节点；当带有此标志的节点被添加到语义树中时，它会被自动选中，除非同时添加了多个带此标志的节点——此时会选择按深度优先、绘制顺序添加的最后一个节点。

从这个被选中的节点开始，框架会按深度优先、绘制顺序，查找第一个带有 [namesRoute] 标志、且标签非空的节点。[namesRoute] 和 [scopesRoute] 标志可以在同一个节点上。找到的节点的标签会作为一次边缘过渡被播报出来。如果未找到非空标签，则：

- VoiceOver 会发出一声提示音。
- TalkBack 不会做任何播报。

标注了此标志的语义节点通常不能获得无障碍焦点。

此标志用于路由、抽屉、对话框等组件，以传达可见屏幕上的重大变化。
{@endtemplate}

## 实例属性

### index

此标志对应的数值。

每个标志在此位字段中占据一位。

### name

此标志的一个人类可读名称，用于调试目的。
