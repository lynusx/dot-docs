---
title: PhysicalKeyboardKey
slug: PhysicalKeyboardKey-class
---

A class with static values that describe the keys that are returned from [RawKeyEvent.physicalKey].

These represent *physical* keys, which are keys which represent a particular key location on a QWERTY keyboard. It ignores any modifiers, modes, or keyboard layouts which may be in effect. This is contrast to [LogicalKeyboardKey], which represents a logical key interpreted in the context of modifiers, modes, and/or keyboard layouts.

As an example, if you wanted a game where the key next to the CAPS LOCK (the "A" key on a QWERTY keyboard) moved the player to the left, you'd want to look at the physical key to make sure that regardless of the character the key produces, you got the key that is in that location on the keyboard.

Conversely, if you wanted to implement an app where the "Q" key "quit" something, you'd want to look at the logical key to detect this, since you would like to have it match the key with "Q" on it, instead of always looking for "the key next to the TAB key", since on a French keyboard, the key next to the TAB key has an "A" on it.

{@tool dartpad}
This example shows how to detect if the user has selected the physical key to the right of the CAPS LOCK key.

** See code in examples/api/lib/services/keyboard_key/physical_keyboard_key.0.dart **
{@end-tool}

See also:

- [RawKeyEvent], the keyboard event object received by widgets that listen to keyboard events.
- [Focus.onKey], the handler on a widget that lets you handle key events.
- [RawKeyboardListener], a widget used to listen to keyboard events (but not handle them).

## 构造函数

### new

```dart
const PhysicalKeyboardKey(int usbHidUsage)
```

Creates a new PhysicalKeyboardKey object for a USB HID usage.

## 静态属性

### abort
Represents the location of the "Abort" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### again
Represents the location of the "Again" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### altLeft
Represents the location of the "Alt Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### altRight
Represents the location of the "Alt Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### arrowDown
Represents the location of the "Arrow Down" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### arrowLeft
Represents the location of the "Arrow Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### arrowRight
Represents the location of the "Arrow Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### arrowUp
Represents the location of the "Arrow Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### audioVolumeDown
Represents the location of the "Audio Volume Down" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### audioVolumeMute
Represents the location of the "Audio Volume Mute" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### audioVolumeUp
Represents the location of the "Audio Volume Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### backquote
Represents the location of the "Backquote" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### backslash
Represents the location of the "Backslash" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### backspace
Represents the location of the "Backspace" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### bassBoost
Represents the location of the "Bass Boost" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### bracketLeft
Represents the location of the "Bracket Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### bracketRight
Represents the location of the "Bracket Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### brightnessAuto
Represents the location of the "Brightness Auto" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### brightnessDown
Represents the location of the "Brightness Down" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### brightnessMaximum
Represents the location of the "Brightness Maximum" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### brightnessMinimum
Represents the location of the "Brightness Minimum" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### brightnessToggle
Represents the location of the "Brightness Toggle" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### brightnessUp
Represents the location of the "Brightness Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserBack
Represents the location of the "Browser Back" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserFavorites
Represents the location of the "Browser Favorites" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserForward
Represents the location of the "Browser Forward" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserHome
Represents the location of the "Browser Home" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserRefresh
Represents the location of the "Browser Refresh" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserSearch
Represents the location of the "Browser Search" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### browserStop
Represents the location of the "Browser Stop" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### capsLock
Represents the location of the "Caps Lock" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### channelDown
Represents the location of the "Channel Down" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### channelUp
Represents the location of the "Channel Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### close
Represents the location of the "Close" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### closedCaptionToggle
Represents the location of the "Closed Caption Toggle" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### comma
Represents the location of the "Comma" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### contextMenu
Represents the location of the "Context Menu" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### controlLeft
Represents the location of the "Control Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### controlRight
Represents the location of the "Control Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### convert
Represents the location of the "Convert" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### copy
Represents the location of the "Copy" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### cut
Represents the location of the "Cut" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### delete
Represents the location of the "Delete" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit0
Represents the location of the "Digit 0" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit1
Represents the location of the "Digit 1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit2
Represents the location of the "Digit 2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit3
Represents the location of the "Digit 3" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit4
Represents the location of the "Digit 4" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit5
Represents the location of the "Digit 5" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit6
Represents the location of the "Digit 6" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit7
Represents the location of the "Digit 7" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit8
Represents the location of the "Digit 8" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### digit9
Represents the location of the "Digit 9" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### displayToggleIntExt
Represents the location of the "Display Toggle Int Ext" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### eject
Represents the location of the "Eject" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### end
Represents the location of the "End" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### enter
Represents the location of the "Enter" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### equal
Represents the location of the "Equal" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### escape
Represents the location of the "Escape" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### exit
Represents the location of the "Exit" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f1
Represents the location of the "F1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f10
Represents the location of the "F10" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f11
Represents the location of the "F11" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f12
Represents the location of the "F12" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f13
Represents the location of the "F13" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f14
Represents the location of the "F14" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f15
Represents the location of the "F15" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f16
Represents the location of the "F16" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f17
Represents the location of the "F17" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f18
Represents the location of the "F18" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f19
Represents the location of the "F19" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f2
Represents the location of the "F2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f20
Represents the location of the "F20" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f21
Represents the location of the "F21" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f22
Represents the location of the "F22" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f23
Represents the location of the "F23" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f24
Represents the location of the "F24" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f3
Represents the location of the "F3" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f4
Represents the location of the "F4" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f5
Represents the location of the "F5" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f6
Represents the location of the "F6" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f7
Represents the location of the "F7" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f8
Represents the location of the "F8" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### f9
Represents the location of the "F9" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### find
Represents the location of the "Find" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### fn
Represents the location of the "Fn" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### fnLock
Represents the location of the "Fn Lock" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton1
Represents the location of the "Game Button 1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton10
Represents the location of the "Game Button 10" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton11
Represents the location of the "Game Button 11" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton12
Represents the location of the "Game Button 12" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton13
Represents the location of the "Game Button 13" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton14
Represents the location of the "Game Button 14" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton15
Represents the location of the "Game Button 15" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton16
Represents the location of the "Game Button 16" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton2
Represents the location of the "Game Button 2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton3
Represents the location of the "Game Button 3" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton4
Represents the location of the "Game Button 4" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton5
Represents the location of the "Game Button 5" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton6
Represents the location of the "Game Button 6" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton7
Represents the location of the "Game Button 7" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton8
Represents the location of the "Game Button 8" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButton9
Represents the location of the "Game Button 9" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonA
Represents the location of the "Game Button A" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonB
Represents the location of the "Game Button B" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonC
Represents the location of the "Game Button C" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonLeft1
Represents the location of the "Game Button Left 1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonLeft2
Represents the location of the "Game Button Left 2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonMode
Represents the location of the "Game Button Mode" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonRight1
Represents the location of the "Game Button Right 1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonRight2
Represents the location of the "Game Button Right 2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonSelect
Represents the location of the "Game Button Select" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonStart
Represents the location of the "Game Button Start" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonThumbLeft
Represents the location of the "Game Button Thumb Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonThumbRight
Represents the location of the "Game Button Thumb Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonX
Represents the location of the "Game Button X" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonY
Represents the location of the "Game Button Y" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### gameButtonZ
Represents the location of the "Game Button Z" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### help
Represents the location of the "Help" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### home
Represents the location of the "Home" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### hyper
Represents the location of the "Hyper" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### info
Represents the location of the "Info" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### insert
Represents the location of the "Insert" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### intlBackslash
Represents the location of the "Intl Backslash" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### intlRo
Represents the location of the "Intl Ro" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### intlYen
Represents the location of the "Intl Yen" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### kanaMode
Represents the location of the "Kana Mode" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### kbdIllumDown
Represents the location of the "Kbd Illum Down" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### kbdIllumUp
Represents the location of the "Kbd Illum Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyA
Represents the location of the "Key A" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyB
Represents the location of the "Key B" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyC
Represents the location of the "Key C" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyD
Represents the location of the "Key D" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyE
Represents the location of the "Key E" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyF
Represents the location of the "Key F" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyG
Represents the location of the "Key G" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyH
Represents the location of the "Key H" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyI
Represents the location of the "Key I" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyJ
Represents the location of the "Key J" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyK
Represents the location of the "Key K" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyL
Represents the location of the "Key L" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyM
Represents the location of the "Key M" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyN
Represents the location of the "Key N" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyO
Represents the location of the "Key O" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyP
Represents the location of the "Key P" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyQ
Represents the location of the "Key Q" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyR
Represents the location of the "Key R" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyS
Represents the location of the "Key S" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyT
Represents the location of the "Key T" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyU
Represents the location of the "Key U" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyV
Represents the location of the "Key V" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyW
Represents the location of the "Key W" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyX
Represents the location of the "Key X" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyY
Represents the location of the "Key Y" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyZ
Represents the location of the "Key Z" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### keyboardLayoutSelect
Represents the location of the "Keyboard Layout Select" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### knownPhysicalKeys
no setter
A list of all predefined constant [PhysicalKeyboardKey]s.

### lang1
Represents the location of the "Lang 1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### lang2
Represents the location of the "Lang 2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### lang3
Represents the location of the "Lang 3" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### lang4
Represents the location of the "Lang 4" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### lang5
Represents the location of the "Lang 5" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchApp1
Represents the location of the "Launch App1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchApp2
Represents the location of the "Launch App2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchAssistant
Represents the location of the "Launch Assistant" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchAudioBrowser
Represents the location of the "Launch Audio Browser" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchCalendar
Represents the location of the "Launch Calendar" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchContacts
Represents the location of the "Launch Contacts" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchControlPanel
Represents the location of the "Launch Control Panel" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchDocuments
Represents the location of the "Launch Documents" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchInternetBrowser
Represents the location of the "Launch Internet Browser" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchKeyboardLayout
Represents the location of the "Launch Keyboard Layout" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchMail
Represents the location of the "Launch Mail" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchPhone
Represents the location of the "Launch Phone" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchScreenSaver
Represents the location of the "Launch Screen Saver" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchSpreadsheet
Represents the location of the "Launch Spreadsheet" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### launchWordProcessor
Represents the location of the "Launch Word Processor" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### lockScreen
Represents the location of the "Lock Screen" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### logOff
Represents the location of the "Log Off" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mailForward
Represents the location of the "Mail Forward" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mailReply
Represents the location of the "Mail Reply" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mailSend
Represents the location of the "Mail Send" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaFastForward
Represents the location of the "Media Fast Forward" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaLast
Represents the location of the "Media Last" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaPause
Represents the location of the "Media Pause" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaPlay
Represents the location of the "Media Play" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaPlayPause
Represents the location of the "Media Play Pause" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaRecord
Represents the location of the "Media Record" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaRewind
Represents the location of the "Media Rewind" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaSelect
Represents the location of the "Media Select" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaStop
Represents the location of the "Media Stop" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaTrackNext
Represents the location of the "Media Track Next" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### mediaTrackPrevious
Represents the location of the "Media Track Previous" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### metaLeft
Represents the location of the "Meta Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### metaRight
Represents the location of the "Meta Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### microphoneMuteToggle
Represents the location of the "Microphone Mute Toggle" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### minus
Represents the location of the "Minus" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### newKey
Represents the location of the "New Key" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### nonConvert
Represents the location of the "Non Convert" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numLock
Represents the location of the "Num Lock" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad0
Represents the location of the "Numpad 0" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad1
Represents the location of the "Numpad 1" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad2
Represents the location of the "Numpad 2" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad3
Represents the location of the "Numpad 3" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad4
Represents the location of the "Numpad 4" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad5
Represents the location of the "Numpad 5" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad6
Represents the location of the "Numpad 6" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad7
Represents the location of the "Numpad 7" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad8
Represents the location of the "Numpad 8" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpad9
Represents the location of the "Numpad 9" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadAdd
Represents the location of the "Numpad Add" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadBackspace
Represents the location of the "Numpad Backspace" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadClear
Represents the location of the "Numpad Clear" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadClearEntry
Represents the location of the "Numpad Clear Entry" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadComma
Represents the location of the "Numpad Comma" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadDecimal
Represents the location of the "Numpad Decimal" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadDivide
Represents the location of the "Numpad Divide" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadEnter
Represents the location of the "Numpad Enter" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadEqual
Represents the location of the "Numpad Equal" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadMemoryAdd
Represents the location of the "Numpad Memory Add" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadMemoryClear
Represents the location of the "Numpad Memory Clear" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadMemoryRecall
Represents the location of the "Numpad Memory Recall" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadMemoryStore
Represents the location of the "Numpad Memory Store" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadMemorySubtract
Represents the location of the "Numpad Memory Subtract" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadMultiply
Represents the location of the "Numpad Multiply" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadParenLeft
Represents the location of the "Numpad Paren Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadParenRight
Represents the location of the "Numpad Paren Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadSignChange
Represents the location of the "Numpad Sign Change" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### numpadSubtract
Represents the location of the "Numpad Subtract" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### open
Represents the location of the "Open" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### pageDown
Represents the location of the "Page Down" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### pageUp
Represents the location of the "Page Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### paste
Represents the location of the "Paste" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### pause
Represents the location of the "Pause" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### period
Represents the location of the "Period" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### power
Represents the location of the "Power" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### print
Represents the location of the "Print" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### printScreen
Represents the location of the "Print Screen" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### privacyScreenToggle
Represents the location of the "Privacy Screen Toggle" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### programGuide
Represents the location of the "Program Guide" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### props
Represents the location of the "Props" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### quote
Represents the location of the "Quote" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### redo
Represents the location of the "Redo" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### resume
Represents the location of the "Resume" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### save
Represents the location of the "Save" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### scrollLock
Represents the location of the "Scroll Lock" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### select
Represents the location of the "Select" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### selectTask
Represents the location of the "Select Task" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### semicolon
Represents the location of the "Semicolon" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### shiftLeft
Represents the location of the "Shift Left" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### shiftRight
Represents the location of the "Shift Right" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### showAllWindows
Represents the location of the "Show All Windows" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### slash
Represents the location of the "Slash" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### sleep
Represents the location of the "Sleep" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### space
Represents the location of the "Space" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### speechInputToggle
Represents the location of the "Speech Input Toggle" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### spellCheck
Represents the location of the "Spell Check" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### superKey
Represents the location of the "Super Key" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### suspend
Represents the location of the "Suspend" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### tab
Represents the location of the "Tab" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### turbo
Represents the location of the "Turbo" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### undo
Represents the location of the "Undo" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### usbErrorRollOver
Represents the location of the "Usb Error Roll Over" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### usbErrorUndefined
Represents the location of the "Usb Error Undefined" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### usbPostFail
Represents the location of the "Usb Post Fail" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### usbReserved
Represents the location of the "Usb Reserved" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### wakeUp
Represents the location of the "Wake Up" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### zoomIn
Represents the location of the "Zoom In" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### zoomOut
Represents the location of the "Zoom Out" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

### zoomToggle
Represents the location of the "Zoom Toggle" key on a generalized keyboard.

See the function [RawKeyEvent.physicalKey] for more information.

## 静态方法

### findKeyByCode

```dart
PhysicalKeyboardKey? findKeyByCode(int usageCode)
```

Finds a known [PhysicalKeyboardKey] that matches the given USB HID usage code.

## 实例属性

### debugName
no setter
The debug string to print for this keyboard key, which will be null in release mode.

### usbHidUsage
The unique USB HID usage ID of this physical key on the keyboard.

Due to the variations in platform APIs, this may not be the actual HID usage code from the hardware, but a value derived from available information on the platform.

See <https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf> for the HID usage values and their meanings.

