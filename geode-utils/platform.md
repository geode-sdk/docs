---
title: Platform
order: 5
---

# Platform
`namespace geode::utils::platform`

Utilities for retrieving information about the current platform the game is running on.

---
### PlatformDetails

This struct contains details about the current platform:
- `uint32_t majorVersion` - the `major` release version of the OS
- `uint32_t minorVersion` - the `minor` release version of the OS
- `uint32_t buildNumber` - the build number of the OS
- `uint32_t arch` - the architecture of the current platform
- `std::optional<std::string> wineVersion` - The version of Wine being used, if running on linux.
---

### platform::isWine() <small>→ `bool`</small>

Returns whether the current game instance is running under Wine. Only applicable to Linux machines.

---

### platform::getDetails() <small>→ `PlatformDetails`</small>

Returns information about the current platform.

---

### platform::getString() <small>→ `std::string`</small>

Returns a brief, readable description of the current platform.

---