---
title: GestureArenaTeam
slug: GestureArenaTeam-class
---

一组作为整体在 [GestureArenaManager] 中竞争的 [GestureArenaMember] 对象。

通常，识别器（recognizer）直接在 [GestureArenaManager] 中竞争，以将一系列指针事件识别为一个手势。而通过 [GestureArenaTeam]，多个识别器可以作为一个组，与其他识别器在竞技场中一起竞争。竞技场团队可以设有队长（captain），由队长代表整个团队赢得竞技场。

当多个手势识别器组成一个没有队长的团队时，一旦竞技场中没有其他竞争手势，最先被加入该团队的手势就会自动获胜，而不是让各手势继续互相竞争。

当多个手势识别器组成一个有队长的团队时，一旦团队中某个成员宣告胜利，或者竞技场中没有其他竞争手势，队长就会赢得竞技场，其余所有团队成员均告失败。

例如，[Slider] 使用一个没有队长的团队来同时支持 [HorizontalDragGestureRecognizer] 和 [TapGestureRecognizer]，这样拖动识别器就无需等到用户拖动超出点击手势的容差区域后才能触发。由于它们作为一个团队竞争，只要其他识别器一退出竞技场，拖动识别器就会获胜，即使用户实际上还没有真正拖动过。另一方面，如果点击能够在其他识别器被淘汰出竞技场之前就直接获胜（例如，滑块位于一个可垂直滚动的列表中，用户将手指放在触摸表面上随即抬起，导致水平和垂直拖动识别器都无法宣告胜利），那么即便点击识别器身处该团队中，它实际上仍然会获胜。

[AndroidView] 使用一个有队长的团队来决定哪些手势会被转发给原生视图。例如，如果我们希望将点击和垂直滚动转发给一个原生 Android 视图，就会将若干个 [TapGestureRecognizer] 和一个 [VerticalDragGestureRecognizer] 加入一个有队长的团队（该队长会被设置为一个从不显式宣告手势归属的手势识别器）。

有了队长，[AndroidView] 就能知道团队中任意手势何时被识别（或者其他所有竞技场成员何时出局）；一旦队长获胜，该手势就会被转发给 Android 视图。

要将某个手势识别器分配给某个团队，请将 [OneSequenceGestureRecognizer.team] 设置为一个 [GestureArenaTeam] 实例。

## 实例属性

### captain

代表整个团队获胜的成员。

如果此值不为 null，那么当 [GestureArenaTeam] 中任意一个成员宣告胜利时，都会由队长接受该手势。如果为 null，则由宣告胜利的那个成员接受该手势。

## 实例方法

### add

```dart
GestureArenaEntry add(int pointer, GestureArenaMember member)
```

代表此团队向竞技场添加一个新成员。

供希望通过此团队参与竞技场竞争的 [GestureRecognizer] 子类使用。

要将某个手势识别器分配给某个团队，请参阅 [OneSequenceGestureRecognizer.team]。
