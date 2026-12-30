---
title: Clipboard
order: 4
---

# Clipboard

`namespace geode::utils::clipboard`

Provides functions for using the system clipboard.

---

### clipboard::read() <small>→ `std::string`</small>

Reads data from the system clipboard.

```cpp
auto data = clipboard::read();
```

---

### clipboard::write(ZStringView data) <small>→ `bool`</small>

Attempts to write data to the system clipboard, returning a `bool` indicating its success.

```cpp
bool success = clipboard::write("my clipboard data");
```

---