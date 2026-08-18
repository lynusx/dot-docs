---
title: pragma
slug: pragma-class
---

给工具的提示信息。

处理 Dart 程序的工具可以在声明上使用 `pragma` 注解，接受提示信息来指导自身行为。每个工具自行决定接受哪些提示、这些提示的含义，以及是否、以何种方式应用于被注解实体的子部分。

识别 pragma 提示的工具应选定一个 pragma 前缀来标识自身。只要提示的 [name] 以该前缀加 `:` 开头，工具就应将其视为专为自己准备的提示。带有其他工具前缀的提示应被忽略（除非以兼容该工具为目标）。

如果某个不带前缀的名称加上自己的前缀后能被识别，工具也可以识别这种不带前缀的名称。

如果该提示可以被参数化，还可以附加一个额外的 [options] 对象。

例如：

```dart template:top
@pragma('Tool:pragma-name', [param1, param2, ...])
class Foo { }

@pragma('OtherTool:other-pragma')
void foo() { }
```

这里，类 `Foo` 被标注了 Tool 专用的 pragma 'pragma-name'，函数 `foo` 被标注了 OtherTool 专用的 pragma 'other-pragma'。

## 构造函数

### new

```dart
const pragma(String name, [Object? options])
```

创建一个名为 [name] 的提示，可通过 [options] 指定可选参数。

## 实例属性

### name

该提示的名称。

一个可以被一个或多个工具识别的字符串；也可以是在这个字符串前加上工具标识符和冒号，这样就只会被那个特定工具识别。

### options

为该提示提供参数的可选附加数据。
