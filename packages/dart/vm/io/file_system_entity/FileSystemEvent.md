---
title: FileSystemEvent
slug: FileSystemEvent-class
---

由 [FileSystemEntity.watch] 发出的基础事件类。

## 静态属性

### all

用于 [FileSystemEntity.watch] 的位域，用来启用 [create]、[modify]、[delete] 和 [move] 的全部事件。

### create

用于 [FileSystemEntity.watch] 的位域，用来启用 [FileSystemCreateEvent] 事件。

### delete

用于 [FileSystemEntity.watch] 的位域，用来启用 [FileSystemDeleteEvent] 事件。

### modify

用于 [FileSystemEntity.watch] 的位域，用来启用 [FileSystemModifyEvent] 事件。

### move

用于 [FileSystemEntity.watch] 的位域，用来启用 [FileSystemMoveEvent] 事件。

## 实例属性

### isDirectory

该事件目标是否为目录。

对于 [FileSystemDeleteEvent]，该值始终为 `false`。

在 Windows 上，`isDirectory` 是通过检查事件发生后的文件系统实体类型来计算的，因此该值可能不准确。如果某个目录在创建、修改或移动事件发生后不久就被删除，该值可能会被错误地判定为 `false`；而对于新创建的指向目录的链接，该值也可能被错误地判定为 `true`。

### path

触发该事件的路径。

根据平台和 [FileSystemEntity] 的不同，该路径可能是相对路径。

### type

事件的类型。参阅 [FileSystemEvent] 以查看事件列表。
