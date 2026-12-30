---
title: Notification
order: 5
---

# Notification

`class geode::Notification`

![An image showing a Geode notification](/assets/notification_example.png)

Notifications can be used to show a quick message to the user.

> :information_source: Notifications are shown one-by-one, and calling `show` on one just adds it to the queue of notifications to be shown. You shouldn't assume that just because you called `show` the notification will show right away.

---

### NotificationIcon

The enum type used to represent what icon should show alongside the given notification.

Has six possible values:
- `None`, for no icon
- `Loading`, for a loading icon
- `Success`, for a green checkmark
- `Warning`, for a warning icon
- `Error`, for a red X
- `Info`, for a blue information symbol

> :information_source: Note that you can show your own custom icons for notifications using an overload of `create` or `setIcon`.

---

### Notification::create(ZStringView text, NotificationIcon icon = None, float time = 1.8f) <small>→ `Notification*`</small>

Creates a new `Notification` with the given text, icon and length.

```cpp
auto myNotif = geode::Notification::create("my notification", NotificationIcon::Info, 3.0f);
```

---

### Notification::create(ZStringView text, CCNode* icon, float time = 1.8f) <small>→ `Notification*`</small>

Creates a new `Notification` with the given text, custom icon, and length.

```cpp
auto myNotif = geode::Notification::create("my notification", myCustomIcon, 3.0f);
```

---

### Notification::setString(ZStringView text) <small>→ `void`</small>

Sets the text for the notification.

```cpp
auto myNotif = geode::Notification::create("my notification", myCustomIcon, 3.0f);

// if you need to alter the text
myNotif->setString(newText);
```

---

### Notification::setIcon(NotificationIcon icon) <small>→ `void`</small>

Sets the icon for the notification.

```cpp
// if you need to alter it after creation
myNotif->setIcon(NotificationIcon::Warning);
```

---

### Notification::setIcon(CCNode* icon) <small>→ `void`</small>

Sets the icon for the notification.

```cpp
// if you need to alter it after creation
myNotif->setIcon(myCustomIcon);
```

---

### Notification::getIcon() <small>→ `CCNode*`</small>

Gets the icon for the notification.

```cpp
CCNode* icon = myNotif->getIcon();
```

---

### Notification::setTime(float time) <small>→ `void`</small>

Sets the time for the notification to display.

```cpp
// if you need to alter it after creation
myNotif->setTime(5.0f);
```

---

### Notification::getTime() <small>→ `float`</small>

Gets the time the notification will show for.

```cpp
float showTime = myNotif->getTime();
```

---

### Notification::isShowing() <small>→ `bool`</small>

Returns whether the given notification is currently showing.

```cpp
if (myNotif->isShowing()) {
    //...
}
```

---

### Notification::show() <small>→ `void`</small>

Appends the notification to the showing queue.

```cpp
myNotif->show();
```

---

### Notification::hide() <small>→ `void`</small>

Hides the notification if it is currently showing. Does not remove it from the showing queue if it is not currently showing.

```cpp
myNotif->hide();
```

> :information_source: You do not need to manually call this function if you specify a time length for the notification to show for, unless you want to hide it prematurely.

---

### Notification::cancel() <small>→ `void`</small>

Removes the notification from the showing queue.

```cpp
myNotif->cancel();
```

---