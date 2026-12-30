---
title: Thread
order: 6
---

# Thread

`namespace geode::utils::thread`

Provides functions for interacting with the game's own worker threads.

---

### thread::getName() <small>→ `ZStringView`</small>

Returns the current worker thread's assigned name.

```cpp
log::info("running on thread {}", thread::getName());
```

---

### thread::getDefaultName() <small>→ `std::string`</small>

Returns the default name assigned to the current worker thread.

```cpp
log::info("running on thread with default name {}", thread::getDefaultName());
```
---

### thread::setName(std::string name) <small>→ `void`</small>

Sets the name of the current worker thread.

```cpp
thread::setName("my thread");
```


---