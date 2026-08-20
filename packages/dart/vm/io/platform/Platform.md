---
title: Platform
slug: Platform-class
---

有关当前程序运行环境的信息。

Platform 提供诸如操作系统、计算机主机名、环境变量的值、正在运行的程序的路径，以及该程序其他全局属性等信息。

## 获取当前 Dart 脚本的 URI

使用 [script] 获取器可以得到当前正在运行的 Dart 脚本的 URI。

```dart
import 'dart:io' show Platform;

void main() {
  // 获取正在运行的脚本的 URI。
  var uri = Platform.script;
  // 将该 URI 转换为路径。
  var path = uri.toFilePath();
}
```

## 获取环境变量的值

[environment] 获取器返回一个 [Map]，其中包含字符串形式的环境变量名和值的键值对。此 Map 是不可修改的。下面的示例展示了如何获取 `PATH` 环境变量的值。

```dart
import 'dart:io' show Platform;

void main() {
  Map<String, String> envVars = Platform.environment;
  print(envVars['PATH']);
}
```

## 确定操作系统

可以通过 [operatingSystem] 获取器以字符串形式获取操作系统名称，也可以使用 [isMacOS]、[isLinux]、[isWindows] 等静态布尔获取器之一。

```dart
import 'dart:io' show Platform;

void main() {
  // 以字符串形式获取操作系统。
  String os = Platform.operatingSystem;
  // 或者，使用判断型获取器。
  if (Platform.isMacOS) {
    print('is a Mac');
  } else {
    print('is not a Mac');
  }
}
```

## 静态属性

### environment

no setter
此进程的环境变量，以字符串键到字符串值的映射表示。

此 Map 是不可修改的，其内容在首次使用时从操作系统读取。

Windows 上的环境变量名不区分大小写，因此在 Windows 上该 Map 也不区分大小写，并会将所有键转换为大写。在其他平台上，键会区分大小写。

### executable

no setter
用于在此 isolate 中运行脚本的可执行文件的路径。在 Dart VM 上运行时通常为 `dart`，或者是编译后的脚本名（`script_name.exe`）。

这是用于标识可执行文件的字面路径，可能是相对路径，也可能只是一个名字，通过在系统路径中查找找到该可执行文件。

要获取可执行文件的绝对路径，请使用 [resolvedExecutable]。

### executableArguments

no setter
传给用于在此 isolate 中运行脚本的可执行文件的标志。

这些是位于脚本名之前、传给可执行文件的命令行标志。每次读取该值时都会返回一个新的列表。

### isAndroid

操作系统是否为某个版本的 [Android](https://en.wikipedia.org/wiki/Android_%28operating_system%29)。

### isFuchsia

操作系统是否为某个版本的 [Fuchsia](https://en.wikipedia.org/wiki/Google_Fuchsia)。

### isIOS

操作系统是否为某个版本的 [iOS](https://en.wikipedia.org/wiki/IOS)。

### isLinux

操作系统是否为某个版本的 [Linux](https://en.wikipedia.org/wiki/Linux)。

如果操作系统是以其他名称标识自己的特定 Linux 版本（例如 Android，参见 [isAndroid]），则此值为 `false`。

### isMacOS

操作系统是否为某个版本的 [macOS](https://en.wikipedia.org/wiki/MacOS)。

### isWindows

操作系统是否为某个版本的 [Microsoft Windows](https://en.wikipedia.org/wiki/Microsoft_Windows)。

### lineTerminator

no setter
当前操作系统默认使用的行终止符。

操作系统用于分隔或终止文本行的默认字符序列。

在所有受支持的操作系统上，行终止符目前都是单个换行符 U+000A（即 `"\n"`），Windows 除外，它使用回车加换行的序列 U+000D U+000A（即 `"\r\n"`）。

### localHostname

系统的本地主机名。

例如："mycomputer.corp.example.com"、"mycomputer"

使用平台的 [`gethostname`](https://pubs.opengroup.org/onlinepubs/9699919799/functions/gethostname.html) 实现。

### localeName

no setter
获取当前语言区域的名称。

结果通常由以下几种形式之一构成：

- 一种语言（如 "en"）；或
- 语言和国家代码（如 "en_US"、"de_AT"）；或
- 语言、国家代码和字符集（如 "en_US.UTF-8"）。

在 macOS 和 iOS 上，语言区域取自 CFLocaleGetIdentifier。

在 Linux 和 Fuchsia 上，语言区域取自 "LANG" 环境变量，该变量可以被设置为任意值。例如：

```shell
LANG=kitten dart myfile.dart  # localeName is "kitten"
```

在 Android 上，即使用户调整了语言设置，该值在应用运行期间也不会改变。

参见 https://en.wikipedia.org/wiki/Locale_(computer_software)

### numberOfProcessors

此机器上独立执行单元的数量。

### operatingSystem

表示操作系统或平台的字符串。

可能的取值包括：

- "android"
- "fuchsia"
- "ios"
- "linux"
- "macos"
- "windows"

请注意，此列表可能会随时间变化，因此与特定平台相关的逻辑应通过对应的布尔获取器（如 [isMacOS]）来判断。

### operatingSystemVersion

表示操作系统或平台版本的字符串。

此字符串的格式因操作系统、平台和版本而异，不适合用于解析。例如："Linux 5.11.0-1018-gcp #20~20.04.2-Ubuntu SMP Fri Sep 3 01:01:37 UTC 2021"、"Version 14.5 (Build 18E182)"、'"Windows 10 Pro" 10.0 (Build 19043)'。

### packageConfig

no setter
传给用于在此 isolate 中运行脚本的可执行文件的 `--packages` 标志。

如果存在，它指定了一个描述如何查找 Dart 包的文件。

如果没有 `--packages` 标志，则为 `null`。

### pathSeparator

操作系统用于分隔文件路径各组成部分的路径分隔符。

### resolvedExecutable

no setter
用于在此 isolate 中运行脚本的可执行文件、经操作系统解析后的路径。

这是用于运行脚本的可执行文件的绝对路径，其中所有符号链接均已解析。

未解析的版本参见 [executable]。

### script

no setter
在此 isolate 中运行的脚本的绝对 URI。

如果命令行上的脚本参数是相对路径，会在获取脚本之前将其解析为绝对 URI，并返回该绝对 URI。

URI 解析只对脚本路径做字符串层面的操作，这可能与文件系统的路径解析行为不同。例如，紧跟在符号链接之后的 ".." 不会被正确解析查找。

如果正在执行的是编译后的 Dart 脚本，则返回该编译脚本的 URI，例如 `file:///full/path/to/script_name.exe`。

如果在 Dart VM 上运行，则返回正在运行的 Dart 脚本的 URI，例如 `file:///full/path/to/script_name.dart`。

如果可执行环境不支持 [script]，则 URI 为空。

### version

当前 Dart 运行时的版本。

该值是一个 [语义化版本](http://semver.org) 字符串，表示当前 Dart 运行时的版本，其后可能跟有空格及其他版本和构建细节。
