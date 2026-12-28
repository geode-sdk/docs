---
title: Permission
order: 8
---

# Permission

`namespace geode::utils::permission`

These revolve around requesting OS permissions to perform specific actions.

Right now, Geode only provides APIs to check and request three permissions, being:
- Read all files, allowing access to files on the device that aren't owned by Geode or needed for it to run (`ReadAllFiles`)
- Record audio through the microphone (`RecordAudio`)
- Access the local network (`AccessLocalNetwork`)

> :information_source: `AccessLocalNetwork` represents the "Access nearby devices" permission on Android 16+.

---

### permission::getPermissionStatus(Permission permission) <small>→ `bool`</small>

Checks if the given permission has been granted to Geode.

```cpp
bool canReadAllFiles = permission::getPermissionStatus(Permission::ReadAllFiles);
```
---

### permission::requestPermission(Permission permission, geode::Function<void(bool)> callback) <small>→ `void`</small>

Prompts for the given permission to be granted, taking a callback function to run once the prompt has finished. This callback takes a `bool`, indicating whether the permission was granted.

```cpp
permission::requestPermission(Permission::ReadAllFiles, [](bool granted) -> void {
    if (granted)
        log::info("ReadAllFiles was granted!");
});
```

> :information_source: On Windows and macOS, all of these permissions will always be true unless they have been specifically restricted. On Android, they must always be granted manually by the user, and on iOS, only `RecordAudio` can be granted.

```cpp
auto status = permission::getPermissionStatus(Permission::ReadAllFiles);
permission::requestPermission(Permission::ReadAllFiles);
```

---