---
title: Platform
order: 5
---

# Platform
`namespace geode::utils::platform`

Utilities for retrieving information about the current platform the game is running on.

---
## PlatformDetails

This struct contains different information depending on the operating system used.

### Windows
- `uint32_t majorVersion` - The major version number of Windows.
- `uint32_t minorVersion` - the minor version number of Windows.
- `uint32_t buildNumber` - the Windows OS build number.
- `uint32_t arch` - The processor architecture.
- `std::optional<std::string> wineVersion` - The version of Wine being used. Only relevant if the Windows version of GD is running on Linux under Wine.

### Android
- `std::string releaseVersion` - The Android OS release version, as a string.
- `std::string arch` - The architecture of the running process.
- `std::string hostArch` - The architecture of the host device.
- `uint32_t pageSize` - Memory page size, in bytes.
- `uint32_t sdkVersion` - Android SDK/API level of the operating system.

### macOS
- `uint32_t majorVersion` - The major version of macOS.
- `uint32_t minorVersion` - The minor version of macOS.
- `uint32_t patchVersion` - Patch version number.
- `std::string arch` - The architecture of the running process.
- `bool rosetta` - Whether the process is running through Apple's Rosetta translation layer.

### iOS
- `uint32_t majorVersion` - The major version of iOS.
- `uint32_t minorVersion` - The minor version of iOS.
- `uint32_t patchVersion` - Patch version number.
- `std::string arch` - The architecture of the running process.
- `std::string launchMethod` - The method used to launch or inject Geode into the game.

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