---
title: SystemMouseCursor
slug: SystemMouseCursor-class
---

应用程序运行平台原生支持的鼠标光标。

系统光标无需借助外部资源即可使用，且其外观与原生应用的体验一致。系统光标的例子包括指向箭头、指向的手形、用于调整大小的双向箭头，或文本插入符（I-beam）等。

一个 [SystemMouseCursor] 实例对应各平台上代表同一概念（例如"是文本""可点击"或"禁止操作"）的一个光标。由于各平台支持的系统光标集合各不相同，多个实例可能对应同一个系统光标。

每个光标都标注了其在各平台上对应的原生光标：

- Android：Java 中的 API 名称
- Web：CSS cursor
- Windows：Win32 API
- Windows UWP：WinRT API，`winrt::Windows::UI::Core::CoreCursorType`
- Linux：GDK，`gdk_cursor_new_from_name`
- macOS：Objective-C 中的 API 名称

如果应用程序运行所在的平台未在某个光标的列表中列出，则使用该光标会回退到 [SystemMouseCursors.basic]。

[SystemMouseCursors] 枚举了 Flutter 支持的完整系统光标集合，这些光标是硬编码在引擎中的。因此，不支持手动实例化此类。

## 实例属性

### kind

用于标识光标种类的字符串。

[kind] 的具体含义取决于平台。
