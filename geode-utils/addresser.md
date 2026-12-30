---
title: Addressing
order: 2
---

# Addressing

`namespace geode::addresser`

Utility functions for retrieving function addresses.

---

### addresser::getNonVirtual\<Function\>(Function func) <small>→ `intptr_t`</small>

Returns the real address of the given non-virtual function.
```cpp
auto onNewsAddress = addresser::getNonVirtual(&MenuLayer::onNews);
```

---

### addresser::getVirtual\<Function\>(Function func) <small>→ `intptr_t`</small>
Returns the real address of the given virtual function.
```cpp
auto menuLayerInitAddress = addresser::getVirtual(&MenuLayer::init);
```

---

### addresser::getVirtualOffset\<Function\>(Function func) <small>→ `intptr_t`</small>

Retrieves the offset of the given virtual function inside the class's virtual function table.

```cpp
auto virtualOffset = addresser::getVirtualOffset(&Derived::virtualFunc);
```

---

### addresser::getThunkOffset\<Function\>(Function func) <small>→ `intptr_t`</small>

Retrieves the `this` pointer adjustment for a class member function. Useful for when a method acts on a subclass of the given object.

```cpp
auto adjustAmount = addresser::getThunkOffset(&Base::virtualMethod, object);
```

---

### Addresser::thunkAdjust\<Function, Class\>(Function func, Class self) <small>→ `Class`</small>

Adjusts a class pointer to its appropriate base for the given method.

```cpp
Derived* object = new Derived();

auto adjusted = addresser::thunkAdjust(&Base::virtualMethod, object);
```

---

### addresser::rthunkAdjust\<Function, Class\>(Function func, Class class) <small>→ `Class`</small>

Undoes the pointer adjustment performed by `thunkAdjust`.

```cpp
Derived* object = new Derived();

auto adjusted = addresser::thunkAdjust(&Base::virtualMethod, object);
auto original = addresser::rthunkAdjust(&Base::virtualMethod, adjusted);
```

---

### addresser::cachedInstance\<Class\>() <small>→ `intptr_t`</small>

Returns a cached instance of `Class`, creating one if it is not already cached. Returns `nullptr` if neither can be satisfied.

```cpp
auto instance = addresser::cachedInstance<MyClass>();
```

---