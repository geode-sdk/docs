---
title: ColorProvider
order: 8
---

# ColorProvider

`class geode::ColorProvider`

The `ColorProvider` is a shared collection of named colors. It lets texture packs and themes change colors that a mod would otherwise hardcode. Other mods, and GD itself, usually hardcode UI colors. Registering them here allows texture packs to override them without requiring any special logic to do so.

Most of the functions shown below also have equivalents for working with `ccColor3B` objects.

> :information_source: Like `_spr`, `_cc3b` and `_cc4b` can be used to add your mod's identifier to your own registered colors' IDs. This is highly recommended.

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
ColorProvider::get()->define("my-color"_cc4b, ccColor4B {255, 170, 0, 50});
```

> :information_source: There is an overload of this function that accepts `ccColor3B` and assumes an alpha of 255.
---
### ColorProvider::color(std::string_view id) <small>→ `ccColor4B`</small>

Returns the stored color associated with `id`, if present.

```cpp
auto color = ColorProvider::get()->color("my-color"_cc4b);
```

---

### ColorProvider::override(std::string id, ccColor4B const& color) <small>→ `ccColor4B`</small>

Overrides the color associated with `id`, which can be restored later using `reset`.

```cpp
ColorProvider::get()->override("my-color"_cc4b, ccColor4B {255, 170, 0, 150});
```

---

### ColorProvider::reset(std::string id) <small>→ `ccColor4B`</small>

Removes the override present for the color associated with `id`, restoring the original.

```cpp
ColorProvider::get()->reset("my-awesome-color"_cc4b);
```

---