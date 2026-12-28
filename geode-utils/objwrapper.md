---
title: ObjWrapper
order: 14
---

# ObjWrapper

`class geode::ObjWrapper`

A class that wraps a GD object. It allows you to tie data to an object that you would otherwise have to create an entire derived class for yourself.

---

### ObjWrapper\<T\>::create(T const& value) <small>→ `ObjWrapper*`</small>
Also takes `T&& value`.

Creates an `ObjWrapper` from the given value and autoreleases it.

```cpp
// for some button btn
btn->setUserObject(ObjWrapper<int>::create(5));
```
---

### ObjWrapper\<T\>::GetValue() <small>→ `T&`</small>

Returns a reference to the stored value.

```cpp
auto& val = myWrapper->getValue();
```
---

### ObjWrapper\<T\>::SetValue(T&& value) <small>→ `void`</small>

Overwrites the stored value.

```cpp
myWrapper->setValue(5);
```
---