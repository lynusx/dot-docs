---
title: ProcessStartMode
slug: ProcessStartMode-class
---

运行新进程的模式。

## 静态属性

### detached

分离的子进程，不打开任何通信通道。

### detachedWithStdio

分离的子进程，但 stdin、stdout 和 stderr 仍保持开启以便与子进程通信。

### inheritStdio

标准输入输出句柄由子进程继承。

### normal

普通子进程。
