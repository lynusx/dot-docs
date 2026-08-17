---
title: PhysicalKeyboardKey
slug: PhysicalKeyboardKey-class
---

一个具有静态值的类，用于描述从 [RawKeyEvent.physicalKey] 返回的按键。

这些值表示*物理*按键，即代表 QWERTY 键盘上某个特定按键位置的按键，忽略当前生效的任何修饰键、模式或键盘布局。这与 [LogicalKeyboardKey] 形成对比，后者表示在修饰键、模式和/或键盘布局的上下文中被解释的逻辑按键。

举例来说，如果你想做一个游戏，让 CAPS LOCK 旁边的按键（在 QWERTY 键盘上是 "A" 键）控制玩家向左移动，那么你需要查看物理按键，以确保无论该按键产生什么字符，你得到的都是键盘上该位置的按键。

反过来，如果你想实现一个应用，其中按 "Q" 键会"退出"某个功能，那么你需要查看逻辑按键来检测这一点，因为你希望它匹配标有 "Q" 的按键，而不是始终查找"TAB 键旁边的按键"——因为在法语键盘上，TAB 键旁边的按键标的是 "A"。

{@tool dartpad}
此示例展示了如何检测用户是否选择了 CAPS LOCK 键右侧的物理按键。

** See code in examples/api/lib/services/keyboard_key/physical_keyboard_key.0.dart **
{@end-tool}

另请参阅：

- [RawKeyEvent]，监听键盘事件的组件所接收的键盘事件对象。
- [Focus.onKey]，组件上用于处理按键事件的处理程序。
- [RawKeyboardListener]，一个用于监听（但不处理）键盘事件的组件。

## 构造函数

### new

```dart
const PhysicalKeyboardKey(int usbHidUsage)
```

为某个 USB HID 用途创建一个新的 PhysicalKeyboardKey 对象。

## 静态属性

### abort

表示通用键盘上按键“Abort”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### again

表示通用键盘上按键“Again”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### altLeft

表示通用键盘上按键“Alt Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### altRight

表示通用键盘上按键“Alt Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### arrowDown

表示通用键盘上按键“Arrow Down”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### arrowLeft

表示通用键盘上按键“Arrow Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### arrowRight

表示通用键盘上按键“Arrow Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### arrowUp

表示通用键盘上按键“Arrow Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### audioVolumeDown

表示通用键盘上按键“Audio Volume Down”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### audioVolumeMute

表示通用键盘上按键“Audio Volume Mute”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### audioVolumeUp

表示通用键盘上按键“Audio Volume Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### backquote

表示通用键盘上按键“Backquote”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### backslash

表示通用键盘上按键“Backslash”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### backspace

表示通用键盘上按键“Backspace”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### bassBoost

表示通用键盘上按键“Bass Boost”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### bracketLeft

表示通用键盘上按键“Bracket Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### bracketRight

表示通用键盘上按键“Bracket Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### brightnessAuto

表示通用键盘上按键“Brightness Auto”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### brightnessDown

表示通用键盘上按键“Brightness Down”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### brightnessMaximum

表示通用键盘上按键“Brightness Maximum”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### brightnessMinimum

表示通用键盘上按键“Brightness Minimum”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### brightnessToggle

表示通用键盘上按键“Brightness Toggle”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### brightnessUp

表示通用键盘上按键“Brightness Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserBack

表示通用键盘上按键“Browser Back”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserFavorites

表示通用键盘上按键“Browser Favorites”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserForward

表示通用键盘上按键“Browser Forward”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserHome

表示通用键盘上按键“Browser Home”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserRefresh

表示通用键盘上按键“Browser Refresh”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserSearch

表示通用键盘上按键“Browser Search”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### browserStop

表示通用键盘上按键“Browser Stop”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### capsLock

表示通用键盘上按键“Caps Lock”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### channelDown

表示通用键盘上按键“Channel Down”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### channelUp

表示通用键盘上按键“Channel Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### close

表示通用键盘上按键“Close”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### closedCaptionToggle

表示通用键盘上按键“Closed Caption Toggle”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### comma

表示通用键盘上按键“Comma”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### contextMenu

表示通用键盘上按键“Context Menu”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### controlLeft

表示通用键盘上按键“Control Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### controlRight

表示通用键盘上按键“Control Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### convert

表示通用键盘上按键“Convert”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### copy

表示通用键盘上按键“Copy”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### cut

表示通用键盘上按键“Cut”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### delete

表示通用键盘上按键“Delete”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit0

表示通用键盘上按键“Digit 0”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit1

表示通用键盘上按键“Digit 1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit2

表示通用键盘上按键“Digit 2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit3

表示通用键盘上按键“Digit 3”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit4

表示通用键盘上按键“Digit 4”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit5

表示通用键盘上按键“Digit 5”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit6

表示通用键盘上按键“Digit 6”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit7

表示通用键盘上按键“Digit 7”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit8

表示通用键盘上按键“Digit 8”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### digit9

表示通用键盘上按键“Digit 9”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### displayToggleIntExt

表示通用键盘上按键“Display Toggle Int Ext”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### eject

表示通用键盘上按键“Eject”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### end

表示通用键盘上按键“End”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### enter

表示通用键盘上按键“Enter”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### equal

表示通用键盘上按键“Equal”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### escape

表示通用键盘上按键“Escape”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### exit

表示通用键盘上按键“Exit”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f1

表示通用键盘上按键“F1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f10

表示通用键盘上按键“F10”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f11

表示通用键盘上按键“F11”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f12

表示通用键盘上按键“F12”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f13

表示通用键盘上按键“F13”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f14

表示通用键盘上按键“F14”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f15

表示通用键盘上按键“F15”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f16

表示通用键盘上按键“F16”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f17

表示通用键盘上按键“F17”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f18

表示通用键盘上按键“F18”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f19

表示通用键盘上按键“F19”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f2

表示通用键盘上按键“F2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f20

表示通用键盘上按键“F20”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f21

表示通用键盘上按键“F21”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f22

表示通用键盘上按键“F22”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f23

表示通用键盘上按键“F23”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f24

表示通用键盘上按键“F24”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f3

表示通用键盘上按键“F3”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f4

表示通用键盘上按键“F4”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f5

表示通用键盘上按键“F5”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f6

表示通用键盘上按键“F6”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f7

表示通用键盘上按键“F7”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f8

表示通用键盘上按键“F8”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### f9

表示通用键盘上按键“F9”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### find

表示通用键盘上按键“Find”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### fn

表示通用键盘上按键“Fn”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### fnLock

表示通用键盘上按键“Fn Lock”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton1

表示通用键盘上按键“Game Button 1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton10

表示通用键盘上按键“Game Button 10”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton11

表示通用键盘上按键“Game Button 11”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton12

表示通用键盘上按键“Game Button 12”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton13

表示通用键盘上按键“Game Button 13”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton14

表示通用键盘上按键“Game Button 14”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton15

表示通用键盘上按键“Game Button 15”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton16

表示通用键盘上按键“Game Button 16”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton2

表示通用键盘上按键“Game Button 2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton3

表示通用键盘上按键“Game Button 3”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton4

表示通用键盘上按键“Game Button 4”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton5

表示通用键盘上按键“Game Button 5”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton6

表示通用键盘上按键“Game Button 6”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton7

表示通用键盘上按键“Game Button 7”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton8

表示通用键盘上按键“Game Button 8”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButton9

表示通用键盘上按键“Game Button 9”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonA

表示通用键盘上按键“Game Button A”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonB

表示通用键盘上按键“Game Button B”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonC

表示通用键盘上按键“Game Button C”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonLeft1

表示通用键盘上按键“Game Button Left 1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonLeft2

表示通用键盘上按键“Game Button Left 2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonMode

表示通用键盘上按键“Game Button Mode”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonRight1

表示通用键盘上按键“Game Button Right 1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonRight2

表示通用键盘上按键“Game Button Right 2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonSelect

表示通用键盘上按键“Game Button Select”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonStart

表示通用键盘上按键“Game Button Start”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonThumbLeft

表示通用键盘上按键“Game Button Thumb Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonThumbRight

表示通用键盘上按键“Game Button Thumb Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonX

表示通用键盘上按键“Game Button X”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonY

表示通用键盘上按键“Game Button Y”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### gameButtonZ

表示通用键盘上按键“Game Button Z”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### help

表示通用键盘上按键“Help”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### home

表示通用键盘上按键“Home”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### hyper

表示通用键盘上按键“Hyper”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### info

表示通用键盘上按键“Info”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### insert

表示通用键盘上按键“Insert”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### intlBackslash

表示通用键盘上按键“Intl Backslash”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### intlRo

表示通用键盘上按键“Intl Ro”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### intlYen

表示通用键盘上按键“Intl Yen”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### kanaMode

表示通用键盘上按键“Kana Mode”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### kbdIllumDown

表示通用键盘上按键“Kbd Illum Down”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### kbdIllumUp

表示通用键盘上按键“Kbd Illum Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyA

表示通用键盘上按键“Key A”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyB

表示通用键盘上按键“Key B”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyC

表示通用键盘上按键“Key C”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyD

表示通用键盘上按键“Key D”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyE

表示通用键盘上按键“Key E”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyF

表示通用键盘上按键“Key F”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyG

表示通用键盘上按键“Key G”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyH

表示通用键盘上按键“Key H”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyI

表示通用键盘上按键“Key I”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyJ

表示通用键盘上按键“Key J”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyK

表示通用键盘上按键“Key K”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyL

表示通用键盘上按键“Key L”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyM

表示通用键盘上按键“Key M”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyN

表示通用键盘上按键“Key N”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyO

表示通用键盘上按键“Key O”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyP

表示通用键盘上按键“Key P”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyQ

表示通用键盘上按键“Key Q”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyR

表示通用键盘上按键“Key R”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyS

表示通用键盘上按键“Key S”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyT

表示通用键盘上按键“Key T”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyU

表示通用键盘上按键“Key U”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyV

表示通用键盘上按键“Key V”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyW

表示通用键盘上按键“Key W”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyX

表示通用键盘上按键“Key X”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyY

表示通用键盘上按键“Key Y”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyZ

表示通用键盘上按键“Key Z”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### keyboardLayoutSelect

表示通用键盘上按键“Keyboard Layout Select”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### knownPhysicalKeys

no setter
所有预定义常量 [PhysicalKeyboardKey] 的列表。

### lang1

表示通用键盘上按键“Lang 1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### lang2

表示通用键盘上按键“Lang 2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### lang3

表示通用键盘上按键“Lang 3”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### lang4

表示通用键盘上按键“Lang 4”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### lang5

表示通用键盘上按键“Lang 5”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchApp1

表示通用键盘上按键“Launch App1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchApp2

表示通用键盘上按键“Launch App2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchAssistant

表示通用键盘上按键“Launch Assistant”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchAudioBrowser

表示通用键盘上按键“Launch Audio Browser”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchCalendar

表示通用键盘上按键“Launch Calendar”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchContacts

表示通用键盘上按键“Launch Contacts”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchControlPanel

表示通用键盘上按键“Launch Control Panel”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchDocuments

表示通用键盘上按键“Launch Documents”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchInternetBrowser

表示通用键盘上按键“Launch Internet Browser”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchKeyboardLayout

表示通用键盘上按键“Launch Keyboard Layout”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchMail

表示通用键盘上按键“Launch Mail”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchPhone

表示通用键盘上按键“Launch Phone”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchScreenSaver

表示通用键盘上按键“Launch Screen Saver”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchSpreadsheet

表示通用键盘上按键“Launch Spreadsheet”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### launchWordProcessor

表示通用键盘上按键“Launch Word Processor”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### lockScreen

表示通用键盘上按键“Lock Screen”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### logOff

表示通用键盘上按键“Log Off”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mailForward

表示通用键盘上按键“Mail Forward”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mailReply

表示通用键盘上按键“Mail Reply”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mailSend

表示通用键盘上按键“Mail Send”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaFastForward

表示通用键盘上按键“Media Fast Forward”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaLast

表示通用键盘上按键“Media Last”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaPause

表示通用键盘上按键“Media Pause”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaPlay

表示通用键盘上按键“Media Play”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaPlayPause

表示通用键盘上按键“Media Play Pause”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaRecord

表示通用键盘上按键“Media Record”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaRewind

表示通用键盘上按键“Media Rewind”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaSelect

表示通用键盘上按键“Media Select”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaStop

表示通用键盘上按键“Media Stop”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaTrackNext

表示通用键盘上按键“Media Track Next”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### mediaTrackPrevious

表示通用键盘上按键“Media Track Previous”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### metaLeft

表示通用键盘上按键“Meta Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### metaRight

表示通用键盘上按键“Meta Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### microphoneMuteToggle

表示通用键盘上按键“Microphone Mute Toggle”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### minus

表示通用键盘上按键“Minus”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### newKey

表示通用键盘上按键“New Key”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### nonConvert

表示通用键盘上按键“Non Convert”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numLock

表示通用键盘上按键“Num Lock”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad0

表示通用键盘上按键“Numpad 0”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad1

表示通用键盘上按键“Numpad 1”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad2

表示通用键盘上按键“Numpad 2”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad3

表示通用键盘上按键“Numpad 3”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad4

表示通用键盘上按键“Numpad 4”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad5

表示通用键盘上按键“Numpad 5”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad6

表示通用键盘上按键“Numpad 6”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad7

表示通用键盘上按键“Numpad 7”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad8

表示通用键盘上按键“Numpad 8”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpad9

表示通用键盘上按键“Numpad 9”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadAdd

表示通用键盘上按键“Numpad Add”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadBackspace

表示通用键盘上按键“Numpad Backspace”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadClear

表示通用键盘上按键“Numpad Clear”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadClearEntry

表示通用键盘上按键“Numpad Clear Entry”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadComma

表示通用键盘上按键“Numpad Comma”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadDecimal

表示通用键盘上按键“Numpad Decimal”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadDivide

表示通用键盘上按键“Numpad Divide”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadEnter

表示通用键盘上按键“Numpad Enter”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadEqual

表示通用键盘上按键“Numpad Equal”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadMemoryAdd

表示通用键盘上按键“Numpad Memory Add”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadMemoryClear

表示通用键盘上按键“Numpad Memory Clear”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadMemoryRecall

表示通用键盘上按键“Numpad Memory Recall”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadMemoryStore

表示通用键盘上按键“Numpad Memory Store”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadMemorySubtract

表示通用键盘上按键“Numpad Memory Subtract”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadMultiply

表示通用键盘上按键“Numpad Multiply”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadParenLeft

表示通用键盘上按键“Numpad Paren Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadParenRight

表示通用键盘上按键“Numpad Paren Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadSignChange

表示通用键盘上按键“Numpad Sign Change”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### numpadSubtract

表示通用键盘上按键“Numpad Subtract”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### open

表示通用键盘上按键“Open”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### pageDown

表示通用键盘上按键“Page Down”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### pageUp

表示通用键盘上按键“Page Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### paste

表示通用键盘上按键“Paste”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### pause

表示通用键盘上按键“Pause”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### period

表示通用键盘上按键“Period”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### power

表示通用键盘上按键“Power”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### print

表示通用键盘上按键“Print”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### printScreen

表示通用键盘上按键“Print Screen”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### privacyScreenToggle

表示通用键盘上按键“Privacy Screen Toggle”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### programGuide

表示通用键盘上按键“Program Guide”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### props

表示通用键盘上按键“Props”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### quote

表示通用键盘上按键“Quote”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### redo

表示通用键盘上按键“Redo”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### resume

表示通用键盘上按键“Resume”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### save

表示通用键盘上按键“Save”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### scrollLock

表示通用键盘上按键“Scroll Lock”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### select

表示通用键盘上按键“Select”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### selectTask

表示通用键盘上按键“Select Task”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### semicolon

表示通用键盘上按键“Semicolon”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### shiftLeft

表示通用键盘上按键“Shift Left”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### shiftRight

表示通用键盘上按键“Shift Right”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### showAllWindows

表示通用键盘上按键“Show All Windows”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### slash

表示通用键盘上按键“Slash”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### sleep

表示通用键盘上按键“Sleep”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### space

表示通用键盘上按键“Space”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### speechInputToggle

表示通用键盘上按键“Speech Input Toggle”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### spellCheck

表示通用键盘上按键“Spell Check”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### superKey

表示通用键盘上按键“Super Key”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### suspend

表示通用键盘上按键“Suspend”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### tab

表示通用键盘上按键“Tab”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### turbo

表示通用键盘上按键“Turbo”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### undo

表示通用键盘上按键“Undo”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### usbErrorRollOver

表示通用键盘上按键“Usb Error Roll Over”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### usbErrorUndefined

表示通用键盘上按键“Usb Error Undefined”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### usbPostFail

表示通用键盘上按键“Usb Post Fail”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### usbReserved

表示通用键盘上按键“Usb Reserved”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### wakeUp

表示通用键盘上按键“Wake Up”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### zoomIn

表示通用键盘上按键“Zoom In”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### zoomOut

表示通用键盘上按键“Zoom Out”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

### zoomToggle

表示通用键盘上按键“Zoom Toggle”的物理位置。

更多信息请参阅函数 [RawKeyEvent.physicalKey]。

## 静态方法

### findKeyByCode

```dart
PhysicalKeyboardKey? findKeyByCode(int usageCode)
```

查找与给定 USB HID 用途代码匹配的已知 [PhysicalKeyboardKey]。

## 实例属性

### debugName

no setter
此键盘按键要打印的调试字符串，在发布模式下为 null。

### usbHidUsage

此键盘上该物理按键唯一的 USB HID 用途 ID。

由于平台 API 存在差异，这可能不是硬件实际的 HID 用途代码，而是根据平台上可获取的信息推导出的值。

有关 HID 用途值及其含义，请参阅 <https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf>。
