---
title: TimelineStream
slug: TimelineStream-enum
---

Specific sets of events whose recording can be enabled separately.

## 枚举值

### api

Calls to `Dart_*` VM C API functions.

### compiler

Events related to compilation to machine code.

### compilerVerbose

Detailed timing information about compiler phases.

### dart

Events created via [Timeline] APIs.

### debugger

Events related to debugger.

### embedder

Events created by `Dart_RecordTimelineEvent`.

### gc

Events related to garbage collection and/or heap iteration.

### isolate

Isolate and isolate group lifecycle events such as startup and shutdown.

### microtask

Events representing `dart:async` microtasks. VM will only populate this stream with events if it is started with `--profile-microtasks`.

### vm

VM lifecycle events such as startup and shutdown.
