---
title: Keybinds
order: 5
---

# Keybinds

Various utilities for working with keybinds. Note that these are not in `geode::utils` or any nested namespaces.

---

### KeyboardModifier

Represents a modifier for a keybind, such as `Alt` or `Shift` being held down. It has 5 distinct options:
- `None`
- `Shift`
- `Control`
- `Alt`
- `Super` (Linux-exclusive)

Modifiers can be combined using a bitwise OR:
```cpp
KeyboardModifier mods = KeyboardModifier::Control | KeyboardModifier::Shift;
```

---

### Keybind

This is the main class for working with keybinds. It has two attributes:
- `cocos2d::enumKeyCodes key`, being the key associated with the keybind.
- `KeyboardModifier` modifier, being the keyboard modifier associated with the keybind (see above).

A keybind can be constructed with a key and modifier, which default to `cocos2d::KEY_None` and `KeyboardModifier::none` respectively.

> :information_source: Keybinds have built-in support for JSON serialization.

---

### Keybind::fromVanillaChord(int chord) <small>→ `Keybind`</small>

Converts a vanilla GD chord into a Geode keybind.

---

### Keybind::fromString(std::string_view str) <small>→ `Result<Keybind>`</small>

Parses a keybind from a string.

```cpp
auto bind = Keybind::fromString("Ctrl+Shift+A");
```

---

### Keybind::toString() <small>→ `std::string`</small>

Converts a keybind to a string representation of it.

> :information_source: On macOS, Windows and Linux, `Cmd`, `Win` and `Super` are equivalent. `Opt` is used on macOS to represent `Alt`. 

---

### Keybind::toVanillaChord() <small>→ `std::optional<int>`</small>

Converts a geode keybind into a vanilla chord, if it can be represented that way. Returns `nullopt` if the key is `KEY_None` or `Super`.

---

### Keybind::createNode() <small>→ `CCNode*`</small>

Creates a visual node representing the keybind. Inside the background, a text label is used for standard keyboard keys, and controller sprites are used for controller keys.

---

## Other classes and events
- `KeyboardInputData` describes a keyboard input, including its key, action, timestamp and modifiers.
- `KeyboardInputEvent` is the event to listen on for keyboard inputs.
- `MouseInputData` describes a mouse input.
- `MouseInputEvent` is the event to listen on for mouse button inputs.
- `MouseMoveEvent` is the event to listen on for mouse movement inputs.
- `ScrollWheelEvent` is the event to listen on for mouse scrolls.
---