---
title: String
order: 7
---

# String

`namespace geode::utils::string`

> :information_source: Some of these functions have variants suffixed with `IP`, being short for **in-place**. Modifications to the string will be done directly on the string supplied rather than returning a separate one with the modification applied, and hence, the function will take the relevant parameter as a reference.

---
### string::wideToUtf8(std::wstring_view str) <small>→ `std::string`</small>

Converts the given wide string to a standard utf-8 string.

```cpp
std::wstring myWideStr = //...
std::string converted = string::wideToUtf8(myWideStr);
```

---
### string::utf8ToWide(std::string_view str) <small>→ `std::wstring`</small>

Converts the given utf-8 string to a wide string.

```cpp
std::string myWideStr = //...
std::wstring converted = string::utf8ToWide(myWideStr);
```

---
### string::toLower(std::string str) <small>→ `std::string`</small>

Converts the given utf-8 string to lower case.

```cpp
std::string myStr = "ABCDEFG";
auto lowered = string::toLower(myStr); // abcdefg
```

---
### string::toUpper(std::string str) <small>→ `std::string`</small>

Converts the given utf-8 string to upper case.

```cpp
std::string myStr = "abcdefg";
auto lowered = string::toUpper(myStr); // ABCDEFG
```

---
### string::replace(std::string str, std::string_view orig, std::string_view repl) <small>→ `std::string`</small>

Replaces all occurrences of `orig` in `str` with `repl`.

```cpp
auto replaced = string::replace("a-b-c", "-", "+");
```

> :information_source: Note that `orig` is case-sensitive, and an empty `repl` will delete all occurrences of `orig` in `str`.
---

### string::split(std::string_view str, std::string_view split) <small>→ `std::vector<std::string>`</small>

Splits the given string at each occurence of `split`, returning the split parts.

```cpp
auto parts = string::split("abcd:efg", ":");

for (auto part: parts) {
    //...
}
```
---

### string::join(std::span<std::string const> strs, std::string_view separator) <small>→ `std::string`</small>

Joins the given container of strings together into a single string, separating each one with the given separator.

```cpp
std::array<std::string, 3> strs {"hi", "there,", "user!"};
auto joined = string::join(strs, " "); // hi there, user!
```

---

### string::contains(std::string_view str, std::string_view subs) <small>→ `bool`</small>

Checks if the given string `subs` is present anywhere in `str`.

```cpp
std::string myStr = "hi there!";

if (string::contains(myStr, "here")) {
    //...
}
```
---

### string::containsAny(std::string_view str, std::span<std::string const> subs) <small>→ `bool`</small>

Like `contains`, but returns true if any of the given strings in `subs` are present in `str.`

---

### string::containsAll(std::string_view str, std::span<std::string const> subs) <small>→ `bool`</small>
Like `containsAny`, but only returns true if _all_ strings in `subs` are present in `str`.

---

### string::count(std::string_view str, char c) <small>→ `size_t`</small>

Counts how many times `c` appears in `str`.

```cpp
string::count("Mississippi", 's') // 4
```

---

### string::trimLeft(std::string_view str) <small>→ `std::string`</small>
Removes whitespace from the start of `str`.

### string::trimRight(std::string_view str) <small>→ `std::string`</small>
Removes whitespace from the end of `str`.

> :information_source: Both of these functions also have overloads taking a second parameter, `chars`. In these cases, the given characters will be trimmed from the string, rather than whitespace.

---
### string::normalize(std::string_view str) <small>→ `std::string`</small>


[Normalizes](https://en.wikipedia.org/wiki/Text_normalization) the given string.

```cpp
auto normalized = string::normalize(myStr);
```

---
### string::startsWith(std::string_view str, std::string_view prefix) <small>→ `bool`</small>

Returns true if `str` starts with `prefix`.

```cpp
std::string str = "hi there";
string::startsWith(str, "hi"); // true
```
---
### string::endsWith(std::string_view str, std::string_view suffix) <small>→ `bool`</small>

Returns whether `str` ends with `suffix`.

```cpp
std::string str = "hi there";
string::endsWith(str, "there"); // true
```

---
### string::caseInsensitiveCompare(std::string_view a, std::string_view b) <small>→ `std::strong_ordering`</small>

Compares `a` and `b`, regardless of character case.

```cpp
std::string a = "hI therE";
std::string b = "hi there";
string::caseInsensitiveCompare(a, b); // std::strong_ordering::equal
```

---