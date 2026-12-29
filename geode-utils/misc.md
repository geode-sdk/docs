---
title: Miscellaneous
order: 15
---

# Miscellaneous

Below are miscellaneous classes and functions.

On this page:
- [Class wrappers and more](#class-wrappers-and-more)
- [SeedValue and more](#seedvalue-and-more) 
- [geode::utils::ranges](#geodeutilsranges)
- [JsonExpectedValue](#jsonexpectedvalue)

---

# Class wrappers and more

These are convenient functions for interacting with cocos containers.

### CCArrayInserter

An `std::back_inserter` like class for CCArrays.

### CCArrayExt

A wrapper for `CCArray` that provides iteration and indexing.

### CCDictionaryExt

A wrapper for `CCDictionary` that provides iteration and indexing.

### CCMenuItemExt

A wrapper for `CCMenuItem` that provides more useful constructors like taking a lambda.

### CallFuncExt

A wrapper for CallFunc that takes a lambda.

---

### utils::makeVisitor<...Ts>(Ts... callbacks) <small>→ `auto`</small>

A helper function for creating an overloaded struct for an `std::visit` call.

```cpp
return std::visit(
    utils::makeVisitor {
        [](float val) {return "float";},
        [](int val) {return "int";},
        [](std::string_view val) {return "string";},
        //...
    },
myVariant);
```

---

### utils::getOr<T, ...Args>(std::variant<Args...> const& variant, T const& defValue) <small>→ `T`</small>

Retrieves a value from a variant, or returns the fallback if the variant holds a different type.

```cpp
auto val = utils::getOr(myVariant, 3);
```

---

### utils::hash(char const* str, int h = 0) <small>→ `unsigned int`</small>

(Also accepts `str` as `std::string_view`, `wchar_t const*`, and `std::wstring_view`)

Returns a simple `constexpr` hash of the given string.

```cpp
auto hash = utils::hash("hi there");
```

> :information_source: Suffixing a string literal with `_h` will use this method to hash it. Note this is only supported for `const char*` and `const wchar_t*` literals.

---

### utils::timeToAgoString(asp::SystemTime tp, bool abbreviated = false) <small>→ `std::string`</small>

(Also accepts `std::chrono::system_clock::time_point tp`)

Returns a string describing the given time point relative to now.

```cpp
auto timeRelativeStr = utils::timeToAgoString(myFutureTimePoint);
```
---

### utils::getDisplayFactor() <small>→ `float`</small>

Returns the ratio between physical and logical screen pixels.

---

### utils::getEnvironmentVariable(ZStringView name) <small>→ `std::string`</small>

Retrieves the environment variable associated with `name`.

---

### utils::formatSystemError(int code) <small>→ `std::string`</small>

Formats the given system error code into a readable string.

---

### utils::getSafeAreaRect() <small>→ `CCRect`</small>

Returns the screen safe area, excluding cutouts, etc.

---

### utils::getInputTimestamp() <small>→ `double`</small>

Returns the current input timestamp, in seconds.

---

# SeedValue and more

> :information_source: These types are mainly used to represent values stored internally by Geometry Dash. You probably won't need to construct or manipulate them directly.

A seed value stores an integer alongside a seed. The stored representation uses up to three components:
- `V`, the original value stored
- `S`, the seed
- `R`, the encoded value, being `V + S`

The letters in each type's name describe the order of its components in its internal storage, for example `SeedValueRSV` stores them in the order `encoded, seed, original`. If a letter is not present, that component is not stored.

The two main methods you will need to know about are `operator int` and `.value()`, which both do the same thing - return the original value.

---

# geode::utils::ranges
Various functions for interacting with ranged containers.

> :information_source: Most of these functions have equivalents in the C++ standard library.

---

### ranges::contains\<T\>(T const& cont, T::value_type const& elem) <small>→ `bool`</small>

Returns whether the container contains the given element.

```cpp
bool hasFive = ranges::contains(numbers, 5);
```

---

### ranges::contains\<T\>(T const& cont, Predicate fun) <small>→ `bool`</small>

Returns whether any element in the container matches the predicate.

```cpp
bool hasLargeNumber = ranges::contains(numbers, [](int n) -> bool {
    return n > 5;
});
```

---

### ranges::find\<T\>(T const& cont, Predicate fun) <small>→ `std::optional<T::value_type>`</small>

Returns a copy of the first element matching the predicate, or `std::nullopt` if no element matches.

```cpp
auto result = ranges::find(numbers, [](int n) -> bool {
    return n > 5;
});
```

---

### ranges::indexOf\<T\>(T const& cont, T::value_type const& elem) <small>→ `std::optional<size_t>`</small>

Returns the index of the first element equal to the given value.

```cpp
auto index = ranges::indexOf(numbers, 5);
```

---

### ranges::indexOf\<T\>(T const& cont, Predicate fun) <small>→ `std::optional<size_t>`</small>

Returns the index of the first element matching the predicate, or `std::nullopt` if no element matches.

```cpp
auto index = ranges::indexOf(numbers, [](int n) -> bool {
    return n > 5;
});
```

---

### ranges::move\<T\>(T& cont, T::value_type const& elem, size_t to) <small>→ `bool`</small>

Moves the first matching element to the specified index, returning a `bool` indicating its success.

```cpp
ranges::move(numbers, 5, 0);
```

---

### ranges::join\<C, Output\>(C const& cont, Output const& separator) <small>→ `Output`</small>
Overloads:
- `join<C>(C const& cont, std::string_view separator) -> std::string`
- `join<C, Output, Converter>(C const& cont, Output const& separator, Conv converter) -> Output`


Joins the elements of the container into a string, placing the separator between adjacent elements, and running the converter where applicable.

```cpp
auto text = ranges::join(numbers, ", ");
```

---

### ranges::join\<T, Out\>(T const& cont, std::string_view separator, Out out) <small>→ `std::string`</small>

Joins the elements after converting them to the given form.

```cpp
auto text = ranges::join(numbers, ", ", [](int n) -> std::string {
    return fmt::to_string(n);
});
```

---

### ranges::push\<T\>(T& cont, T const& other) <small>→ `T&`</small>

Appends the elements of `other` to `cont` and returns `cont`.

```cpp
ranges::push(numbers, moreNumbers);
```

---

### ranges::concat\<T\>(T const& cont, T const& other) <small>→ `T`</small>

Returns a new container containing the elements of both input containers.

```cpp
auto combined = ranges::concat(numbers, moreNumbers);
```

---

### ranges::concat\<T\>(T const& cont, T::value_type const& elem) <small>→ `T`</small>

Returns a new container containing the elements of `cont`, followed by `elem`.

```cpp
auto combined = ranges::concat(numbers, 42);
```

---

### ranges::remove\<T\>(T& cont, T::value_type const& elem) <small>→ `T&`</small>

Removes all elements equal to the given value from the container and returns the modified container.

```cpp
ranges::remove(numbers, 5);
```

---

### ranges::remove\<T\>(T& cont, Predicate fun) <small>→ `T&`</small>

Removes all elements matching the predicate from the container and returns the modified container.

```cpp
ranges::remove(numbers, [](int n) -> bool {
    return n < 0;
});
```

---

### ranges::filter\<T\>(T const& cont, Predicate fun) <small>→ `T`</small>

Returns a new container containing only the elements matching the predicate.

```cpp
auto positives = ranges::filter(numbers, [](int n) -> bool {
    return n > 0;
});
```

---

### ranges::reduce\<R, T\>(T const& cont, Reducer fun) <small>→ `R`</small>

Reduces the container to a single value. The reducer receives the accumulator by reference and updates it for each element.

```cpp
int sum = ranges::reduce<int>(numbers, [](int& result, int n) -> void {
    result += n;
});
```

---

### ranges::map\<Out, T\>(T const& cont, Mapper fun) <small>→ `Out`</small>

Transforms each element using the mapper and returns the results in a new container of type `Out`.

```cpp
auto strings = ranges::map<std::vector<std::string>>(numbers, [](int n) -> std::string {
    return fmt::to_string(n);
});
```

---

### ranges::min\<T\>(T const& cont) <small>→ `T::value_type`</small>

Returns the smallest element in the container. If the container is empty, returns a value-initialized `T::value_type`.

```cpp
int smallest = ranges::min(numbers);
```

---

### ranges::min\<Out, T\>(T const& cont, Projection projection) <small>→ `Out`</small>

Applies the projection to each element and returns the smallest projected value. If the container is empty, returns a value-initialized `Out`.

```cpp
auto shortest = ranges::min(words, [](std::string const& word) -> size_t {
    return word.size();
});
```

---

### ranges::max\<T\>(T const& cont) <small>→ `T::value_type`</small>

Returns the largest element in the container. If empty, returns a value-initialized `T::value_type`.
```cpp
int largest = ranges::max(numbers);
```

---

### ranges::max\<Out, T\>(T const& cont, Projection projection) <small>→ `Out`</small>

Applies the projection to each element and returns the largest projected value. If the container is empty, returns a value-initialized `Out`.

```cpp
auto longest = ranges::max(words, [](std::string const& word) -> size_t {
    return word.size();
});
```

---

### ranges::reverse\<T\>(T&& cont) <small>→ `ReverseWrapper<T>`</small>

Returns a wrapper that iterates over the container in reverse order.

```cpp
for (auto const& number: ranges::reverse(numbers)) {
    //...
}
```

---

# JsonExpectedValue

This mainly revolves around errors within JSON objects to be annoyingly sticky, since one error means all subsequent calls just do nothing. This fixes that by letting you do all the checks in one go, and `Ok`'ing it once at the end. It's rare that you'll need to use this.

For example:
```cpp
Result<Thing> parseThing(matjson::Value const& value) {
    auto root = checkJson(value, "Thing");
    Thing thing;
    root.needs("id").into(thing.id); // required
    root.has("name").into(thing.name); // optional
    root.checkUnknownKeys();
    return root.ok(thing);
}
```
Methods:
- `is...()` - Type checks that don't set a validation error.
- `assertIs...()` - Type assertions that set an error on mismatch.
- `get<T>()` - Retrieve a value with a default.
- `into()` - Move a parsed value into an existing variable.
- `mustBe()` - Apply a custom validation predicate.
- `has()` - Read an optional object property.
- `hasNullable()` - Treat missing or null properties as optional.
- `needs()` - Require a property.
- `properties()` - Iterate object properties.
- `checkUnknownKeys()` - Warn about unhandled keys.
- `length()`, `at()`, `items()` - Work with arrays.
- `json()`, `takeJson()` - Copy or move out the underlying JSON.