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

> :warning: `utils::unreachable` has been superseded by `std::unreachable` in C++23, which should be used instead.

---