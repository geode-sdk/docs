---
title: Casting
order: 2
---

# Casting

`namespace geode::cast`

Utility functions for casting between types.

> :information_source: In the functions below, you will see two template parameters in the function signatures. These represent the types to cast to and from respectively. However, you should only ever need to supply the type to cast to, since the compiler can infer the other from the argument you pass.

---

### cast::union_cast<T, F>(F const v) <small>→ `T`</small>

Reinterprets the memory of the given value as another class of the same size. You should avoid this unless necessary, and prefer `std::bit_cast`.

```cpp
// The C++ standard labels this as undefined behaviour.
float f = 3.14f;
auto bits = cast::union_cast<uint32_t>(f);
```

---

### cast::reference_cast<T, F>(F v) <small>→ `T`</small>

Reinterprets a copy of the given value `v` as a `T`. It copies `v`, treats that copy as if it were a `T` at the same address, and copies a `T` out of it, like `*reinterpret_cast<T*>(&v)`.

> :information_source: If `T` is larger than `F`, this function will read past the end of that copy. If `T` is smaller, only the first `sizeof(T)` bytes will be used.

```cpp
uint32_t value = 0x12341234;
auto firstByte = cast::reference_cast<uint8_t>(value);

// This is undefined behaviour, as uint64_t is larger in size than uint32_t.
auto wrongUsage = cast::reference_cast<uint64_t>(value);
```

---

### cast::base_cast<T, F>(F const obj) <small>→ `T`</small>

Converts a pointer to a base-class subobject into a `T` pointing to the start of the complete object. Used for getting back to the full, most derived object from a pointer to one of its bases, such as an adjusted `this` pointer from a hook on a class that inherits from multiple other classes.

```cpp
// Let's assume, for example's sake, that layer is
// a class derived from FLAlertLayer and another class.
// We want the FULL class, not the FLAlertLayer part.
void doSomething(FLAlertLayer* layer) {
    if (auto* fullObj = cast::base_cast<FullClass*>(layer)) {
        //...
    }    
}    
```

---

### cast::typeinfo_cast<After, Before>(Before ptr) <small>→ `After`</small>

Performs a safe cast down an inheritance chain, ensuring that the given argument is actually of the type being cast to, and returning `nullptr` if it is not.

```cpp
// Say you have CCNode myNode you suspect to be PlayLayer...
if (auto* playLayer = cast::typeinfo_cast<PlayLayer*>(myNode)) {
    //...
}    
```

> :information_source: This function should *always* be used instead of the built-in `dynamic_cast`. The standard library implementation of `dynamic_cast` means that it will typically incorrectly fail for classes from other mods, and from the game itself.

> :information_source: Like `dynamic_pointer_cast` in the C++ standard library, `typeinfo_pointer_cast` is provided for `std::shared_ptr`s.
---

### cast::exact_cast<T, F>(F const obj) <small>→ `T`</small>

Performs a cast with a check if the given argument is **exactly** of type `T`, returning `nullptr` if it is not. Unlike `typeinfo_cast`, this does *not* allow derived classes, and will only succeed if the types match exactly.

```cpp
if (auto* menu = cast::exact_cast<CCMenu*>(node)) {
    //...
}    
```

---