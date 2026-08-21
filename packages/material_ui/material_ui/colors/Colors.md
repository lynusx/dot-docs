---
title: Colors
slug: Colors-class
---

[Color] 与 [ColorSwatch] 常量，用于表示 Material Design 的[配色方案](https://material.io/design/color/)。

与其直接使用这些色板中的绝对颜色值，不如考虑使用 [Theme.of] 获取本地的 [ThemeData.colorScheme]，它定义了大多数 Material 组件默认使用的颜色。

大多数色板包含从 100 到 900、以 100 为增量的颜色，再加上颜色 50。数字越小，颜色越浅；数字越大，颜色越深。强调色板（如 [redAccent]）只有 100、200、400 和 700 这四个取值。

此外，还提供了一系列具有常见不透明度的黑色和白色。例如，[black54] 是不透明度为 54% 的纯黑色。

<callout-box>

要从某个色板中选取特定颜色，可以使用整数索引到该色板中所需的具体颜色，如下所示：

```dart
Color selection = Colors.green[400]!; // 选取一种中等亮度的绿色。
```

</callout-box>

<callout-box>

每个 [ColorSwatch] 常量本身就是一个颜色，可以直接使用。例如：

```dart
Container(
  color: Colors.blue, // 等同于 Colors.blue[500] 或 Colors.blue.shade500
)
```

</callout-box>

## 颜色色板

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueGrey.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.brown.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.grey.png)

## 黑与白

这些颜色通过透明度来区分。透明度较低的级别（如 [Colors.white12] 和 [Colors.white10]）很难看清，一般应避免使用，它们仅用于非常细微的视觉效果。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

[Colors.transparent] 颜色未在此展示，因为它完全不可见！

另请参阅：

- Cookbook：[使用主题共享颜色和字体样式](https://docs.flutter.dev/cookbook/design/themes)

## 静态属性

### accents

Material Design 强调色的色板集合。

### amber

amber 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.amber[400],
)
```

</callout-box>

另请参阅：

- [amberAccent]，对应的强调色。
- [yellow] 和 [orange]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### amberAccent

amber 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.amberAccent[400],
)
```

</callout-box>

另请参阅：

- [amber]，对应的主要颜色。
- [yellowAccent] 和 [orangeAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### black

完全不透明的黑色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

另请参阅：

- [black87]、[black54]、[black45]、[black38]、[black26]、[black12]，是该颜色不同不透明度的变体。
- [white]，纯白色。
- [transparent]，完全透明的颜色。

### black12

不透明度为 12% 的黑色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

用于浅色主题下禁用状态的凸起按钮的背景。

另请参阅：

- [black]、[black87]、[black54]、[black45]、[black38]、[black26]，是该颜色不同不透明度的变体。

### black26

不透明度为 26% 的黑色。

用于浅色主题下禁用状态的单选按钮，以及禁用状态扁平按钮的文本。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

另请参阅：

- [ThemeData.disabledColor]，在浅色主题中默认使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [black]、[black87]、[black54]、[black45]、[black38]、[black12]，是该颜色不同不透明度的变体。

### black38

不透明度为 38% 的黑色。

对于浅色主题，即 Theme 的 [ThemeData.brightness] 为 [Brightness.light] 时，此颜色用于禁用状态的图标以及 [DataTable] 中的占位文本。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

另请参阅：

- [black]、[black87]、[black54]、[black45]、[black26]、[black12]，是该颜色不同不透明度的变体。

### black45

不透明度为 45% 的黑色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

另请参阅：

- [black]、[black87]、[black54]、[black38]、[black26]、[black12]，是该颜色不同不透明度的变体。

### black54

不透明度为 54% 的黑色。

此颜色常用于浅色主题中的标题，也用作对话框背后的遮罩颜色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

另请参阅：

- [Typography.black]，其文本样式使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [black]、[black87]、[black45]、[black38]、[black26]、[black12]，是该颜色不同不透明度的变体。

### black87

不透明度为 87% 的黑色。

此颜色是浅色主题下文本的良好对比色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blacks.png)

另请参阅：

- [Typography.black]，其文本样式使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [black]、[black54]、[black45]、[black38]、[black26]、[black12]，是该颜色不同不透明度的变体。

### blue

blue 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueGrey.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.blue[400],
)
```

</callout-box>

另请参阅：

- [blueAccent]，对应的强调色。
- [indigo]、[lightBlue] 和 [blueGrey]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### blueAccent

blue 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.blueAccent[400],
)
```

</callout-box>

另请参阅：

- [blue]，对应的主要颜色。
- [indigoAccent] 和 [lightBlueAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### blueGrey

blue-grey 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueGrey.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.grey.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png)

该色板没有对应的强调色板。

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.blueGrey[400],
)
```

</callout-box>

另请参阅：

- [grey]、[cyan] 和 [blue]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### brown

brown 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.brown.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueGrey.png)

该色板没有对应的强调色及色板。

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.brown[400],
)
```

</callout-box>

另请参阅：

- [orange] 和 [blueGrey]，隐约相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### cyan

cyan 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueGrey.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.cyan[400],
)
```

</callout-box>

另请参阅：

- [cyanAccent]，对应的强调色。
- [lightBlue]、[teal] 和 [blueGrey]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### cyanAccent

cyan 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.cyanAccent[400],
)
```

</callout-box>

另请参阅：

- [cyan]，对应的主要颜色。
- [lightBlueAccent] 和 [tealAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### deepOrange

deep orange 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.brown.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.deepOrange[400],
)
```

</callout-box>

另请参阅：

- [deepOrangeAccent]，对应的强调色。
- [orange]、[red] 和 [brown]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### deepOrangeAccent

deep orange 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.deepOrangeAccent[400],
)
```

</callout-box>

另请参阅：

- [deepOrange]，对应的主要颜色。
- [orangeAccent] 和 [redAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### deepPurple

deep purple 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.deepPurple[400],
)
```

</callout-box>

另请参阅：

- [deepPurpleAccent]，对应的强调色。
- [purple] 和 [indigo]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### deepPurpleAccent

deep purple 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.deepPurpleAccent[400],
)
```

</callout-box>

另请参阅：

- [deepPurple]，对应的主要颜色。
- [purpleAccent] 和 [indigoAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### green

green 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.green[400],
)
```

</callout-box>

另请参阅：

- [greenAccent]，对应的强调色。
- [teal]、[lightGreen] 和 [lime]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### greenAccent

green 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.greenAccent[400],
)
```

</callout-box>

另请参阅：

- [green]，对应的主要颜色。
- [tealAccent]、[lightGreenAccent] 和 [limeAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### grey

grey 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.grey.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueGrey.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.brown.png)

该色板没有对应的强调色板。

除了 50 以及从 100 到 900、以 100 为增量的取值外，此色板还包含 350 和 850 这两个特殊取值。350 用于浅色主题下按钮被按下时的效果，850 用于深色主题的背景色。参见 [ThemeData.brightness]。

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.grey[400],
)
```

</callout-box>

另请参阅：

- [blueGrey] 和 [brown]，大致相近的颜色。
- [black]、[black87]、[black54]、[black45]、[black38]、[black26]、[black12]，提供了展示灰度色调的另一种方式。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### indigo

indigo 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.indigo[400],
)
```

</callout-box>

另请参阅：

- [indigoAccent]，对应的强调色。
- [blue] 和 [deepPurple]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### indigoAccent

indigo 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigo.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.indigoAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.indigoAccent[400],
)
```

</callout-box>

另请参阅：

- [indigo]，对应的主要颜色。
- [blueAccent] 和 [deepPurpleAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### lightBlue

light blue 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.lightBlue[400],
)
```

</callout-box>

另请参阅：

- [lightBlueAccent]，对应的强调色。
- [blue] 和 [cyan]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### lightBlueAccent

light blue 强调色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightBlueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blue.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.blueAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.lightBlueAccent[400],
)
```

</callout-box>

另请参阅：

- [lightBlue]，对应的主要颜色。
- [blueAccent] 和 [cyanAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### lightGreen

light green 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.lightGreen[400],
)
```

</callout-box>

另请参阅：

- [lightGreenAccent]，对应的强调色。
- [green] 和 [lime]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### lightGreenAccent

light green 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.lightGreenAccent[400],
)
```

</callout-box>

另请参阅：

- [lightGreen]，对应的主要颜色。
- [greenAccent] 和 [limeAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### lime

lime 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.lime[400],
)
```

</callout-box>

另请参阅：

- [limeAccent]，对应的强调色。
- [lightGreen] 和 [yellow]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### limeAccent

lime 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreen.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lightGreenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.limeAccent[400],
)
```

</callout-box>

另请参阅：

- [lime]，对应的主要颜色。
- [lightGreenAccent] 和 [yellowAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### orange

orange 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.brown.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.orange[400],
)
```

</callout-box>

另请参阅：

- [orangeAccent]，对应的强调色。
- [amber]、[deepOrange] 和 [brown]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### orangeAccent

orange 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.orangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.orangeAccent[400],
)
```

</callout-box>

另请参阅：

- [orange]，对应的主要颜色。
- [amberAccent] 和 [deepOrangeAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### pink

pink 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.pink[400],
)
```

</callout-box>

另请参阅：

- [pinkAccent]，对应的强调色。
- [red] 和 [purple]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### pinkAccent

pink 强调色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.pinkAccent[400],
)
```

</callout-box>

另请参阅：

- [pink]，对应的主要颜色。
- [redAccent] 和 [purpleAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### primaries

Material Design 主要颜色的色板集合，不包含 grey。

### purple

purple 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.purple[400],
)
```

</callout-box>

另请参阅：

- [purpleAccent]，对应的强调色。
- [deepPurple] 和 [pink]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### purpleAccent

purple 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.purpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurple.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepPurpleAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.purpleAccent[400],
)
```

</callout-box>

另请参阅：

- [purple]，对应的主要颜色。
- [deepPurpleAccent] 和 [pinkAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### red

red 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.red[400],
)
```

</callout-box>

另请参阅：

- [redAccent]，对应的强调色。
- [deepOrange] 和 [pink]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### redAccent

red 强调色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.red.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.redAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrange.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.deepOrangeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pink.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.pinkAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.redAccent[400],
)
```

</callout-box>

另请参阅：

- [red]，对应的主要颜色。
- [deepOrangeAccent] 和 [pinkAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### teal

teal 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.teal[400],
)
```

</callout-box>

另请参阅：

- [tealAccent]，对应的强调色。
- [green] 和 [cyan]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### tealAccent

teal 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.teal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.tealAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.green.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.greenAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyan.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.cyanAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.tealAccent[400],
)
```

</callout-box>

另请参阅：

- [teal]，对应的主要颜色。
- [greenAccent] 和 [cyanAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### transparent

完全不可见。

### white

完全不透明的白色。

在深色主题中，此颜色与 [ThemeData.primaryColor] 具有良好的对比度。参见 [ThemeData.brightness]。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [Typography.white]，其文本样式使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [white70]、[white60]、[white54]、[white38]、[white30]、[white12]、[white10]，是该颜色不同不透明度的变体。
- [black]，纯黑色。
- [transparent]，完全透明的颜色。

### white10

不透明度为 10% 的白色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [white]、[white60]、[white54]、[white70]、[white38]、[white30]、[white12]，是该颜色不同不透明度的变体。
- [transparent]，完全透明的颜色，与此颜色相近。

### white12

不透明度为 12% 的白色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

用于深色主题下禁用状态的凸起按钮的背景。

另请参阅：

- [white]、[white60]、[white54]、[white70]、[white38]、[white30]、[white10]，是该颜色不同不透明度的变体。

### white24

不透明度为 24% 的白色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

用于填充按钮的水波纹颜色。

另请参阅：

- [white]、[white60]、[white54]、[white70]、[white38]、[white30]、[white10]，是该颜色不同不透明度的变体。

### white30

不透明度为 30% 的白色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [white]、[white60]、[white54]、[white70]、[white38]、[white12]、[white10]，是该颜色不同不透明度的变体。

### white38

不透明度为 38% 的白色。

用于深色主题下禁用状态的单选按钮，以及禁用状态扁平按钮的文本。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [ThemeData.disabledColor]，在深色主题中默认使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [white]、[white60]、[white54]、[white70]、[white30]、[white12]、[white10]，是该颜色不同不透明度的变体。

### white54

不透明度为 54% 的白色。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [white]、[white60]、[white38]、[white30]、[white12]、[white10]，是该颜色不同不透明度的变体。

### white60

不透明度为 60% 的白色。

当 [ThemeData.brightness] 设为 [Brightness.dark] 时，用于中等强调程度的文本和提示文本。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [ExpandIcon]，在深色主题中使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [white]、[white54]、[white30]、[white38]、[white12]、[white10]，是该颜色不同不透明度的变体。

### white70

不透明度为 70% 的白色。

此颜色常用于深色主题中的标题。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.whites.png)

另请参阅：

- [Typography.white]，其文本样式使用此颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
- [white]、[white60]、[white54]、[white38]、[white30]、[white12]、[white10]，是该颜色不同不透明度的变体。

### yellow

yellow 主要颜色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.yellow[400],
)
```

</callout-box>

另请参阅：

- [yellowAccent]，对应的强调色。
- [lime] 和 [amber]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。

### yellowAccent

yellow 强调色及其色板。

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellow.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.yellowAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.lime.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.limeAccent.png)

![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amber.png) ![](https://flutter.github.io/assets-for-api-docs/assets/material/Colors.amberAccent.png)

<callout-box>

```dart
Icon(
  Icons.widgets,
  color: Colors.yellowAccent[400],
)
```

</callout-box>

另请参阅：

- [yellow]，对应的主要颜色。
- [limeAccent] 和 [amberAccent]，相近的颜色。
- [Theme.of]，可从当前主题中选取颜色，而不必在 build 方法中硬编码颜色。
