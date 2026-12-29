---
title: ColorProvider
order: 8
---

# ColorProvider

`class geode::ColorProvider`

The `ColorProvider` is a shared collection of named colors. It lets texture packs and themes change colors that a mod would otherwise hardcode. Other mods, and GD itself, usually hardcode UI colors. Registering them here allows texture packs to override them without requiring any special logic to do so.

All of the functions shown below also have equivalents for working with `ccColor3B` objects, assuming an alpha of 255, unless stated otherwise.

> :information_source: Suffixing string literals with `_cc3b` and `_cc4b` for `ccColor3B` and `ccColor4B` respectively can be used to quickly retrieve colors you have created in your mod, for example `auto myColor = "my-color"_cc4b`. These will only work if you've prefixed your color identifiers with `_spr` when creating them. Similarly, `_cc3b_gd` and `_cc4b_gd` look IDs up directly without expanding sprite names.

---

### ColorProvider::get() <small>→ `ColorProvider*`</small>

Returns the `ColorProvider` shared instance.

```cpp
auto* provider = ColorProvider::get();
```

---

### ColorProvider::define(std::string id, ccColor4B const& color) <small>→ `ccColor4B`</small>

Registers the given color under the given ID. If a color under the given ID already exists, it does nothing.

```cpp
ColorProvider::get()->define("my-color"_spr, ccColor4B {255, 170, 0, 50});
```

---
### ColorProvider::color(std::string_view id) <small>→ `ccColor4B`</small>

Returns the stored color associated with `id`, if present.

```cpp
auto color = ColorProvider::get()->color("my-color");
```

> :information_source: This function does not have an overload for `ccColor3b`. Instead, you should use `ColorProvider::color3b`.

---

### ColorProvider::override(std::string id, ccColor4B const& color) <small>→ `ccColor4B`</small>

Overrides the color associated with `id`, which can be restored later using `reset`.

```cpp
ColorProvider::get()->override("my-color", ccColor4B {255, 170, 0, 150});
```

---

### ColorProvider::reset(std::string id) <small>→ `ccColor4B`</small>

Removes the override present for the color associated with `id`, restoring the original.

```cpp
ColorProvider::get()->reset("my-awesome-color");
```

> :information_source: This function has no equivalent for `ccColor3B`.

---

### Events
- `ColorProvidingEvent` is broadcast when a color is provided.
- `ThemeIDProvidingEvent`
- `NodeProvidingEvent` is used by themes to provide custom nodes.
---