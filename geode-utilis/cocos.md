---
title: Cocos
order: 12
---

# Cocos

`namespace geode::utils::cocos`

Geode provides many utility functions for interfacing with cocos nodes. These are mostly very self-explanatory, so only brief descriptions have been provided.
- `getChildByTagRecursive(CCNode* node, int tag) -> CCNode*` recursively searches the given node for the first child with the given tag.
- `findFirstChildRecursive<Type>(CCNode* gnode, FunctionRef<bool(Type*)> predicate) -> Type*` recursively searches the given node for the first child matching a criteria. These criteria are checked through the given predicate.
- `getChildBySpriteFrameName(CCNode* parent, char const* name, int index = 0) -> CCNode*` finds the first child with the given sprite frame name after the given index.
- `getChildBySpriteName(CCNode* parent, char const* name, int index = 0) -> CCNode*` finds the first child with the given sprite name after the given index.
- `nodeOrDefault<T, Args...>(T* node, Args... args) -> T*` returns the given node if it exists, or constructs a new one of the same type using the given arguments.
- `isSpriteFrameName(CCNode* node, char const* name) -> bool` returns whether the given node is using the sprite frame name. Also checks the nested button sprite for buttons.
- `isSpriteName(CCNode* node, char const* name) -> bool` returns whether the given node is using the given sprite name. Also checks the nested button sprite for buttons.
- `nodeIsVisible(CCNode* node) -> bool` determines if the given node is currently visible by recursively checking the visibility of its parent node.
- `calculateNodeCoverage(std::span<CCNode*> nodes) -> CCRect` returns a rectangle fitting all the given nodes, based on their content size. The origin will be <= 0 and the size will be >= 0. Also has an overload that takes a CCArray*.
- `calculateChildCoverage(CCNode* parent) -> CCRect` returns a rectangle fitting all the given parent's children, based on their content size.
- `limitNodeSize(CCNode* node, CCSize const& size, float def, float min) -> void` rescales the given node to fit inside the given size. The default and minimum values limit the scale.
- `limitNodeWidth(CCNode* node, float width, float def, float min) -> void` rescales the given node to fit inside the given width. The default and minimum values limit the scale.
- `limitNodeHeight(CCNode* node, float height, float def, float min) -> void` rescales the given node to fit inside the given height. The default and minimum values limit the scale.
- `switchToScene(CCLayer* layer, bool replace = false) -> CCScene*` creates a scene from the given layer and switches to it with the default fade transition. Returns the created scene, not the transition. Also has an overload that takes an existing `CCScene*`, which returns the scene it was given.
- `reloadTextures(CreateSceneFunc returnTo = nullptr) -> void` reloads the game's textures, and switches to the scene returned by the given function once the loading screen finishes. Leave as nullptr to return to MenuLayer. Also has an overload that takes a CreateLayerFunc.
- `fileExistsInSearchPaths(char const* filename) -> bool` returns whether the given file exists in the `CCFileUtils` search paths.
- `ccDrawColor4B(ccColor4B const& color) -> void` calls `cocos2d::ccDrawColor4B` directly with the given `ccColor4B`, instead of separate channels.
- `invert4B(ccColor4B const& color) -> ccColor4B` inverts the RGB values of the given color. The alpha is unchanged.
- `invert3B(ccColor3B const& color) -> ccColor3B` inverts the RGB values of the given color.
- `lighten3B(ccColor3B const& color, int amount) -> ccColor3B` lightens the RGB values of the given color by the given amount, clamped to 0-255.
- `darken3B(ccColor3B const& color, int amount) -> ccColor3B` darkens the RGB values of the given color by the given amount, clamped to 0-255.
- `to3B(ccColor4B const& color) -> ccColor3B` converts the given `ccColor4B` into a `ccColor3B`, dropping the alpha.
- `to4B(ccColor3B const& color, GLubyte alpha = 255) -> ccColor4B` converts the given ccColor3B into a `ccColor4B` with the given alpha.
- `to4F(ccColor4B const& color) -> ccColor4F` converts the given `ccColor4B` into a `ccColor4F`, scaling each channel to the 0-1 range.
- `cc3bFromHexString(std::string_view hexValue, bool permissive = false) -> Result<ccColor3B>` parses a color from a hex string, which may have a leading #. If permissive, short strings like "f" are accepted as white, and an empty string is white.
- `cc4bFromHexString(std::string_view hexValue, bool requireAlpha = false, bool permissive = false) -> Result<ccColor4B>` parses a color with alpha from a hex string, which may have a leading #. If alpha isn't required, it defaults to 255. Permissive works as in `cc3bFromHexString`.
- `getMousePos() -> CCPoint` returns the mouse position in cocos coordinates, with the bottom-left at (0, 0) and the top-right at the window size. On Android it returns the position of the most recent scroll, and on iOS it always returns the top-left.
