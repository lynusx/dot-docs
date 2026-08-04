---
title: LogicalKeyboardKey
slug: LogicalKeyboardKey-class
---

A class with static values that describe the keys that are returned from [RawKeyEvent.logicalKey].

These represent *logical* keys, which are keys which are interpreted in the context of any modifiers, modes, or keyboard layouts which may be in effect.

This is contrast to [PhysicalKeyboardKey], which represents a physical key in a particular location on the keyboard, without regard for the modifier state, mode, or keyboard layout.

As an example, if you wanted to implement an app where the "Q" key "quit" something, you'd want to look at the logical key to detect this, since you would like to have it match the key with "Q" on it, instead of always looking for "the key next to the TAB key", since on a French keyboard, the key next to the TAB key has an "A" on it.

Conversely, if you wanted a game where the key next to the CAPS LOCK (the "A" key on a QWERTY keyboard) moved the player to the left, you'd want to look at the physical key to make sure that regardless of the character the key produces, you got the key that is in that location on the keyboard.

{@tool dartpad}
This example shows how to detect if the user has selected the logical "Q" key and handle the key if they have.

** See code in examples/api/lib/services/keyboard_key/logical_keyboard_key.0.dart **
{@end-tool}
See also:

- [RawKeyEvent], the keyboard event object received by widgets that listen to keyboard events.
- [Focus.onKey], the handler on a widget that lets you handle key events.
- [RawKeyboardListener], a widget used to listen to keyboard events (but not handle them).

## 构造函数

### new

```dart
const LogicalKeyboardKey(int keyId)
```

Creates a new LogicalKeyboardKey object for a key ID.

## 静态属性

### abort
Represents the logical "Abort" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### accel
Represents the logical "Accel" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### accept
Represents the logical "Accept" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### add
Represents the logical "Add" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### again
Represents the logical "Again" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### allCandidates
Represents the logical "All Candidates" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### alphanumeric
Represents the logical "Alphanumeric" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### alt
Represents the logical "Alt" key on the keyboard.

This key represents the union of the keys {altLeft, altRight} when comparing keys. This key will never be generated directly, its main use is in defining key maps.

### altGraph
Represents the logical "Alt Graph" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### altLeft
Represents the logical "Alt Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### altRight
Represents the logical "Alt Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### ampersand
Represents the logical "Ampersand" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### androidPlane
The plane value for the private keys defined by the Android embedding.

This is used by platform-specific code to generate Flutter key codes.

### appSwitch
Represents the logical "App Switch" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### arrowDown
Represents the logical "Arrow Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### arrowLeft
Represents the logical "Arrow Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### arrowRight
Represents the logical "Arrow Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### arrowUp
Represents the logical "Arrow Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### asterisk
Represents the logical "Asterisk" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### at
Represents the logical "At" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### attn
Represents the logical "Attn" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioBalanceLeft
Represents the logical "Audio Balance Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioBalanceRight
Represents the logical "Audio Balance Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioBassBoostDown
Represents the logical "Audio Bass Boost Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioBassBoostToggle
Represents the logical "Audio Bass Boost Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioBassBoostUp
Represents the logical "Audio Bass Boost Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioFaderFront
Represents the logical "Audio Fader Front" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioFaderRear
Represents the logical "Audio Fader Rear" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioSurroundModeNext
Represents the logical "Audio Surround Mode Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioTrebleDown
Represents the logical "Audio Treble Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioTrebleUp
Represents the logical "Audio Treble Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioVolumeDown
Represents the logical "Audio Volume Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioVolumeMute
Represents the logical "Audio Volume Mute" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### audioVolumeUp
Represents the logical "Audio Volume Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### avrInput
Represents the logical "AVR Input" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### avrPower
Represents the logical "AVR Power" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### backquote
Represents the logical "Backquote" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### backslash
Represents the logical "Backslash" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### backspace
Represents the logical "Backspace" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### bar
Represents the logical "Bar" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### braceLeft
Represents the logical "Brace Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### braceRight
Represents the logical "Brace Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### bracketLeft
Represents the logical "Bracket Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### bracketRight
Represents the logical "Bracket Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### brightnessDown
Represents the logical "Brightness Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### brightnessUp
Represents the logical "Brightness Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserBack
Represents the logical "Browser Back" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserFavorites
Represents the logical "Browser Favorites" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserForward
Represents the logical "Browser Forward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserHome
Represents the logical "Browser Home" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserRefresh
Represents the logical "Browser Refresh" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserSearch
Represents the logical "Browser Search" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### browserStop
Represents the logical "Browser Stop" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### call
Represents the logical "Call" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### camera
Represents the logical "Camera" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### cameraFocus
Represents the logical "Camera Focus" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### cancel
Represents the logical "Cancel" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### capsLock
Represents the logical "Caps Lock" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### caret
Represents the logical "Caret" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### channelDown
Represents the logical "Channel Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### channelUp
Represents the logical "Channel Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### clear
Represents the logical "Clear" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### close
Represents the logical "Close" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### closedCaptionToggle
Represents the logical "Closed Caption Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### codeInput
Represents the logical "Code Input" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colon
Represents the logical "Colon" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colorF0Red
Represents the logical "Color F0 Red" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colorF1Green
Represents the logical "Color F1 Green" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colorF2Yellow
Represents the logical "Color F2 Yellow" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colorF3Blue
Represents the logical "Color F3 Blue" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colorF4Grey
Represents the logical "Color F4 Grey" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### colorF5Brown
Represents the logical "Color F5 Brown" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### comma
Represents the logical "Comma" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### compose
Represents the logical "Compose" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### contextMenu
Represents the logical "Context Menu" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### control
Represents the logical "Control" key on the keyboard.

This key represents the union of the keys {controlLeft, controlRight} when comparing keys. This key will never be generated directly, its main use is in defining key maps.

### controlLeft
Represents the logical "Control Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### controlRight
Represents the logical "Control Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### convert
Represents the logical "Convert" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### copy
Represents the logical "Copy" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### crSel
Represents the logical "Cr Sel" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### cut
Represents the logical "Cut" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### delete
Represents the logical "Delete" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit0
Represents the logical "Digit 0" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit1
Represents the logical "Digit 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit2
Represents the logical "Digit 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit3
Represents the logical "Digit 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit4
Represents the logical "Digit 4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit5
Represents the logical "Digit 5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit6
Represents the logical "Digit 6" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit7
Represents the logical "Digit 7" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit8
Represents the logical "Digit 8" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### digit9
Represents the logical "Digit 9" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### dimmer
Represents the logical "Dimmer" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### displaySwap
Represents the logical "Display Swap" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### dollar
Represents the logical "Dollar" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### dvr
Represents the logical "DVR" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### eisu
Represents the logical "Eisu" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### eject
Represents the logical "Eject" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### end
Represents the logical "End" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### endCall
Represents the logical "End Call" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### enter
Represents the logical "Enter" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### equal
Represents the logical "Equal" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### eraseEof
Represents the logical "Erase Eof" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### escape
Represents the logical "Escape" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### exSel
Represents the logical "Ex Sel" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### exclamation
Represents the logical "Exclamation" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### execute
Represents the logical "Execute" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### exit
Represents the logical "Exit" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f1
Represents the logical "F1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f10
Represents the logical "F10" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f11
Represents the logical "F11" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f12
Represents the logical "F12" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f13
Represents the logical "F13" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f14
Represents the logical "F14" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f15
Represents the logical "F15" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f16
Represents the logical "F16" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f17
Represents the logical "F17" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f18
Represents the logical "F18" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f19
Represents the logical "F19" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f2
Represents the logical "F2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f20
Represents the logical "F20" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f21
Represents the logical "F21" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f22
Represents the logical "F22" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f23
Represents the logical "F23" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f24
Represents the logical "F24" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f3
Represents the logical "F3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f4
Represents the logical "F4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f5
Represents the logical "F5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f6
Represents the logical "F6" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f7
Represents the logical "F7" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f8
Represents the logical "F8" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### f9
Represents the logical "F9" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteClear0
Represents the logical "Favorite Clear 0" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteClear1
Represents the logical "Favorite Clear 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteClear2
Represents the logical "Favorite Clear 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteClear3
Represents the logical "Favorite Clear 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteRecall0
Represents the logical "Favorite Recall 0" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteRecall1
Represents the logical "Favorite Recall 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteRecall2
Represents the logical "Favorite Recall 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteRecall3
Represents the logical "Favorite Recall 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteStore0
Represents the logical "Favorite Store 0" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteStore1
Represents the logical "Favorite Store 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteStore2
Represents the logical "Favorite Store 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### favoriteStore3
Represents the logical "Favorite Store 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### finalMode
Represents the logical "Final Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### find
Represents the logical "Find" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### flutterPlane
The plane value for keys defined by Flutter.

This is used by platform-specific code to generate Flutter key codes.

### fn
Represents the logical "Fn" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### fnLock
Represents the logical "Fn Lock" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### fuchsiaPlane
The plane value for the private keys defined by the Fuchsia embedding.

This is used by platform-specific code to generate Flutter key codes.

### gameButton1
Represents the logical "Game Button 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton10
Represents the logical "Game Button 10" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton11
Represents the logical "Game Button 11" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton12
Represents the logical "Game Button 12" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton13
Represents the logical "Game Button 13" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton14
Represents the logical "Game Button 14" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton15
Represents the logical "Game Button 15" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton16
Represents the logical "Game Button 16" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton2
Represents the logical "Game Button 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton3
Represents the logical "Game Button 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton4
Represents the logical "Game Button 4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton5
Represents the logical "Game Button 5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton6
Represents the logical "Game Button 6" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton7
Represents the logical "Game Button 7" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton8
Represents the logical "Game Button 8" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButton9
Represents the logical "Game Button 9" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonA
Represents the logical "Game Button A" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonB
Represents the logical "Game Button B" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonC
Represents the logical "Game Button C" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonLeft1
Represents the logical "Game Button Left 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonLeft2
Represents the logical "Game Button Left 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonMode
Represents the logical "Game Button Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonRight1
Represents the logical "Game Button Right 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonRight2
Represents the logical "Game Button Right 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonSelect
Represents the logical "Game Button Select" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonStart
Represents the logical "Game Button Start" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonThumbLeft
Represents the logical "Game Button Thumb Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonThumbRight
Represents the logical "Game Button Thumb Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonX
Represents the logical "Game Button X" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonY
Represents the logical "Game Button Y" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gameButtonZ
Represents the logical "Game Button Z" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### glfwPlane
The plane value for the private keys defined by the GLFW embedding.

This is used by platform-specific code to generate Flutter key codes.

### goBack
Represents the logical "Go Back" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### goHome
Represents the logical "Go Home" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### greater
Represents the logical "Greater" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### groupFirst
Represents the logical "Group First" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### groupLast
Represents the logical "Group Last" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### groupNext
Represents the logical "Group Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### groupPrevious
Represents the logical "Group Previous" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### gtkPlane
The plane value for the private keys defined by the Gtk embedding.

This is used by platform-specific code to generate Flutter key codes.

### guide
Represents the logical "Guide" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### guideNextDay
Represents the logical "Guide Next Day" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### guidePreviousDay
Represents the logical "Guide Previous Day" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hangulMode
Represents the logical "Hangul Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hanjaMode
Represents the logical "Hanja Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hankaku
Represents the logical "Hankaku" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### headsetHook
Represents the logical "Headset Hook" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### help
Represents the logical "Help" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hibernate
Represents the logical "Hibernate" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hiragana
Represents the logical "Hiragana" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hiraganaKatakana
Represents the logical "Hiragana Katakana" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### home
Represents the logical "Home" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### hyper
Represents the logical "Hyper" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### info
Represents the logical "Info" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### insert
Represents the logical "Insert" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### instantReplay
Represents the logical "Instant Replay" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### intlBackslash
Represents the logical "Intl Backslash" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### intlRo
Represents the logical "Intl Ro" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### intlYen
Represents the logical "Intl Yen" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### iosPlane
The plane value for the private keys defined by the iOS embedding.

This is used by platform-specific code to generate Flutter key codes.

### junjaMode
Represents the logical "Junja Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### kanaMode
Represents the logical "Kana Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### kanjiMode
Represents the logical "Kanji Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### katakana
Represents the logical "Katakana" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### key11
Represents the logical "Key 11" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### key12
Represents the logical "Key 12" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyA
Represents the logical "Key A" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyB
Represents the logical "Key B" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyC
Represents the logical "Key C" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyD
Represents the logical "Key D" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyE
Represents the logical "Key E" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyF
Represents the logical "Key F" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyG
Represents the logical "Key G" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyH
Represents the logical "Key H" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyI
Represents the logical "Key I" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyJ
Represents the logical "Key J" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyK
Represents the logical "Key K" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyL
Represents the logical "Key L" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyM
Represents the logical "Key M" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyN
Represents the logical "Key N" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyO
Represents the logical "Key O" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyP
Represents the logical "Key P" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyQ
Represents the logical "Key Q" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyR
Represents the logical "Key R" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyS
Represents the logical "Key S" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyT
Represents the logical "Key T" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyU
Represents the logical "Key U" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyV
Represents the logical "Key V" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyW
Represents the logical "Key W" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyX
Represents the logical "Key X" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyY
Represents the logical "Key Y" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### keyZ
Represents the logical "Key Z" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### knownLogicalKeys
no setter
A list of all predefined constant [LogicalKeyboardKey]s.

### lang1
Represents the logical "Lang 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### lang2
Represents the logical "Lang 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### lang3
Represents the logical "Lang 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### lang4
Represents the logical "Lang 4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### lang5
Represents the logical "Lang 5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### lastNumberRedial
Represents the logical "Last Number Redial" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchApplication1
Represents the logical "Launch Application 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchApplication2
Represents the logical "Launch Application 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchAssistant
Represents the logical "Launch Assistant" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchCalendar
Represents the logical "Launch Calendar" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchContacts
Represents the logical "Launch Contacts" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchControlPanel
Represents the logical "Launch Control Panel" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchMail
Represents the logical "Launch Mail" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchMediaPlayer
Represents the logical "Launch Media Player" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchMusicPlayer
Represents the logical "Launch Music Player" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchPhone
Represents the logical "Launch Phone" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchScreenSaver
Represents the logical "Launch Screen Saver" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchSpreadsheet
Represents the logical "Launch Spreadsheet" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchWebBrowser
Represents the logical "Launch Web Browser" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchWebCam
Represents the logical "Launch Web Cam" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### launchWordProcessor
Represents the logical "Launch Word Processor" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### less
Represents the logical "Less" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### link
Represents the logical "Link" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### listProgram
Represents the logical "List Program" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### liveContent
Represents the logical "Live Content" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### lock
Represents the logical "Lock" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### logOff
Represents the logical "Log Off" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### macosPlane
The plane value for the private keys defined by the macOS embedding.

This is used by platform-specific code to generate Flutter key codes.

### mailForward
Represents the logical "Mail Forward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mailReply
Represents the logical "Mail Reply" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mailSend
Represents the logical "Mail Send" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mannerMode
Represents the logical "Manner Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaApps
Represents the logical "Media Apps" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaAudioTrack
Represents the logical "Media Audio Track" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaClose
Represents the logical "Media Close" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaFastForward
Represents the logical "Media Fast Forward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaLast
Represents the logical "Media Last" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaPause
Represents the logical "Media Pause" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaPlay
Represents the logical "Media Play" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaPlayPause
Represents the logical "Media Play Pause" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaRecord
Represents the logical "Media Record" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaRewind
Represents the logical "Media Rewind" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaSkip
Represents the logical "Media Skip" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaSkipBackward
Represents the logical "Media Skip Backward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaSkipForward
Represents the logical "Media Skip Forward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaStepBackward
Represents the logical "Media Step Backward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaStepForward
Represents the logical "Media Step Forward" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaStop
Represents the logical "Media Stop" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaTopMenu
Represents the logical "Media Top Menu" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaTrackNext
Represents the logical "Media Track Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### mediaTrackPrevious
Represents the logical "Media Track Previous" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### meta
Represents the logical "Meta" key on the keyboard.

This key represents the union of the keys {metaLeft, metaRight} when comparing keys. This key will never be generated directly, its main use is in defining key maps.

### metaLeft
Represents the logical "Meta Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### metaRight
Represents the logical "Meta Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### microphoneToggle
Represents the logical "Microphone Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### microphoneVolumeDown
Represents the logical "Microphone Volume Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### microphoneVolumeMute
Represents the logical "Microphone Volume Mute" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### microphoneVolumeUp
Represents the logical "Microphone Volume Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### minus
Represents the logical "Minus" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### modeChange
Represents the logical "Mode Change" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### navigateIn
Represents the logical "Navigate In" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### navigateNext
Represents the logical "Navigate Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### navigateOut
Represents the logical "Navigate Out" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### navigatePrevious
Represents the logical "Navigate Previous" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### newKey
Represents the logical "New" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### nextCandidate
Represents the logical "Next Candidate" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### nextFavoriteChannel
Represents the logical "Next Favorite Channel" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### nextUserProfile
Represents the logical "Next User Profile" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### nonConvert
Represents the logical "Non Convert" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### notification
Represents the logical "Notification" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numLock
Represents the logical "Num Lock" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numberSign
Represents the logical "Number Sign" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad0
Represents the logical "Numpad 0" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad1
Represents the logical "Numpad 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad2
Represents the logical "Numpad 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad3
Represents the logical "Numpad 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad4
Represents the logical "Numpad 4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad5
Represents the logical "Numpad 5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad6
Represents the logical "Numpad 6" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad7
Represents the logical "Numpad 7" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad8
Represents the logical "Numpad 8" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpad9
Represents the logical "Numpad 9" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadAdd
Represents the logical "Numpad Add" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadComma
Represents the logical "Numpad Comma" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadDecimal
Represents the logical "Numpad Decimal" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadDivide
Represents the logical "Numpad Divide" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadEnter
Represents the logical "Numpad Enter" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadEqual
Represents the logical "Numpad Equal" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadMultiply
Represents the logical "Numpad Multiply" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadParenLeft
Represents the logical "Numpad Paren Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadParenRight
Represents the logical "Numpad Paren Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### numpadSubtract
Represents the logical "Numpad Subtract" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### onDemand
Represents the logical "On Demand" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### open
Represents the logical "Open" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pInPDown
Represents the logical "P In P Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pInPMove
Represents the logical "P In P Move" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pInPToggle
Represents the logical "P In P Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pInPUp
Represents the logical "P In P Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pageDown
Represents the logical "Page Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pageUp
Represents the logical "Page Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pairing
Represents the logical "Pairing" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### parenthesisLeft
Represents the logical "Parenthesis Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### parenthesisRight
Represents the logical "Parenthesis Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### paste
Represents the logical "Paste" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### pause
Represents the logical "Pause" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### percent
Represents the logical "Percent" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### period
Represents the logical "Period" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### planeMask
Mask for the plane prefix portion of the key code.

This is used by platform-specific code to generate Flutter key codes.

### play
Represents the logical "Play" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### playSpeedDown
Represents the logical "Play Speed Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### playSpeedReset
Represents the logical "Play Speed Reset" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### playSpeedUp
Represents the logical "Play Speed Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### power
Represents the logical "Power" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### powerOff
Represents the logical "Power Off" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### previousCandidate
Represents the logical "Previous Candidate" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### print
Represents the logical "Print" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### printScreen
Represents the logical "Print Screen" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### process
Represents the logical "Process" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### props
Represents the logical "Props" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### question
Represents the logical "Question" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### quote
Represents the logical "Quote" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### quoteSingle
Represents the logical "Quote Single" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### randomToggle
Represents the logical "Random Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### rcLowBattery
Represents the logical "Rc Low Battery" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### recordSpeedNext
Represents the logical "Record Speed Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### redo
Represents the logical "Redo" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### resume
Represents the logical "Resume" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### rfBypass
Represents the logical "Rf Bypass" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### romaji
Represents the logical "Romaji" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### save
Represents the logical "Save" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### scanChannelsToggle
Represents the logical "Scan Channels Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### screenModeNext
Represents the logical "Screen Mode Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### scrollLock
Represents the logical "Scroll Lock" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### select
Represents the logical "Select" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### semicolon
Represents the logical "Semicolon" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### settings
Represents the logical "Settings" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### shift
Represents the logical "Shift" key on the keyboard.

This key represents the union of the keys {shiftLeft, shiftRight} when comparing keys. This key will never be generated directly, its main use is in defining key maps.

### shiftLeft
Represents the logical "Shift Left" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### shiftLevel5
Represents the logical "Shift Level 5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### shiftRight
Represents the logical "Shift Right" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### singleCandidate
Represents the logical "Single Candidate" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### slash
Represents the logical "Slash" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### sleep
Represents the logical "Sleep" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft1
Represents the logical "Soft 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft2
Represents the logical "Soft 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft3
Represents the logical "Soft 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft4
Represents the logical "Soft 4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft5
Represents the logical "Soft 5" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft6
Represents the logical "Soft 6" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft7
Represents the logical "Soft 7" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### soft8
Represents the logical "Soft 8" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### space
Represents the logical "Space" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### speechCorrectionList
Represents the logical "Speech Correction List" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### speechInputToggle
Represents the logical "Speech Input Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### spellCheck
Represents the logical "Spell Check" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### splitScreenToggle
Represents the logical "Split Screen Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### standby
Represents the logical "Standby" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### startOfPlatformPlanes
The platform plane with the lowest mask value, beyond which the keys are considered autogenerated.

This is used by platform-specific code to generate Flutter key codes.

### stbInput
Represents the logical "STB Input" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### stbPower
Represents the logical "STB Power" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### subtitle
Represents the logical "Subtitle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### superKey
Represents the logical "Super" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### suspend
Represents the logical "Suspend" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### symbol
Represents the logical "Symbol" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### symbolLock
Represents the logical "Symbol Lock" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tab
Represents the logical "Tab" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### teletext
Represents the logical "Teletext" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tilde
Represents the logical "Tilde" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tv
Represents the logical "TV" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tv3DMode
Represents the logical "TV 3 D Mode" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvAntennaCable
Represents the logical "TV Antenna Cable" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvAudioDescription
Represents the logical "TV Audio Description" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvAudioDescriptionMixDown
Represents the logical "TV Audio Description Mix Down" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvAudioDescriptionMixUp
Represents the logical "TV Audio Description Mix Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvContentsMenu
Represents the logical "TV Contents Menu" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvDataService
Represents the logical "TV Data Service" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInput
Represents the logical "TV Input" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputComponent1
Represents the logical "TV Input Component 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputComponent2
Represents the logical "TV Input Component 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputComposite1
Represents the logical "TV Input Composite 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputComposite2
Represents the logical "TV Input Composite 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputHDMI1
Represents the logical "TV Input HDMI 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputHDMI2
Represents the logical "TV Input HDMI 2" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputHDMI3
Represents the logical "TV Input HDMI 3" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputHDMI4
Represents the logical "TV Input HDMI 4" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvInputVGA1
Represents the logical "TV Input VGA 1" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvMediaContext
Represents the logical "TV Media Context" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvNetwork
Represents the logical "TV Network" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvNumberEntry
Represents the logical "TV Number Entry" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvPower
Represents the logical "TV Power" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvRadioService
Represents the logical "TV Radio Service" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvSatellite
Represents the logical "TV Satellite" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvSatelliteBS
Represents the logical "TV Satellite BS" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvSatelliteCS
Represents the logical "TV Satellite CS" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvSatelliteToggle
Represents the logical "TV Satellite Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvTerrestrialAnalog
Represents the logical "TV Terrestrial Analog" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvTerrestrialDigital
Represents the logical "TV Terrestrial Digital" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### tvTimer
Represents the logical "TV Timer" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### underscore
Represents the logical "Underscore" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### undo
Represents the logical "Undo" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### unicodePlane
The plane value for keys which have a Unicode representation.

This is used by platform-specific code to generate Flutter key codes.

### unidentified
Represents the logical "Unidentified" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### unprintablePlane
The plane value for keys defined by Chromium and does not have a Unicode representation.

This is used by platform-specific code to generate Flutter key codes.

### valueMask
Mask for the 32-bit value portion of the key code.

This is used by platform-specific code to generate Flutter key codes.

### videoModeNext
Represents the logical "Video Mode Next" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### voiceDial
Represents the logical "Voice Dial" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### wakeUp
Represents the logical "Wake Up" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### webPlane
The plane value for the private keys defined by the Web embedding.

This is used by platform-specific code to generate Flutter key codes.

### windowsPlane
The plane value for the private keys defined by the Windows embedding.

This is used by platform-specific code to generate Flutter key codes.

### wink
Represents the logical "Wink" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### zenkaku
Represents the logical "Zenkaku" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### zenkakuHankaku
Represents the logical "Zenkaku Hankaku" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### zoomIn
Represents the logical "Zoom In" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### zoomOut
Represents the logical "Zoom Out" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

### zoomToggle
Represents the logical "Zoom Toggle" key on the keyboard.

See the function [RawKeyEvent.logicalKey] for more information.

## 静态方法

### collapseSynonyms

```dart
Set<LogicalKeyboardKey> collapseSynonyms(
  Set<LogicalKeyboardKey> input,
)
```

Takes a set of keys, and returns the same set, but with any keys that have synonyms replaced.

It is used, for example, to take sets of keys with members like [controlRight] and [controlLeft] and convert that set to contain just [control], so that the question "is any control key down?" can be asked.

### expandSynonyms

```dart
Set<LogicalKeyboardKey> expandSynonyms(
  Set<LogicalKeyboardKey> input,
)
```

Returns the given set with any pseudo-keys expanded into their synonyms.

It is used, for example, to take sets of keys with members like [control] and [shift] and convert that set to contain [controlLeft], [controlRight], [shiftLeft], and [shiftRight].

### findKeyByKeyId

```dart
LogicalKeyboardKey? findKeyByKeyId(int keyId)
```

Returns the [LogicalKeyboardKey] constant that matches the given ID, or null, if not found.

### isControlCharacter

```dart
bool isControlCharacter(String label)
```

Returns true if the given label represents a Unicode control character.

Examples of control characters are characters like "U+000A LINE FEED (LF)" or "U+001B ESCAPE (ESC)".

See <https://en.wikipedia.org/wiki/Unicode_control_characters> for more information.

Used by [RawKeyEvent] subclasses to help construct IDs.

## 实例属性

### debugName
no setter
The debug string to print for this keyboard key, which will be null in release mode.

For printable keys, this is usually a more descriptive name related to [keyLabel], such as 'Key A', 'Digit 1', 'Backslash'. This might also return accented letters (such as 'Key Ù') for keys labeled as so.

For other keys, this looks up the full key name from a predefined map (the same value as [keyLabel]), such as 'F1', 'Shift Left', or 'Media Down'. If there's no key label data for a key, this returns a name that explains the ID (such as 'Key with ID 0x00100012345').

### isAutogenerated
no setter
Returns true if the [keyId] of this object is one that is auto-generated by Flutter.

Auto-generated key IDs are generated in response to platform key codes which Flutter doesn't recognize, and their IDs shouldn't be used in a persistent way.

Auto-generated IDs should be a rare occurrence: Flutter supports most keys.

Keys that generate Unicode characters (even if unknown to Flutter) will not return true for [isAutogenerated], since they will be assigned a Unicode-based code that will remain stable.

If Flutter adds support for a previously unsupported key code, the ID it reports will change, but the ID will remain stable on the platform it is produced on until Flutter adds support for recognizing it.

So, hypothetically, if Android added a new key code of 0xffff, representing a new "do what I mean" key, then the auto-generated code would be 0x1020000ffff, but once Flutter added the "doWhatIMean" key to the definitions below, the new code would be 0x0020000ffff for all platforms that had a "do what I mean" key from then on.

### keyId
A unique code representing this key.

This is an opaque code. It should not be unpacked to derive information from it, as the representation of the code could change at any time.

### keyLabel
no setter
A description representing the character produced by a [RawKeyEvent].

This value is useful for providing readable strings for keys or keyboard shortcuts. Do not use this value to compare equality of keys; compare [keyId] instead.

For printable keys, this is usually the printable character in upper case ignoring modifiers or combining keys, such as 'A', '1', or '/'. This might also return accented letters (such as 'Ù') for keys labeled as so, but not if such character is a result from preceding combining keys ('`̀' followed by key U).

For other keys, [keyLabel] looks up the full key name from a predefined map, such as 'F1', 'Shift Left', or 'Media Down'. This value is an empty string if there's no key label data for a key.

For the printable representation that takes into consideration the modifiers and combining keys, see [RawKeyEvent.character].

{@macro flutter.services.RawKeyEventData.keyLabel}

### synonyms
no setter
Returns a set of pseudo-key synonyms for the given `key`.

This allows finding the pseudo-keys that also represent a concrete `key` so that a class with a key map can match pseudo-keys as well as the actual generated keys.

Pseudo-keys returned in the set are typically used to represent keys which appear in multiple places on the keyboard, such as the [shift], [alt], [control], and [meta] keys. Pseudo-keys in the returned set won't ever be generated directly, but if a more specific key event is received, then this set can be used to find the more general pseudo-key. For example, if this is a [shiftLeft] key, this accessor will return the set `<LogicalKeyboardKey>{ shift }`.

