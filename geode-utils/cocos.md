---
title: Cocos
order: 12
---

# Cocos

`namespace geode::cocos`

Provides various utilities for working with cocos2d nodes, scenes, and colors.
 
---

### cocos::getChildByTagRecursive(CCNode* node, int tag) <small>→ `CCNode*`</small>

Searches the given node's children recursively for the first node with the given tag.

```cpp
// say there is a deeply nested button somewhere in this layer with the tag 7
if (auto* btn = cocos::getChildByTagRecursive(this, 7)) {
    btn->setVisible(false);
}
```
 
---

### cocos::findFirstChildRecursive\<Type\>(CCNode* gnode, FunctionRef\<bool(Type*)\> predicate) <small>→ `Type*`</small>

Searches the given node's children recursively for the first node that is a `Type` and that the predicate returns `true` for.

```cpp
auto* label = cocos::findFirstChildRecursive<CCLabelBMFont>(this, [](CCLabelBMFont* node) {
    // check text
});
```
 
---

### cocos::getChildBySpriteFrameName(CCNode* parent, char const* name, int index = 0) <small>→ `CCNode*`</small>

Searches the children of `parent` for nodes that are displaying the sprite frame with the given name, and returns the match at the given index.

```cpp
auto* backBtn = cocos::getChildBySpriteFrameName(menu, "GJ_backBtn_001.png");
auto* lastMatch = cocos::getChildBySpriteFrameName(menu, "GJ_backBtn_001.png", -1);
```

> :information_source: `index` is the position among the **matching** children, not all of them. A negative index counts from the end of the matching children.
 
---

### cocos::getChildBySpriteName(CCNode* parent, char const* name, int index = 0) <small>→ `CCNode*`</small>

Like `getChildBySpriteFrameName`, but checks nodes using the texture with the given file name instead of a sprite frame.

```cpp
auto* spr = cocos::getChildBySpriteName(this, "my-sprite.png"_spr);
```
 
---

### cocos::nodeOrDefault\<T, Args...\>(T* node, Args... args) <small>→ `T*`</small>

Returns the given node if it isn't `nullptr`, or creates a new one using the given arguments.

```cpp
auto* label = cocos::nodeOrDefault(existingLabel, "Hello!", "bigFont.fnt");
```

> :information_source: Don't forget to null-check the result, as `T::create` can still fail.
 
---

### cocos::isSpriteFrameName(CCNode* node, char const* name) <small>→ `bool`</small>

Returns whether the given node is displaying the sprite frame with the given name.

```cpp
if (cocos::isSpriteFrameName(btn, "GJ_backBtn_001.png")) {
    //...
}
```
 
---

### cocos::isSpriteName(CCNode* node, char const* name) <small>→ `bool`</small>

Like `isSpriteFrameName`, but checks whether the node is using the texture with the given file name instead of a sprite frame.

```cpp
if (cocos::isSpriteName(btn, "my-sprite.png"_spr)) {
    //...
}
```
 
---

### cocos::nodeIsVisible(CCNode* node) <small>→ `bool`</small>

Returns whether the given node is visible by recursively checking parent visibility.

```cpp
if (cocos::nodeIsVisible(myLabel)) {
    //...
}
```

> :information_source: This only checks the visibility attribute of each node, meaning visible nodes that are obstructed or off-screen will still return `true`.
 
---

### cocos::calculateNodeCoverage(std::span\<CCNode*\> nodes) <small>→ `CCRect`</small>

Returns a rectangle that fits all of the given nodes, based on their position, anchor point, and scaled content size.

```cpp
std::array<CCNode*, 2> nodes {firstLabel, secondLabel};
auto coverage = cocos::calculateNodeCoverage(nodes);
 
auto width = coverage.size.width - coverage.origin.x;
auto height = coverage.size.height - coverage.origin.y;
```

---

### cocos::calculateNodeCoverage(CCArray* nodes) <small>→ `CCRect`</small>

Like the previous overload, except it takes a `CCArray` of `CCNode`s.

```cpp
auto coverage = cocos::calculateNodeCoverage(myNodeArray);
```
 
---

### cocos::calculateChildCoverage(CCNode* parent) <small>→ `CCRect`</small>

Returns a rectangle that fits all of the direct children of the given node, calculated the same way as `calculateNodeCoverage`.

```cpp
auto coverage = cocos::calculateChildCoverage(menu);
 
menu->setContentSize({
    coverage.size.width - coverage.origin.x,
    coverage.size.height - coverage.origin.y
});
```
 
---

### cocos::limitNodeSize(CCNode* node, CCSize const& size, float def, float min) <small>→ `void`</small>

Rescales the given node so that it fits inside the given size, keeping its aspect ratio.

```cpp
// for example's sake only. Use geode::Label instead.
auto* label = CCLabelBMFont::create("This is a rather long title", "bigFont.fnt");
cocos::limitNodeSize(label, {120.f, 30.f}, 0.8f, 0.3f);
```

> :warning: `min` must not be greater than `def`.
 
---

### cocos::limitNodeWidth(CCNode* node, float width, float def, float min) <small>→ `void`</small>

Like `limitNodeSize`, except it only accounts for the node's width.

```cpp
cocos::limitNodeWidth(label, 120.f, 0.8f, 0.3f);
```
 
---

### cocos::limitNodeHeight(CCNode* node, float height, float def, float min) <small>→ `void`</small>

Like `limitNodeSize`, except it only accounts for the node's height.

```cpp
cocos::limitNodeHeight(icon, 25.f, 1.f, 0.5f);
```
 
---

### cocos::getLabelSize(std::string_view text, char const* font, int kerning = 0) <small>→ `CCSize`</small>

Returns the size that a label showing the given UTF-8 text in the given font would have, without creating one.

```cpp
auto size = cocos::getLabelSize("Hello there!", "bigFont.fnt");
log::info("the label would be {} wide", size.width);
```
 
---

### cocos::getLabelSize(std::u16string_view text, char const* font, int kerning = 0) <small>→ `CCSize`</small>

Like the previous overload, except it takes a UTF-16 string.

```cpp
auto size = cocos::getLabelSize(u"Hello there!", "bigFont.fnt");
```
 
---

### cocos::switchToScene(CCLayer* layer, bool replace = false) <small>→ `CCScene*`</small>

Creates a scene from the given layer and switches to it using the default fade transition. Returns the scene that was created.

```cpp
// show the layer on top of the current scene
cocos::switchToScene(MyLayer::create());
 
// show the layer in place of the current scene
cocos::switchToScene(MyLayer::create(), true);
```

> :information_source: If `replace` is `false`, the current scene is kept underneath the new one, so it can be returned to with `CCDirector::popScene`.
 
---

### cocos::switchToScene(CCScene* scene, bool replace = false) <small>→ `CCScene*`</small>

Like the previous overload, except it switches to a scene you have already made.

```cpp
auto* scene = CCScene::create();
scene->addChild(MyLayer::create());
 
cocos::switchToScene(scene);
```
 
---

### cocos::reloadTextures(CreateSceneFunc returnTo = nullptr) <small>→ `void`</small>

Reloads the game's textures, showing the loading screen as it does. Once loading finishes, the game switches to the scene returned by `returnTo`, rather than going to the main menu.

```cpp
cocos::reloadTextures([]() -> CCScene* {
    auto scene = CCScene::create();
    scene->addChild(MyLayer::create());
    return scene;
});
```

---

### cocos::reloadTextures(geode::Function<CCLayer*()> returnTo) <small>→ `void`</small>

Like the previous overload, except your function returns a layer, which will be put in a new scene for you.

```cpp
cocos::reloadTextures([]() -> CCLayer* {
    return MyLayer::create();
});
```
 
---

### cocos::fileExistsInSearchPaths(char const* filename) <small>→ `bool`</small>

Returns whether the given file can be found in the search paths of `CCFileUtils`.

```cpp
if (cocos::fileExistsInSearchPaths("mySprite.png"_spr)) {
    return CCSprite::create("mySprite.png"_spr);
}
return CCSprite::create("fallback.png");
```
 
---

### cocos::fullPathForFilename(ZStringView filename, bool skipSuffix = false) <small>→ `asp::fs::Path`</small>

Resolves the given file name to a full path using the game's search paths.

```cpp
auto path = cocos::fullPathForFilename("my-file.txt"_spr);
auto contents = file::readString(path);
```

> :information_source: You should use this instead of `CCFileUtils::fullPathForFilename`.
 
---

### cocos::getObjectName(CCObject const* obj) <small>→ `std::string_view`</small>

Returns the demangled name of the given object's RTTI class name, or an empty string if it could not be demangled.

```cpp
log::info("this node is a {}", cocos::getObjectName(node));
```
 
---

## Working with colors

Alongside the functions for working with nodes, Geode provides helpers for adjusting, converting, and parsing colors.
 
---

### cocos::ccDrawColor4B(ccColor4B const& color) <small>→ `void`</small>

Calls `cocos2d::ccDrawColor4B` with the channels of the given `ccColor4B`.

```cpp
void draw() override {
    cocos::ccDrawColor4B({255, 0, 0, 255});
    ccDrawLine({0, 0}, {100, 100});
}
```

---

### cocos::invert4B(ccColor4B const& color) <small>→ `ccColor4B`</small>

Returns the given color with its RGB values inverted. Does not modify the alpha.

```cpp
auto inverted = cocos::invert4B(ccColor4B {255, 128, 0, 200}); // {0, 127, 255, 200}
```
 
---

### cocos::invert3B(ccColor3B const& color) <small>→ `ccColor3B`</small>

Returns the given color with its RGB values inverted.

```cpp
auto inverted = cocos::invert3B(ccColor3B {255, 128, 0}); // {0, 127, 255}
```
 
---

### cocos::lighten3B(ccColor3B const& color, int amount) <small>→ `ccColor3B`</small>

Returns the given color with `amount` added to each of its RGB values.

```cpp
auto lighter = cocos::lighten3B(ccColor3B {100, 150, 250}, 20); // {120, 170, 255}
```
 
---

### cocos::darken3B(ccColor3B const& color, int amount) <small>→ `ccColor3B`</small>

Returns the given color with `amount` taken away from each of its RGB values.

```cpp
auto darker = cocos::darken3B(ccColor3B {10, 100, 200}, 30); // {0, 70, 170}
```

> :information_source: This function has the same effect as calling `lighten3B` with a negative amount.
 
---

### cocos::to3B(ccColor4B const& color) <small>→ `ccColor3B`</small>

Converts the given `ccColor4B` into a `ccColor3B`.

```cpp
ccColor4B color {255, 170, 0, 50};
 
sprite->setColor(cocos::to3B(color));
sprite->setOpacity(color.a);
```
 
---

### cocos::to4B(ccColor3B const& color, GLubyte alpha = 255) <small>→ `ccColor4B`</small>

Converts the given `ccColor3B` into a `ccColor4B`, using the given alpha, which defaults to fully opaque.

```cpp
auto opaque = cocos::to4B(ccColor3B {255, 170, 0}); // {255, 170, 0, 255}
auto translucent = cocos::to4B(ccColor3B {255, 170, 0}, 128); // {255, 170, 0, 128}
```
 
---

### cocos::to4F(ccColor4B const& color) <small>→ `ccColor4F`</small>

Converts the given `ccColor4B` into a `ccColor4F`.

```cpp
auto floatColor = cocos::to4F(ccColor4B {255, 0, 51, 255}); // {1.0, 0.0, 0.2, 1.0}
```
 
---

### cocos::cc3bFromHexString(std::string_view hexValue, bool permissive = false) <small>→ `Result<ccColor3B>`</small>

Attempts to parse a color from the given hexadecimal string, which may start with a `#`. Not case-sensitive.

```cpp
auto res = cocos::cc3bFromHexString("#FFAA00");
 
if (res.isErr()) {
    log::warn("invalid color: {}", res.unwrapErr());
    return;
}
 
auto color = res.unwrap(); // {255, 170, 0}
```

> :information_source: The `permissive` flag is useful for text inputs where the user may still be typing. When it is set, a single digit such as `f`, or two digits such as `80`, are accepted as a shade of gray, and an empty string is treated as white.
 
---

### cocos::cc4bFromHexString(std::string_view hexValue, bool requireAlpha = false, bool permissive = false) <small>→ `Result<ccColor4B>`</small>

Attempts to parse a color with alpha from the given hexadecimal string, which may start with a `#`.
```cpp
auto a = cocos::cc4bFromHexString("#FFAA0080"); // {255, 170, 0, 128}
auto b = cocos::cc4bFromHexString("FFAA00"); // {255, 170, 0, 255}
auto c = cocos::cc4bFromHexString("FFAA00", true); // fails since no alpha was given
```

---

### cocos::cc3bToHexString(ccColor3B const& color) <small>→ `std::string`</small>

Converts the given color into a hexadecimal string in the format `RRGGBB`.

```cpp
auto hex = cocos::cc3bToHexString(ccColor3B {255, 170, 0}); // "FFAA00"
```
 
---

### cocos::cc4bToHexString(ccColor4B const& color) <small>→ `std::string`</small>

Converts the given color into a hexadecimal string in the format `RRGGBBAA`.

```cpp
auto hex = cocos::cc4bToHexString(ccColor4B {255, 170, 0, 128}); // "FFAA0080"
```
 
---

## Other utilities

The remaining functions cover reading and setting the mouse position, wrapping data in a node, and fixing touch priorities.
 
---

### cocos::getMousePos() <small>→ `CCPoint`</small>

Returns the position of the mouse in cocos coordinates.

```cpp
auto mousePos = cocos::getMousePos();
auto localPos = node->convertToNodeSpace(mousePos);
 
CCRect bounds {0.f, 0.f, node->getContentWidth(), node->getContentHeight()};
 
if (bounds.containsPoint(localPos)) {
    // the mouse is over the node
}
```

> :information_source: On Android, this returns the position of the last scroll, and on iOS, it always returns the top-left position.
 
---

### cocos::setMousePos(CCPoint const& pos) <small>→ `void`</small>

Sets the position of the mouse.

```cpp
auto winSize = CCDirector::get()->getWinSize();
cocos::setMousePos({winSize.width / 2, winSize.height / 2});
```

> :information_source: On Android, this sets the position that `getMousePos` returns. On iOS, it does nothing.
 
---

### cocos::makeObjWrapper\<T\>(T&& value) <small>→ `ObjWrapper<T>*`</small>

Creates an `ObjWrapper` from the given value.

```cpp
// for some button btn
btn->setUserObject(cocos::makeObjWrapper(5));
```

---

### cocos::handleTouchPriority(CCNode* node, bool force = false) <small>→ `void`</small>

Recursively sets the touch priority of everything inside the given node, based on the node's own priority.

```cpp
cocos::handleTouchPriority(this);
```

> :warning: This is not recommended for general use, but can sometimes quickly fix problems with touch handlers.
 
---

### cocos::handleTouchPriorityWith(CCNode* node, int priority, bool force = false) <small>→ `void`</small>

Like `handleTouchPriority`, except that you give the priority yourself, and it is applied immediately.

```cpp
cocos::handleTouchPriorityWith(this, -130);
```
 
---