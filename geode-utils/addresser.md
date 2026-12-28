---
title: Addressing
order: 1
---

# Addressing

`namespace geode::addresser`

Utility functions for retrieving function addresses.

---

### addresser::getNonVirtual(Function func) <small>→ `intptr_t`</small>

Returns the real address of the given non-virtual function.
```cpp
auto onNewsAddress = addresser::getNonVirtual(&MenuLayer::onNews);
```

---

### addresser::getVirtual(Function func) <small>→ `intptr_t`</small>
Returns the real address of the given virtual function.
```cpp
auto menuLayerInitAddress = addresser::getVirtual(&MenuLayer::init);
```

---