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

### addresser::getThunkOffset(Function func, Class self) <small>→ `intptr_t`</small>

Retrieves the `this` pointer adjustment for a class member function. Useful for when a method acts on a subclass of the given object.

```cpp
Derived* object = new Derived();

auto adjusted = geode::addresser::thunkAdjust(&Base::virtualMethod, object);
```

---

### addresser::rthunkAdjust() <small>→ `intptr_t`</small>

Undoes the pointer adjustment performed by `thunkAdjust`.

```cpp
Derived* object = new Derived();

auto adjusted = geode::addresser::thunkAdjust(&Base::virtualMethod, object);
auto original = geode::addresser::rthunkAdjust(&Base::virtualMethod, adjusted);
```

---

### addresser::cachedInstance\<Class\>() <small>→ `intptr_t`</small>

Returns a cached instance of `Class`, creating one if it is not already cached.

```cpp
auto instance = geode::addresser::cachedInstance<MyClass>();
```

---