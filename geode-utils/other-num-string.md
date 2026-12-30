---
title: Other number and string manipulation
order: 17
---

# Other number and string manipulation

`namespace geode::utils`

Other miscellaneous utility functions for interacting with numbers and strings.

---

### utils::toBytes\<T\>(T const& a) <small>→ `ByteVector`</small>

`namespace geode`

Copies the raw bytes of any object into a `ByteVector` (a `std::vector<uint8_t>`). The vector will always be `sizeof(T)` bytes long.

```cpp
uint32_t myNum = 0x01020304;
auto bytes = utils::toBytes(myNum);
auto floatBytes = toBytes(1.0f);
```

> :warning: This is a plain `memcpy`. It copies padding bytes as they are, and it does not follow pointers, so a type like `std::string` or `std::vector` will give you the bytes of the object itself (its internal pointers), not the data it holds.

---

### utils::getOr\<T, ...Args\>(std::variant\<Args...\> const& variant, T const& defValue) <small>→ `T`</small>

Returns the value stored in the variant if it currently holds a `T`, and `defValue` otherwise.

```cpp
std::variant<int, std::string, float> value = std::string("hi");

auto str = utils::getOr(value, std::string("default")); // "hi"
auto num = utils::getOr(value, 7); // 7, since the variant holds a string
auto flt = utils::getOr<float>(value, 1.5f); // 1.5f
```

---

### utils::numToString\<Num\>(Num num, size_t precision = 0) <small>→ `std::string`</small>

Produces a string representation of the given number. Unlike `std::to_string`, it lets you choose how many decimal places a floating point number is written with. Precision has no effect on integer types.

```cpp
utils::numToString(42); // "42"
utils::numToString(42, 5); // "42"
utils::numToString(3.14159f, 2); // "3.14"
utils::numToString(2.0, 3); // "2.000"
utils::numToString(0.1); // "0.1"
```

---

### utils::numToAbbreviatedString\<Num\>(Num num) <small>→ `std::string`</small>

Shortens an integer into a compact string with a suffix. The suffixes are `K` (thousand), `M` (million), `B` (billion), `T` (trillion) and `Q` (quadrillion).

This only works with integer types, excluding Booleans.

```cpp
utils::numToAbbreviatedString(999); // "999"
utils::numToAbbreviatedString(1000); // "1.00K"
utils::numToAbbreviatedString(1253); // "1.25K"
utils::numToAbbreviatedString(10500); // "10.5K"
utils::numToAbbreviatedString(100000); // "100K"
utils::numToAbbreviatedString(1234567); // "1.23M"
utils::numToAbbreviatedString(-1253); // "-1.25K"
```

---

### utils::numFromString\<Num\>(std::string_view str, int base = 10) <small>→ `Result<Num, NumParseError>`</small>

Parses a number from a string.

```cpp
auto num = utils::numFromString<int>("42"); // 42
auto neg = utils::numFromString<int>("-17"); // -17
auto hex = utils::numFromString<uint32_t>("FF", 16); // 255
auto flt = utils::numFromString<float>("3.14"); // 3.14

auto small = utils::numFromString<uint8_t>("300"); // out of range, 300 cannot fit in a uint8_t, fails
auto bad = utils::numFromString<int>(""); // not a number, fails
```

> :information_source: The string must start with the number. For hex strings, do not start with `0x` or `#` - just give the raw string with a base of 16.

---

### NumParseError

This is the error type returned when a number could not be parsed. Has four possible values:
- `TrailingData`, where unparseable data has been given
- `NotANumber`, where the given value is not a number
- `OutOfRange`, where the number parsed cannot fit in the number type requested
- `Unknown`, where the reason for failure is unknown
---

### utils::timePointAsString(std::chrono::system_clock::time_point const& tp) <small>→ `std::string`</small>

Formats a time point as a readable date and time, in the style of `ctime`: the weekday, month, day of the month, time and year. The time is in UTC, not in the local time zone.

```cpp
// for example purposes only, ideally use asp::SystemTime over std::chrono
auto now = std::chrono::system_clock::now();
auto text = utils::timePointAsString(now);
```

> :information_source: If you want a relative description to now, see `timeToAgoString`.

---