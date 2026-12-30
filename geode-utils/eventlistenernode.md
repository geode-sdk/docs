---
title: EventListenerNode
order: 13
---

# EventListenerNode

`class geode::EventListenerNode`

An `EventListenerNode` allows you to essentially tie the lifetime of an event listener to the lifetime of a `CCNode`. It's a class derived from a `CCNode` that stores an event's `ListenerHandle` internally.

---

### EventListenerNode::create(ListenerHandle&& handle) <small>→ `EventListenerNode*`</small>

Creates an `EventListenerNode` with the given `ListenerHandle`, and autoreleases it.

```cpp
auto* node = EventListenerNode::create(
    MyEvent.listen([](/* event args */) {
        //...
    })
);
```

---

### EventListenerNode::create(Event event, Callback&& callback, int priority) <small>→ `EventListenerNode*`</small>

Like the previous overload, except it takes the given event and calls `.listen()` on it for you, and allows you to place a priority on your callback.

```cpp
auto* node = EventListenerNode::create(myEvent, 
    [](/* event args */) {
        //...
    }, 1
);
```

---