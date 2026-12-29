---
title: Objective-C Hooks
order: 11
---

# Objective-C Hooks

`class geode::ObjcHook`

`ObjcHook` is a class used to place hooks on Objective-C functions. They are only necessary on Apple-based operating systems, where some of the root application logic is written in Objective-C. Windows and Android will both error with "Wrong platform" when you attempt to use this.

> :information_source: Most developers will never need to use these systems. If you think you might, double check, and make sure that this really is the best way to accomplish your goal.

Hooks take a similar form to [manual hooks](/tutorials/manualhooks), where you write an explicit detour elsewhere in your codebase.

---
### ObjcHook::create(char const* className, char const* selectorName, Func function, HookMetadata metadata = HookMetadata()) <small>→ `Result<std::shared_ptr<Hook>>`</small>

Creates a new hook on the given Objective-C function, as shown in the example below.

### Example
```cpp
#ifdef GEODE_IS_MACOS
#include <Geode/utils/ObjcHook.hpp>
#include <objc/message.hpp>

void gameDidSaveHook(id self, SEL sel) {
    // your hook code...
    
    // here, we'll call the original by dispatching the message again.
    reinterpret_cast<void(*)(id, SEL)>(objc_msgSend)(self, sel);
}

$execute {
    if (auto hook = ObjcHook::create("AppController", "gameDidSave", &gameDidSaveHook)) {
        (void)Mod::get()->claimHook(hook.unwrap());
    }
}

#endif
```

---
### Other functions in geode::hook

---

### hook::addObjcMethod(char const* className, char const* selectorName, void* imp) <small>→ `Result<>`</small>

Adds a new Objective-C method to the given class under the selector name.

---

### hook::getObjcMethodImp(char const* className, char const* selectorName) <small>→ `Result<void*>`</small>

Retrieves the Objective-C method implementation for the given class's method name.

---

### hook::replaceObjcMethod(char const* className, char const* selectorName, void* imp) <small>→ `Result<>`</small>

Replaces the given Objective-C method with `imp`.

---