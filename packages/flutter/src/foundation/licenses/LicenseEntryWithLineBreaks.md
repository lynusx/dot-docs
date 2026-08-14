---
title: LicenseEntryWithLineBreaks
slug: LicenseEntryWithLineBreaks-class
---

[LicenseEntry] 的一个变体，适用于以空行分隔段落、且在段落内进行硬换行的许可证。

以一个或多个空格字符开头的行也会被视为开启新段落，除非该行开头的空格数与上一行相同，此时会被视为一个缩进段落的延续。

{@tool snippet}

例如，采用此格式的 BSD 许可证可以按如下方式编码：

```dart
void initMyLibrary() {
  LicenseRegistry.addLicense(() => Stream<LicenseEntry>.value(
    const LicenseEntryWithLineBreaks(<String>['my_library'], '''
Copyright 2016 The Sample Authors. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Example Inc. nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.''',
    ),
  ));
}
```

{@end-tool}

这将得到一个包含六个 [paragraphs] 的许可证，其中第三、第四和第五段缩进一级。

## 性能考量

计算段落的开销相对较大。每帧处理一个许可证是合理的，同时处理更多则不明智。可以考虑使用 [compute] 将全部工作一次性挪到另一个线程中完成，或者使用 [SchedulerBinding.scheduleTask] 将工作分摊到多个帧中。

## 构造函数

### new

```dart
const LicenseEntryWithLineBreaks(List<String> packages, String text)
```

为文本在段落内硬换行、并以空行或缩进文本表示段落分隔的许可证创建一个许可证条目。

## 实例属性

### text

许可证的文本。

该文本会根据以下约定被拆分为多个段落：

- 行首空格数与上一行不同的行会开启一个新段落，这些空格会被移除。
- 空行会开启一个新段落。
- 其他换行符会被替换为一个空格字符。
- 行首的空格会被移除。

对于每个段落，该算法会尝试（借助一些粗略的启发式方法）识别该段落的缩进程度，或判断它是否居中。
