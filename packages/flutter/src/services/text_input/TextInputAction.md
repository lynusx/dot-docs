---
title: TextInputAction
slug: TextInputAction-enum
---

用户请求文本输入控件执行的操作。

每种操作都表示一种逻辑含义，也会配置软键盘显示特定类型的操作按钮。操作按钮的视觉外观在同一操作系统的不同版本之间可能有所不同。

尽管每种操作都有其逻辑含义，选择某个特定的 [TextInputAction] 并不必然导致任何特定行为的发生，除了在适当时机改变焦点之外。确保按下操作按钮时发生的行为与所选操作按钮相符，这是开发者的职责。

例如：如果用户在 iOS 上按下显示为“紧急呼叫”的键盘操作按钮，结果不应是焦点切换到下一个 TextField。这种行为对于一个写着“紧急呼叫”的按钮来说在逻辑上是不合适的。

关于自定义操作按钮行为的更多信息，请参阅 [EditableText]。

大多数 [TextInputAction] 在 Android 和 iOS 上都受到同等支持。但是，Android 的 IME 输入类型和 iOS 的键盘返回键类型之间并没有完整、直接的映射关系。因此，某些 [TextInputAction] 并不适用于其中一个平台。如果开发者在调试模式下运行时选择了不适用的 [TextInputAction]，将抛出错误。如果在发布模式下做同样的事，则不会发送该不适用的值，Android 平台侧会使用 “unspecified”，iOS 平台侧会使用 “default”。

另请参阅：

- [TextInput]，用于配置平台的键盘设置。
- [EditableText]，会在操作按钮被按下时调用回调。

## 枚举值

### none

逻辑含义：当前输入源（例如 [TextField]）没有相关的输入操作。

Android：对应 Android 的 “IME_ACTION_NONE”。键盘设置由操作系统决定，键盘很可能会显示一个回车键。

iOS：iOS 没有 “none” 这种键盘返回键类型。在 iOS 上运行时选择此 [TextInputAction] 是不合适的。

### unspecified

逻辑含义：让操作系统决定最合适的操作。

Android：对应 Android 的 “IME_ACTION_UNSPECIFIED”。操作系统会选择要显示哪种键盘操作，通常会是完成按钮或回车键。

iOS：对应 iOS 的 “UIReturnKeyDefault”。操作按钮显示的标题为 “return”。

### done

逻辑含义：用户已完成对一组输入（如表单）的输入，此时应执行某种最终确定的行为。

Android：对应 Android 的 “IME_ACTION_DONE”。操作系统会显示一个表示完成的按钮，例如对勾按钮。

iOS：对应 iOS 的 “UIReturnKeyDone”。操作按钮显示的标题为 “Done”。

### go

逻辑含义：用户输入了一些表示目的地的文本，例如餐厅名称。“go” 按钮旨在将用户带到应用中与该目的地对应的部分。

Android：对应 Android 的 “IME_ACTION_GO”。操作系统会显示一个表示“将用户带到其输入文本目标位置”的按钮，例如一个向右的箭头按钮。

iOS：对应 iOS 的 “UIReturnKeyGo”。操作按钮显示的标题为 “Go”。

### search

逻辑含义：执行搜索查询。

Android：对应 Android 的 “IME_ACTION_SEARCH”。操作系统会显示一个表示搜索的按钮，例如放大镜按钮。

iOS：对应 iOS 的 “UIReturnKeySearch”。操作按钮显示的标题为 “Search”。

### send

逻辑含义：发送用户已撰写的内容，例如一封邮件或一条短信。

Android：对应 Android 的 “IME_ACTION_SEND”。操作系统会显示一个表示发送内容的按钮，例如纸飞机按钮。

iOS：对应 iOS 的 “UIReturnKeySend”。操作按钮显示的标题为 “Send”。

### next

逻辑含义：用户已完成当前输入源的操作，希望移动到下一个输入源。

将焦点移动到同一 [FocusScope] 内下一个可获取焦点的项。

Android：对应 Android 的 “IME_ACTION_NEXT”。操作系统会显示一个表示前进的按钮，例如一个向右的箭头按钮。

iOS：对应 iOS 的 “UIReturnKeyNext”。操作按钮显示的标题为 “Next”。

### previous

逻辑含义：用户希望返回到该组中的上一个输入源，例如包含多个 [TextField] 的表单。

将焦点移动到同一 [FocusScope] 内上一个可获取焦点的项。

Android：对应 Android 的 “IME_ACTION_PREVIOUS”。操作系统会显示一个表示后退的按钮，例如一个向左的箭头按钮。

iOS：iOS 没有 “previous” 这种键盘返回键类型。在 iOS 上运行时选择此 [TextInputAction] 是不合适的。

### continueAction

逻辑含义：在 iOS 应用中，屏幕顶部常见“返回”按钮和“继续”按钮。但是，键盘打开时，这些按钮往往会被隐藏到屏幕外。因此，iOS 上 “Continue” 返回键的作用，是在用户输入文本时使“继续”按钮仍可用。

抛开历史背景不谈，只要“继续”这个术语对给定操作而言最为合适，就可以使用 [TextInputAction.continueAction]。

Android：Android 没有 “continue” 这种 IME 输入类型。在 Android 上运行时选择此 [TextInputAction] 是不合适的。

iOS：对应 iOS 的 “UIReturnKeyContinue”。操作按钮显示的标题为 “Continue”。此操作仅在 iOS 9.0 及以上版本可用。

该值之所以带有 “Action” 后缀，是因为 “continue” 在 Dart 以及许多其他语言中都是保留字。

### join

逻辑含义：用户想要加入某个事物，例如一个无线网络。

Android：Android 没有 “join” 这种 IME 输入类型。在 Android 上运行时选择此 [TextInputAction] 是不合适的。

iOS：对应 iOS 的 “UIReturnKeyJoin”。操作按钮显示的标题为 “Join”。

### route

逻辑含义：用户想要获取路线选项，例如驾车导航路线。

Android：Android 没有 “route” 这种 IME 输入类型。在 Android 上运行时选择此 [TextInputAction] 是不合适的。

iOS：对应 iOS 的 “UIReturnKeyRoute”。操作按钮显示的标题为 “Route”。

### emergencyCall

逻辑含义：发起紧急服务呼叫。

Android：Android 没有 “emergencyCall” 这种 IME 输入类型。在 Android 上运行时选择此 [TextInputAction] 是不合适的。

iOS：对应 iOS 的 “UIReturnKeyEmergencyCall”。操作按钮显示的标题为 “Emergency Call”。

### newline

逻辑含义：在获得焦点的文本输入控件（例如 [TextField]）中插入一个换行符。

Android：对应 Android 的 “IME_ACTION_NONE”。操作系统会显示一个表示换行的按钮，例如回车符按钮。

iOS：对应 iOS 的 “UIReturnKeyDefault”。操作按钮显示的标题为 “return”。

[TextInputAction.newline] 这一术语存在于 Flutter 中，但在 Android 或 iOS 中并不存在。引入这一术语的原因是，让开发者无需了解 Android 上各种 IME 操作以及 iOS 上各种返回键类型，也能实现插入换行这一常见效果。因此，[TextInputAction.newline] 是一个便利术语，省去了为实现这一常见行为而理解底层平台细节的必要。
