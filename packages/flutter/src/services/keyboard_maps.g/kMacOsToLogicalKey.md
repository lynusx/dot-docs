---
title: kMacOsToLogicalKey
slug: kMacOsToLogicalKey-variable
---

一个 macOS 键码的映射表，表示 [LogicalKeyboardKey]。

macOS 按键事件中没有提供逻辑键码。大多数逻辑键都是从其 `characterIgnoringModifiers` 派生而来，但那些没有字符表示形式的键，将使用此映射表根据其键码来派生。

