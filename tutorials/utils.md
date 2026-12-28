# Geode Utils

Geode provides many utility functions for common and/or complex tasks. Where possible, a Geode utility function should be used over a standard library implementation, and always over a reimplementation inside a mod.

On this page:
- [Addresser](#geodeaddresser)
- [Casting](#geodecast)
- [File utilities](#geodeutilsfile)
- [Clipboard](#geodeutilsclipboard-clipboard)
- [Game utilities](#geodeutilsgame)
- [Thread utilities](#geodeutilsthread-thread)
- [String manipulation](#geodeutilsstring)
- [ColorProvider](#colorprovider)
- [Abortion](#abortion)
- [Web requests](#geodeutilsweb)
- [Objective-C hooks](#objchook)
- [Cocos utils](#geodeutilscocos-and-related)
- [EventListenerNode](#eventlistenernode)
- [ObjWrapper](#objwrapper)
- [Miscellaneous](#miscellaneous)
- [Versioning](#versioning)
- [Other number and string manipulation](#other-number-and-string-manipulation)


---

## geode::Ref\<T\>

`geode::Ref<T>` will ensure that the referenced object **will not be cleaned up so long as the reference lives, provided no other code manually releases it.** You can think of it like an `std::shared_ptr<T>`, but for cocos-derived classes.
It increments the internal reference counter on creation, and decrements it on deletion.

---
### geode::Ref\<T\>::data() <small>→ `T*`</small>

Returns a pointer to the underlying managed object.

```cpp
geode::Ref<CCNode> myNode = //...
CCNode* managedObject = myNode.data();
```
---

### geode::Ref\<T\>::swap(T* other) <small>→ `void`</small>

Swaps the underlying managed object with the one given. The object currently being retained will have `release` called on it, and the new object to be retained will have `retain` called on it.

```cpp
Ref<CCNode> nodeOne;
CCNode* nodeTwo = //...
nodeOne.swap(nodeTwo);
```

---

### geode::Ref\<T\>::take() <small>→ `T*`</small>

Takes the underlying object from the `Ref` without releasing it, leaving the `Ref` empty, and making you responsible for releasing the object manually.

```cpp
Ref<CCNode> nodeOne;
CCNode* node = nodeOne.take();

// we must do this once we are done to prevent a memory leak.
node->release();
```

---
## geode::WeakRef\<T\>

`geode::WeakRef<T>` is similar to a `geode::Ref<T>`, except it doesn't stop the object from being destroyed. It's like an `std::weak_ptr<T>` for cocos-derived classes.

---

### geode::WeakRef\<T\>::lock() <small>→ `Ref<T>`</small>

"Locks" the referenced object, returning a `geode::Ref` to it. Prevents it from being destroyed so long as the returned `Ref` is still alive.

```cpp
WeakRef<CCNode> myNodeWeak;

if (auto myNode = myNodeWeak.lock()) {
    //myNode will persist in here.
}
```

---

### geode::WeakRef\<T\>::swap() <small>→ `void`</small>

Identical to `Ref<T>::swap()`.

---

### geode::WeakRef\<T\>::valid() <small>→ `bool`</small>

Checks whether the `WeakRef` points to a valid object (i.e. if the object pointed to is still alive)

```cpp
WeakRef<CCNode> myNode;

//later...
if (myNode.valid()) {
    // myNode is still alive
}
```

---



---

## Versioning

---

# Miscellaneous - Other