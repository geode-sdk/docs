---
title: Game
order: 5
---

# Game

`namespace geode::utils::game`

Provides functions for interacting with the game instance itself, such as exiting.

---

### game::exit(bool saveData) <small>→ `void`</small>

Exits the game, with the option to save data.

```cpp
game::exit(true);
```

---

### game::restart(bool saveData, bool safeMode = false) <small>→ `void`</small>

Restarts the game, with the option to save data from this session, and the option to restart in safe mode.

```cpp
game::restart(true);
game::restart(false, true); // no data saved, and rebooting to safe mode.
```

---