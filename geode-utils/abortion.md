---
title: Abortion
order: 9
---

# Abortion

`namespace geode::utils`

Provides functionality for if an illegal point has been reached in your code.

---
### utils::terminate(ZStringView reason) <small>→ `void`</small>

Causes a crash for the specified reason. Do not use unless absolutely necessary.

```cpp
geode::utils::terminate("the game has entered an unrecoverable state.");
```

---
### utils::unreachable(ZStringView reason = "") <small>→ `void`</small>

Used for when unreachable code is executed, hence indicating an illegal state has been entered. Calls `terminate` internally.

```cpp
utils::unreachable("unreachable code has been executed!");
utils::unreachable(); // default message
```

> :information_source: This is **very different** from `std::unreachable` in the C++ standard library, which invokes undefined behavior if reached. **Do not use the two interchangeably**. The result you will get is *not* the one you want.
---