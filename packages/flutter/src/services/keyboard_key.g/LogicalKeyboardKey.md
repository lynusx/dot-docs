---
title: LogicalKeyboardKey
slug: LogicalKeyboardKey-class
---

一个具有静态值的类，用于描述从 [RawKeyEvent.logicalKey] 返回的按键。

这些值表示*逻辑*按键，即在当前生效的任何修饰键、模式或键盘布局的上下文中被解释的按键。

这与 [PhysicalKeyboardKey] 形成对比，后者表示键盘上某个特定位置的物理按键，不考虑修饰键状态、模式或键盘布局。

举例来说，如果你想实现一个应用，其中按 "Q" 键会"退出"某个功能，那么你需要查看逻辑按键来检测这一点，因为你希望它匹配标有 "Q" 的按键，而不是始终查找"TAB 键旁边的按键"——因为在法语键盘上，TAB 键旁边的按键标的是 "A"。

反过来，如果你想做一个游戏，让 CAPS LOCK 旁边的按键（在 QWERTY 键盘上是 "A" 键）控制玩家向左移动，那么你需要查看物理按键，以确保无论该按键产生什么字符，你得到的都是键盘上该位置的按键。

{@tool dartpad}
此示例展示了如何检测用户是否选择了逻辑 "Q" 键，并在选中时进行处理。

** See code in examples/api/lib/services/keyboard_key/logical_keyboard_key.0.dart **
{@end-tool}
另请参阅：

- [RawKeyEvent]，监听键盘事件的组件所接收的键盘事件对象。
- [Focus.onKey]，组件上用于处理按键事件的处理程序。
- [RawKeyboardListener]，一个用于监听（但不处理）键盘事件的组件。

## 构造函数

### new

```dart
const LogicalKeyboardKey(int keyId)
```

为某个按键 ID 创建一个新的 LogicalKeyboardKey 对象。

## 静态属性

### abort

表示键盘上的逻辑按键“Abort”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### accel

表示键盘上的逻辑按键“Accel”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### accept

表示键盘上的逻辑按键“Accept”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### add

表示键盘上的逻辑按键“Add”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### again

表示键盘上的逻辑按键“Again”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### allCandidates

表示键盘上的逻辑按键“All Candidates”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### alphanumeric

表示键盘上的逻辑按键“Alphanumeric”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### alt

表示键盘上的逻辑按键“Alt”。

此键代表比较按键时 {altLeft, altRight} 的并集，该键不会被直接生成，主要用于定义按键映射。

### altGraph

表示键盘上的逻辑按键“Alt Graph”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### altLeft

表示键盘上的逻辑按键“Alt Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### altRight

表示键盘上的逻辑按键“Alt Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### ampersand

表示键盘上的逻辑按键“Ampersand”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### androidPlane

为 Android 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### appSwitch

表示键盘上的逻辑按键“App Switch”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### arrowDown

表示键盘上的逻辑按键“Arrow Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### arrowLeft

表示键盘上的逻辑按键“Arrow Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### arrowRight

表示键盘上的逻辑按键“Arrow Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### arrowUp

表示键盘上的逻辑按键“Arrow Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### asterisk

表示键盘上的逻辑按键“Asterisk”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### at

表示键盘上的逻辑按键“At”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### attn

表示键盘上的逻辑按键“Attn”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioBalanceLeft

表示键盘上的逻辑按键“Audio Balance Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioBalanceRight

表示键盘上的逻辑按键“Audio Balance Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioBassBoostDown

表示键盘上的逻辑按键“Audio Bass Boost Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioBassBoostToggle

表示键盘上的逻辑按键“Audio Bass Boost Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioBassBoostUp

表示键盘上的逻辑按键“Audio Bass Boost Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioFaderFront

表示键盘上的逻辑按键“Audio Fader Front”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioFaderRear

表示键盘上的逻辑按键“Audio Fader Rear”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioSurroundModeNext

表示键盘上的逻辑按键“Audio Surround Mode Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioTrebleDown

表示键盘上的逻辑按键“Audio Treble Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioTrebleUp

表示键盘上的逻辑按键“Audio Treble Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioVolumeDown

表示键盘上的逻辑按键“Audio Volume Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioVolumeMute

表示键盘上的逻辑按键“Audio Volume Mute”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### audioVolumeUp

表示键盘上的逻辑按键“Audio Volume Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### avrInput

表示键盘上的逻辑按键“AVR Input”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### avrPower

表示键盘上的逻辑按键“AVR Power”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### backquote

表示键盘上的逻辑按键“Backquote”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### backslash

表示键盘上的逻辑按键“Backslash”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### backspace

表示键盘上的逻辑按键“Backspace”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### bar

表示键盘上的逻辑按键“Bar”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### braceLeft

表示键盘上的逻辑按键“Brace Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### braceRight

表示键盘上的逻辑按键“Brace Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### bracketLeft

表示键盘上的逻辑按键“Bracket Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### bracketRight

表示键盘上的逻辑按键“Bracket Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### brightnessDown

表示键盘上的逻辑按键“Brightness Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### brightnessUp

表示键盘上的逻辑按键“Brightness Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserBack

表示键盘上的逻辑按键“Browser Back”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserFavorites

表示键盘上的逻辑按键“Browser Favorites”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserForward

表示键盘上的逻辑按键“Browser Forward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserHome

表示键盘上的逻辑按键“Browser Home”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserRefresh

表示键盘上的逻辑按键“Browser Refresh”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserSearch

表示键盘上的逻辑按键“Browser Search”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### browserStop

表示键盘上的逻辑按键“Browser Stop”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### call

表示键盘上的逻辑按键“Call”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### camera

表示键盘上的逻辑按键“Camera”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### cameraFocus

表示键盘上的逻辑按键“Camera Focus”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### cancel

表示键盘上的逻辑按键“Cancel”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### capsLock

表示键盘上的逻辑按键“Caps Lock”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### caret

表示键盘上的逻辑按键“Caret”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### channelDown

表示键盘上的逻辑按键“Channel Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### channelUp

表示键盘上的逻辑按键“Channel Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### clear

表示键盘上的逻辑按键“Clear”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### close

表示键盘上的逻辑按键“Close”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### closedCaptionToggle

表示键盘上的逻辑按键“Closed Caption Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### codeInput

表示键盘上的逻辑按键“Code Input”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colon

表示键盘上的逻辑按键“Colon”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colorF0Red

表示键盘上的逻辑按键“Color F0 Red”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colorF1Green

表示键盘上的逻辑按键“Color F1 Green”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colorF2Yellow

表示键盘上的逻辑按键“Color F2 Yellow”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colorF3Blue

表示键盘上的逻辑按键“Color F3 Blue”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colorF4Grey

表示键盘上的逻辑按键“Color F4 Grey”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### colorF5Brown

表示键盘上的逻辑按键“Color F5 Brown”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### comma

表示键盘上的逻辑按键“Comma”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### compose

表示键盘上的逻辑按键“Compose”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### contextMenu

表示键盘上的逻辑按键“Context Menu”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### control

表示键盘上的逻辑按键“Control”。

此键代表比较按键时 {controlLeft, controlRight} 的并集，该键不会被直接生成，主要用于定义按键映射。

### controlLeft

表示键盘上的逻辑按键“Control Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### controlRight

表示键盘上的逻辑按键“Control Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### convert

表示键盘上的逻辑按键“Convert”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### copy

表示键盘上的逻辑按键“Copy”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### crSel

表示键盘上的逻辑按键“Cr Sel”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### cut

表示键盘上的逻辑按键“Cut”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### delete

表示键盘上的逻辑按键“Delete”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit0

表示键盘上的逻辑按键“Digit 0”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit1

表示键盘上的逻辑按键“Digit 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit2

表示键盘上的逻辑按键“Digit 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit3

表示键盘上的逻辑按键“Digit 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit4

表示键盘上的逻辑按键“Digit 4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit5

表示键盘上的逻辑按键“Digit 5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit6

表示键盘上的逻辑按键“Digit 6”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit7

表示键盘上的逻辑按键“Digit 7”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit8

表示键盘上的逻辑按键“Digit 8”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### digit9

表示键盘上的逻辑按键“Digit 9”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### dimmer

表示键盘上的逻辑按键“Dimmer”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### displaySwap

表示键盘上的逻辑按键“Display Swap”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### dollar

表示键盘上的逻辑按键“Dollar”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### dvr

表示键盘上的逻辑按键“DVR”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### eisu

表示键盘上的逻辑按键“Eisu”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### eject

表示键盘上的逻辑按键“Eject”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### end

表示键盘上的逻辑按键“End”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### endCall

表示键盘上的逻辑按键“End Call”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### enter

表示键盘上的逻辑按键“Enter”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### equal

表示键盘上的逻辑按键“Equal”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### eraseEof

表示键盘上的逻辑按键“Erase Eof”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### escape

表示键盘上的逻辑按键“Escape”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### exSel

表示键盘上的逻辑按键“Ex Sel”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### exclamation

表示键盘上的逻辑按键“Exclamation”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### execute

表示键盘上的逻辑按键“Execute”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### exit

表示键盘上的逻辑按键“Exit”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f1

表示键盘上的逻辑按键“F1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f10

表示键盘上的逻辑按键“F10”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f11

表示键盘上的逻辑按键“F11”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f12

表示键盘上的逻辑按键“F12”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f13

表示键盘上的逻辑按键“F13”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f14

表示键盘上的逻辑按键“F14”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f15

表示键盘上的逻辑按键“F15”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f16

表示键盘上的逻辑按键“F16”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f17

表示键盘上的逻辑按键“F17”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f18

表示键盘上的逻辑按键“F18”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f19

表示键盘上的逻辑按键“F19”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f2

表示键盘上的逻辑按键“F2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f20

表示键盘上的逻辑按键“F20”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f21

表示键盘上的逻辑按键“F21”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f22

表示键盘上的逻辑按键“F22”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f23

表示键盘上的逻辑按键“F23”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f24

表示键盘上的逻辑按键“F24”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f3

表示键盘上的逻辑按键“F3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f4

表示键盘上的逻辑按键“F4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f5

表示键盘上的逻辑按键“F5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f6

表示键盘上的逻辑按键“F6”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f7

表示键盘上的逻辑按键“F7”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f8

表示键盘上的逻辑按键“F8”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### f9

表示键盘上的逻辑按键“F9”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteClear0

表示键盘上的逻辑按键“Favorite Clear 0”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteClear1

表示键盘上的逻辑按键“Favorite Clear 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteClear2

表示键盘上的逻辑按键“Favorite Clear 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteClear3

表示键盘上的逻辑按键“Favorite Clear 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteRecall0

表示键盘上的逻辑按键“Favorite Recall 0”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteRecall1

表示键盘上的逻辑按键“Favorite Recall 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteRecall2

表示键盘上的逻辑按键“Favorite Recall 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteRecall3

表示键盘上的逻辑按键“Favorite Recall 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteStore0

表示键盘上的逻辑按键“Favorite Store 0”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteStore1

表示键盘上的逻辑按键“Favorite Store 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteStore2

表示键盘上的逻辑按键“Favorite Store 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### favoriteStore3

表示键盘上的逻辑按键“Favorite Store 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### finalMode

表示键盘上的逻辑按键“Final Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### find

表示键盘上的逻辑按键“Find”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### flutterPlane

为 Flutter 定义的按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### fn

表示键盘上的逻辑按键“Fn”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### fnLock

表示键盘上的逻辑按键“Fn Lock”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### fuchsiaPlane

为 Fuchsia 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### gameButton1

表示键盘上的逻辑按键“Game Button 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton10

表示键盘上的逻辑按键“Game Button 10”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton11

表示键盘上的逻辑按键“Game Button 11”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton12

表示键盘上的逻辑按键“Game Button 12”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton13

表示键盘上的逻辑按键“Game Button 13”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton14

表示键盘上的逻辑按键“Game Button 14”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton15

表示键盘上的逻辑按键“Game Button 15”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton16

表示键盘上的逻辑按键“Game Button 16”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton2

表示键盘上的逻辑按键“Game Button 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton3

表示键盘上的逻辑按键“Game Button 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton4

表示键盘上的逻辑按键“Game Button 4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton5

表示键盘上的逻辑按键“Game Button 5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton6

表示键盘上的逻辑按键“Game Button 6”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton7

表示键盘上的逻辑按键“Game Button 7”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton8

表示键盘上的逻辑按键“Game Button 8”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButton9

表示键盘上的逻辑按键“Game Button 9”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonA

表示键盘上的逻辑按键“Game Button A”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonB

表示键盘上的逻辑按键“Game Button B”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonC

表示键盘上的逻辑按键“Game Button C”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonLeft1

表示键盘上的逻辑按键“Game Button Left 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonLeft2

表示键盘上的逻辑按键“Game Button Left 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonMode

表示键盘上的逻辑按键“Game Button Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonRight1

表示键盘上的逻辑按键“Game Button Right 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonRight2

表示键盘上的逻辑按键“Game Button Right 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonSelect

表示键盘上的逻辑按键“Game Button Select”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonStart

表示键盘上的逻辑按键“Game Button Start”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonThumbLeft

表示键盘上的逻辑按键“Game Button Thumb Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonThumbRight

表示键盘上的逻辑按键“Game Button Thumb Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonX

表示键盘上的逻辑按键“Game Button X”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonY

表示键盘上的逻辑按键“Game Button Y”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gameButtonZ

表示键盘上的逻辑按键“Game Button Z”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### glfwPlane

为 GLFW 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### goBack

表示键盘上的逻辑按键“Go Back”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### goHome

表示键盘上的逻辑按键“Go Home”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### greater

表示键盘上的逻辑按键“Greater”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### groupFirst

表示键盘上的逻辑按键“Group First”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### groupLast

表示键盘上的逻辑按键“Group Last”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### groupNext

表示键盘上的逻辑按键“Group Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### groupPrevious

表示键盘上的逻辑按键“Group Previous”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### gtkPlane

为 Gtk 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### guide

表示键盘上的逻辑按键“Guide”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### guideNextDay

表示键盘上的逻辑按键“Guide Next Day”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### guidePreviousDay

表示键盘上的逻辑按键“Guide Previous Day”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hangulMode

表示键盘上的逻辑按键“Hangul Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hanjaMode

表示键盘上的逻辑按键“Hanja Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hankaku

表示键盘上的逻辑按键“Hankaku”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### headsetHook

表示键盘上的逻辑按键“Headset Hook”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### help

表示键盘上的逻辑按键“Help”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hibernate

表示键盘上的逻辑按键“Hibernate”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hiragana

表示键盘上的逻辑按键“Hiragana”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hiraganaKatakana

表示键盘上的逻辑按键“Hiragana Katakana”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### home

表示键盘上的逻辑按键“Home”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### hyper

表示键盘上的逻辑按键“Hyper”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### info

表示键盘上的逻辑按键“Info”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### insert

表示键盘上的逻辑按键“Insert”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### instantReplay

表示键盘上的逻辑按键“Instant Replay”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### intlBackslash

表示键盘上的逻辑按键“Intl Backslash”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### intlRo

表示键盘上的逻辑按键“Intl Ro”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### intlYen

表示键盘上的逻辑按键“Intl Yen”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### iosPlane

为 iOS 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### junjaMode

表示键盘上的逻辑按键“Junja Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### kanaMode

表示键盘上的逻辑按键“Kana Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### kanjiMode

表示键盘上的逻辑按键“Kanji Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### katakana

表示键盘上的逻辑按键“Katakana”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### key11

表示键盘上的逻辑按键“Key 11”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### key12

表示键盘上的逻辑按键“Key 12”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyA

表示键盘上的逻辑按键“Key A”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyB

表示键盘上的逻辑按键“Key B”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyC

表示键盘上的逻辑按键“Key C”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyD

表示键盘上的逻辑按键“Key D”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyE

表示键盘上的逻辑按键“Key E”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyF

表示键盘上的逻辑按键“Key F”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyG

表示键盘上的逻辑按键“Key G”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyH

表示键盘上的逻辑按键“Key H”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyI

表示键盘上的逻辑按键“Key I”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyJ

表示键盘上的逻辑按键“Key J”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyK

表示键盘上的逻辑按键“Key K”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyL

表示键盘上的逻辑按键“Key L”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyM

表示键盘上的逻辑按键“Key M”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyN

表示键盘上的逻辑按键“Key N”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyO

表示键盘上的逻辑按键“Key O”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyP

表示键盘上的逻辑按键“Key P”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyQ

表示键盘上的逻辑按键“Key Q”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyR

表示键盘上的逻辑按键“Key R”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyS

表示键盘上的逻辑按键“Key S”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyT

表示键盘上的逻辑按键“Key T”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyU

表示键盘上的逻辑按键“Key U”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyV

表示键盘上的逻辑按键“Key V”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyW

表示键盘上的逻辑按键“Key W”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyX

表示键盘上的逻辑按键“Key X”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyY

表示键盘上的逻辑按键“Key Y”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### keyZ

表示键盘上的逻辑按键“Key Z”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### knownLogicalKeys

no setter
所有预定义常量 [LogicalKeyboardKey] 的列表。

### lang1

表示键盘上的逻辑按键“Lang 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### lang2

表示键盘上的逻辑按键“Lang 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### lang3

表示键盘上的逻辑按键“Lang 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### lang4

表示键盘上的逻辑按键“Lang 4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### lang5

表示键盘上的逻辑按键“Lang 5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### lastNumberRedial

表示键盘上的逻辑按键“Last Number Redial”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchApplication1

表示键盘上的逻辑按键“Launch Application 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchApplication2

表示键盘上的逻辑按键“Launch Application 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchAssistant

表示键盘上的逻辑按键“Launch Assistant”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchCalendar

表示键盘上的逻辑按键“Launch Calendar”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchContacts

表示键盘上的逻辑按键“Launch Contacts”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchControlPanel

表示键盘上的逻辑按键“Launch Control Panel”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchMail

表示键盘上的逻辑按键“Launch Mail”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchMediaPlayer

表示键盘上的逻辑按键“Launch Media Player”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchMusicPlayer

表示键盘上的逻辑按键“Launch Music Player”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchPhone

表示键盘上的逻辑按键“Launch Phone”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchScreenSaver

表示键盘上的逻辑按键“Launch Screen Saver”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchSpreadsheet

表示键盘上的逻辑按键“Launch Spreadsheet”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchWebBrowser

表示键盘上的逻辑按键“Launch Web Browser”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchWebCam

表示键盘上的逻辑按键“Launch Web Cam”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### launchWordProcessor

表示键盘上的逻辑按键“Launch Word Processor”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### less

表示键盘上的逻辑按键“Less”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### link

表示键盘上的逻辑按键“Link”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### listProgram

表示键盘上的逻辑按键“List Program”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### liveContent

表示键盘上的逻辑按键“Live Content”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### lock

表示键盘上的逻辑按键“Lock”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### logOff

表示键盘上的逻辑按键“Log Off”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### macosPlane

为 macOS 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### mailForward

表示键盘上的逻辑按键“Mail Forward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mailReply

表示键盘上的逻辑按键“Mail Reply”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mailSend

表示键盘上的逻辑按键“Mail Send”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mannerMode

表示键盘上的逻辑按键“Manner Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaApps

表示键盘上的逻辑按键“Media Apps”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaAudioTrack

表示键盘上的逻辑按键“Media Audio Track”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaClose

表示键盘上的逻辑按键“Media Close”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaFastForward

表示键盘上的逻辑按键“Media Fast Forward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaLast

表示键盘上的逻辑按键“Media Last”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaPause

表示键盘上的逻辑按键“Media Pause”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaPlay

表示键盘上的逻辑按键“Media Play”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaPlayPause

表示键盘上的逻辑按键“Media Play Pause”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaRecord

表示键盘上的逻辑按键“Media Record”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaRewind

表示键盘上的逻辑按键“Media Rewind”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaSkip

表示键盘上的逻辑按键“Media Skip”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaSkipBackward

表示键盘上的逻辑按键“Media Skip Backward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaSkipForward

表示键盘上的逻辑按键“Media Skip Forward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaStepBackward

表示键盘上的逻辑按键“Media Step Backward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaStepForward

表示键盘上的逻辑按键“Media Step Forward”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaStop

表示键盘上的逻辑按键“Media Stop”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaTopMenu

表示键盘上的逻辑按键“Media Top Menu”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaTrackNext

表示键盘上的逻辑按键“Media Track Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### mediaTrackPrevious

表示键盘上的逻辑按键“Media Track Previous”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### meta

表示键盘上的逻辑按键“Meta”。

此键代表比较按键时 {metaLeft, metaRight} 的并集，该键不会被直接生成，主要用于定义按键映射。

### metaLeft

表示键盘上的逻辑按键“Meta Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### metaRight

表示键盘上的逻辑按键“Meta Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### microphoneToggle

表示键盘上的逻辑按键“Microphone Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### microphoneVolumeDown

表示键盘上的逻辑按键“Microphone Volume Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### microphoneVolumeMute

表示键盘上的逻辑按键“Microphone Volume Mute”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### microphoneVolumeUp

表示键盘上的逻辑按键“Microphone Volume Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### minus

表示键盘上的逻辑按键“Minus”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### modeChange

表示键盘上的逻辑按键“Mode Change”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### navigateIn

表示键盘上的逻辑按键“Navigate In”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### navigateNext

表示键盘上的逻辑按键“Navigate Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### navigateOut

表示键盘上的逻辑按键“Navigate Out”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### navigatePrevious

表示键盘上的逻辑按键“Navigate Previous”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### newKey

表示键盘上的逻辑按键“New”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### nextCandidate

表示键盘上的逻辑按键“Next Candidate”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### nextFavoriteChannel

表示键盘上的逻辑按键“Next Favorite Channel”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### nextUserProfile

表示键盘上的逻辑按键“Next User Profile”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### nonConvert

表示键盘上的逻辑按键“Non Convert”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### notification

表示键盘上的逻辑按键“Notification”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numLock

表示键盘上的逻辑按键“Num Lock”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numberSign

表示键盘上的逻辑按键“Number Sign”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad0

表示键盘上的逻辑按键“Numpad 0”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad1

表示键盘上的逻辑按键“Numpad 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad2

表示键盘上的逻辑按键“Numpad 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad3

表示键盘上的逻辑按键“Numpad 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad4

表示键盘上的逻辑按键“Numpad 4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad5

表示键盘上的逻辑按键“Numpad 5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad6

表示键盘上的逻辑按键“Numpad 6”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad7

表示键盘上的逻辑按键“Numpad 7”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad8

表示键盘上的逻辑按键“Numpad 8”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpad9

表示键盘上的逻辑按键“Numpad 9”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadAdd

表示键盘上的逻辑按键“Numpad Add”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadComma

表示键盘上的逻辑按键“Numpad Comma”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadDecimal

表示键盘上的逻辑按键“Numpad Decimal”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadDivide

表示键盘上的逻辑按键“Numpad Divide”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadEnter

表示键盘上的逻辑按键“Numpad Enter”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadEqual

表示键盘上的逻辑按键“Numpad Equal”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadMultiply

表示键盘上的逻辑按键“Numpad Multiply”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadParenLeft

表示键盘上的逻辑按键“Numpad Paren Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadParenRight

表示键盘上的逻辑按键“Numpad Paren Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### numpadSubtract

表示键盘上的逻辑按键“Numpad Subtract”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### onDemand

表示键盘上的逻辑按键“On Demand”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### open

表示键盘上的逻辑按键“Open”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pInPDown

表示键盘上的逻辑按键“P In P Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pInPMove

表示键盘上的逻辑按键“P In P Move”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pInPToggle

表示键盘上的逻辑按键“P In P Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pInPUp

表示键盘上的逻辑按键“P In P Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pageDown

表示键盘上的逻辑按键“Page Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pageUp

表示键盘上的逻辑按键“Page Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pairing

表示键盘上的逻辑按键“Pairing”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### parenthesisLeft

表示键盘上的逻辑按键“Parenthesis Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### parenthesisRight

表示键盘上的逻辑按键“Parenthesis Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### paste

表示键盘上的逻辑按键“Paste”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### pause

表示键盘上的逻辑按键“Pause”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### percent

表示键盘上的逻辑按键“Percent”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### period

表示键盘上的逻辑按键“Period”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### planeMask

按键代码中平面前缀部分的掩码。

此值用于平台特定代码生成 Flutter 按键代码。

### play

表示键盘上的逻辑按键“Play”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### playSpeedDown

表示键盘上的逻辑按键“Play Speed Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### playSpeedReset

表示键盘上的逻辑按键“Play Speed Reset”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### playSpeedUp

表示键盘上的逻辑按键“Play Speed Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### power

表示键盘上的逻辑按键“Power”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### powerOff

表示键盘上的逻辑按键“Power Off”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### previousCandidate

表示键盘上的逻辑按键“Previous Candidate”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### print

表示键盘上的逻辑按键“Print”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### printScreen

表示键盘上的逻辑按键“Print Screen”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### process

表示键盘上的逻辑按键“Process”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### props

表示键盘上的逻辑按键“Props”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### question

表示键盘上的逻辑按键“Question”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### quote

表示键盘上的逻辑按键“Quote”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### quoteSingle

表示键盘上的逻辑按键“Quote Single”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### randomToggle

表示键盘上的逻辑按键“Random Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### rcLowBattery

表示键盘上的逻辑按键“Rc Low Battery”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### recordSpeedNext

表示键盘上的逻辑按键“Record Speed Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### redo

表示键盘上的逻辑按键“Redo”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### resume

表示键盘上的逻辑按键“Resume”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### rfBypass

表示键盘上的逻辑按键“Rf Bypass”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### romaji

表示键盘上的逻辑按键“Romaji”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### save

表示键盘上的逻辑按键“Save”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### scanChannelsToggle

表示键盘上的逻辑按键“Scan Channels Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### screenModeNext

表示键盘上的逻辑按键“Screen Mode Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### scrollLock

表示键盘上的逻辑按键“Scroll Lock”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### select

表示键盘上的逻辑按键“Select”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### semicolon

表示键盘上的逻辑按键“Semicolon”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### settings

表示键盘上的逻辑按键“Settings”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### shift

表示键盘上的逻辑按键“Shift”。

此键代表比较按键时 {shiftLeft, shiftRight} 的并集，该键不会被直接生成，主要用于定义按键映射。

### shiftLeft

表示键盘上的逻辑按键“Shift Left”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### shiftLevel5

表示键盘上的逻辑按键“Shift Level 5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### shiftRight

表示键盘上的逻辑按键“Shift Right”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### singleCandidate

表示键盘上的逻辑按键“Single Candidate”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### slash

表示键盘上的逻辑按键“Slash”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### sleep

表示键盘上的逻辑按键“Sleep”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft1

表示键盘上的逻辑按键“Soft 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft2

表示键盘上的逻辑按键“Soft 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft3

表示键盘上的逻辑按键“Soft 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft4

表示键盘上的逻辑按键“Soft 4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft5

表示键盘上的逻辑按键“Soft 5”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft6

表示键盘上的逻辑按键“Soft 6”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft7

表示键盘上的逻辑按键“Soft 7”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### soft8

表示键盘上的逻辑按键“Soft 8”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### space

表示键盘上的逻辑按键“Space”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### speechCorrectionList

表示键盘上的逻辑按键“Speech Correction List”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### speechInputToggle

表示键盘上的逻辑按键“Speech Input Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### spellCheck

表示键盘上的逻辑按键“Spell Check”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### splitScreenToggle

表示键盘上的逻辑按键“Split Screen Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### standby

表示键盘上的逻辑按键“Standby”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### startOfPlatformPlanes

掩码值最低的平台平面，超过此值的按键都被视为自动生成。

此值用于平台特定代码生成 Flutter 按键代码。

### stbInput

表示键盘上的逻辑按键“STB Input”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### stbPower

表示键盘上的逻辑按键“STB Power”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### subtitle

表示键盘上的逻辑按键“Subtitle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### superKey

表示键盘上的逻辑按键“Super”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### suspend

表示键盘上的逻辑按键“Suspend”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### symbol

表示键盘上的逻辑按键“Symbol”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### symbolLock

表示键盘上的逻辑按键“Symbol Lock”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tab

表示键盘上的逻辑按键“Tab”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### teletext

表示键盘上的逻辑按键“Teletext”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tilde

表示键盘上的逻辑按键“Tilde”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tv

表示键盘上的逻辑按键“TV”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tv3DMode

表示键盘上的逻辑按键“TV 3 D Mode”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvAntennaCable

表示键盘上的逻辑按键“TV Antenna Cable”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvAudioDescription

表示键盘上的逻辑按键“TV Audio Description”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvAudioDescriptionMixDown

表示键盘上的逻辑按键“TV Audio Description Mix Down”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvAudioDescriptionMixUp

表示键盘上的逻辑按键“TV Audio Description Mix Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvContentsMenu

表示键盘上的逻辑按键“TV Contents Menu”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvDataService

表示键盘上的逻辑按键“TV Data Service”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInput

表示键盘上的逻辑按键“TV Input”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputComponent1

表示键盘上的逻辑按键“TV Input Component 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputComponent2

表示键盘上的逻辑按键“TV Input Component 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputComposite1

表示键盘上的逻辑按键“TV Input Composite 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputComposite2

表示键盘上的逻辑按键“TV Input Composite 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputHDMI1

表示键盘上的逻辑按键“TV Input HDMI 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputHDMI2

表示键盘上的逻辑按键“TV Input HDMI 2”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputHDMI3

表示键盘上的逻辑按键“TV Input HDMI 3”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputHDMI4

表示键盘上的逻辑按键“TV Input HDMI 4”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvInputVGA1

表示键盘上的逻辑按键“TV Input VGA 1”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvMediaContext

表示键盘上的逻辑按键“TV Media Context”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvNetwork

表示键盘上的逻辑按键“TV Network”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvNumberEntry

表示键盘上的逻辑按键“TV Number Entry”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvPower

表示键盘上的逻辑按键“TV Power”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvRadioService

表示键盘上的逻辑按键“TV Radio Service”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvSatellite

表示键盘上的逻辑按键“TV Satellite”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvSatelliteBS

表示键盘上的逻辑按键“TV Satellite BS”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvSatelliteCS

表示键盘上的逻辑按键“TV Satellite CS”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvSatelliteToggle

表示键盘上的逻辑按键“TV Satellite Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvTerrestrialAnalog

表示键盘上的逻辑按键“TV Terrestrial Analog”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvTerrestrialDigital

表示键盘上的逻辑按键“TV Terrestrial Digital”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### tvTimer

表示键盘上的逻辑按键“TV Timer”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### underscore

表示键盘上的逻辑按键“Underscore”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### undo

表示键盘上的逻辑按键“Undo”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### unicodePlane

具有 Unicode 表示形式的按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### unidentified

表示键盘上的逻辑按键“Unidentified”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### unprintablePlane

由 Chromium 定义且没有 Unicode 表示形式的按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### valueMask

按键代码中 32 位数值部分的掩码。

此值用于平台特定代码生成 Flutter 按键代码。

### videoModeNext

表示键盘上的逻辑按键“Video Mode Next”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### voiceDial

表示键盘上的逻辑按键“Voice Dial”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### wakeUp

表示键盘上的逻辑按键“Wake Up”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### webPlane

为 Web 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### windowsPlane

为 Windows 嵌入层定义的私有按键的平面值。

此值用于平台特定代码生成 Flutter 按键代码。

### wink

表示键盘上的逻辑按键“Wink”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### zenkaku

表示键盘上的逻辑按键“Zenkaku”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### zenkakuHankaku

表示键盘上的逻辑按键“Zenkaku Hankaku”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### zoomIn

表示键盘上的逻辑按键“Zoom In”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### zoomOut

表示键盘上的逻辑按键“Zoom Out”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

### zoomToggle

表示键盘上的逻辑按键“Zoom Toggle”。

更多信息请参阅函数 [RawKeyEvent.logicalKey]。

## 静态方法

### collapseSynonyms

```dart
Set<LogicalKeyboardKey> collapseSynonyms(
  Set<LogicalKeyboardKey> input,
)
```

接收一组按键，返回同一组按键，但其中带有同义关系的按键会被替换。

例如，可用它把包含 [controlRight]、[controlLeft] 等成员的按键集合，转换为只包含 [control] 的集合，从而可以提出"是否有任意一个 control 键被按下"这样的问题。

### expandSynonyms

```dart
Set<LogicalKeyboardKey> expandSynonyms(
  Set<LogicalKeyboardKey> input,
)
```

返回给定集合，其中任何伪按键都被展开为它们的同义按键。

例如，可用它把包含 [control]、[shift] 等成员的按键集合，转换为包含 [controlLeft]、[controlRight]、[shiftLeft] 和 [shiftRight] 的集合。

### findKeyByKeyId

```dart
LogicalKeyboardKey? findKeyByKeyId(int keyId)
```

返回与给定 ID 匹配的 [LogicalKeyboardKey] 常量；如果找不到，则返回 null。

### isControlCharacter

```dart
bool isControlCharacter(String label)
```

如果给定的标签代表一个 Unicode 控制字符，则返回 true。

控制字符的例子包括 "U+000A LINE FEED (LF)" 或 "U+001B ESCAPE (ESC)" 这样的字符。

更多信息请参阅 <https://en.wikipedia.org/wiki/Unicode_control_characters>。

[RawKeyEvent] 的子类用它来辅助构造 ID。

## 实例属性

### debugName

no setter
此键盘按键要打印的调试字符串，在发布模式下为 null。

对于可打印按键，这通常是与 [keyLabel] 相关、更具描述性的名称，如 "Key A"、"Digit 1"、"Backslash"。对于标有重音字母的按键，也可能返回带重音的字母（如 "Key Ù"）。

对于其他按键，此值会从预定义映射表中查找完整的按键名称（与 [keyLabel] 的值相同），如 "F1"、"Shift Left" 或 "Media Down"。如果某个按键没有按键标签数据，则返回一个说明该 ID 的名称（如 "Key with ID 0x00100012345"）。

### isAutogenerated

no setter
如果此对象的 [keyId] 是由 Flutter 自动生成的，则返回 true。

自动生成的按键 ID 是针对 Flutter 无法识别的平台按键代码而生成的，不应以持久化的方式使用这些 ID。

自动生成的 ID 应该很少出现：Flutter 支持绝大多数按键。

生成 Unicode 字符的按键（即使 Flutter 不认识）不会让 [isAutogenerated] 返回 true，因为它们会被分配一个基于 Unicode、保持稳定的代码。

如果 Flutter 之后为此前不支持的按键代码添加了支持，其报告的 ID 会发生变化，但在 Flutter 添加识别支持之前，该 ID 在其产生的平台上会保持稳定。

举例来说，假设 Android 新增了一个按键代码 0xffff，代表一个新的"随心所欲"按键，那么此时自动生成的代码会是 0x1020000ffff；但一旦 Flutter 在下方的定义中加入了 "doWhatIMean" 按键，从那时起，所有拥有该"随心所欲"按键的平台上，其新代码就会变为 0x0020000ffff。

### keyId

代表此按键的唯一代码。

这是一个不透明的代码，不应通过拆解它来推导信息，因为该代码的表示形式可能随时发生变化。

### keyLabel

no setter
代表 [RawKeyEvent] 所产生字符的描述文字。

此值可用于为按键或键盘快捷键提供可读的字符串。不要用此值比较按键是否相等，请改用 [keyId] 比较。

对于可打印按键，这通常是忽略修饰键或组合按键、以大写形式呈现的可打印字符，如 "A"、"1" 或 "/"。对于标有重音字母的按键，也可能返回带重音的字母（如 "Ù"），但如果该字符是由前面的组合按键产生的（如 "`̀" 之后接键 U），则不会返回。

对于其他按键，[keyLabel] 会从预定义映射表中查找完整的按键名称，如 "F1"、"Shift Left" 或 "Media Down"。如果某个按键没有按键标签数据，此值为空字符串。

若要获取考虑了修饰键和组合按键的可打印表示形式，请参阅 [RawKeyEvent.character]。

{@macro flutter.services.RawKeyEventData.keyLabel}

### synonyms

no setter
返回给定 `key` 的一组伪按键同义词。

这样便于找到同样代表某个具体 `key` 的伪按键，从而让带有按键映射表的类既能匹配伪按键，也能匹配实际生成的按键。

返回集合中的伪按键通常用于代表在键盘上多处出现的按键，例如 [shift]、[alt]、[control] 和 [meta] 键。返回集合中的伪按键永远不会被直接生成，但如果收到更具体的按键事件，就可以用这个集合找到更通用的伪按键。例如，如果这是一个 [shiftLeft] 键，此访问器会返回集合 `<LogicalKeyboardKey>{ shift }`。
