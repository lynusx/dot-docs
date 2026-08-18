---
title: FileSystemEvent
slug: FileSystemEvent-class
---

Base event class emitted by [FileSystemEntity.watch].

## 静态属性

### all

Bitfield for [FileSystemEntity.watch], for enabling all of [create], [modify], [delete] and [move].

### create

Bitfield for [FileSystemEntity.watch], to enable [FileSystemCreateEvent]s.

### delete

Bitfield for [FileSystemEntity.watch], to enable [FileSystemDeleteEvent]s.

### modify

Bitfield for [FileSystemEntity.watch], to enable [FileSystemModifyEvent]s.

### move

Bitfield for [FileSystemEntity.watch], to enable [FileSystemMoveEvent]s.

## 实例属性

### isDirectory

Whether the event target is a directory.

The value will always be `false` for [FileSystemDeleteEvent].

On Windows `isDirectory` is computed by checking the file system entity type after the event, which means it can be incorrect. It can be incorrectly `false` for a directory create, modify or move event if that directory was deleted soon after the event occurred. And, it can be incorrectly `true` for a newly created link to a directory.

### path

The path that triggered the event.

Depending on the platform and the [FileSystemEntity], the path may be relative.

### type

The type of event. See [FileSystemEvent] for a list of events.
