---
title: Miscellaneous
order: 15
---

# Miscellaneous

Below are miscellaneous classes and functions.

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

### Touch priority

Recursively sets the touch priority of the children of the object called on based on itself.

```cpp
handleTouchPriority(this);
```

---

### SeedValue

GD uses these for random number encoding, etc. You won't need to use them.

---

### geode::utils::ranges
Various functions for interacting with ranged containers:
- `find<T>(T const& cont, Predicate fun) -> std::optional<T::value_type>` returns a copy of the first element matching the predicate, or `std::nullopt` if there isn't one.
- `indexOf<T>(T const& cont, value_type const& elem) -> std::optional<size_t>` returns the index of the first element equal to the given one, or `std::nullopt`. Also has an overload that takes a predicate instead of a value.
- `move<T>(T& cont, value_type const& elem, size_t where) -> bool` moves the first element equal to the given one to the given index, shifting the others along. Returns false if the index is out of range or the element isn't found.
- `join<T>(T const& cont, std::string_view separator) -> std::string` joins the elements into one string, putting the separator between them. Also has an overload that takes an output type and separator, and another with an extra converter function that turns each element into the output type.
- `push<T>(T& container, T const& toAdd) -> T&` appends all the elements of the second container to the first, and returns the first.
- `concat<T>(T const& cont, T::value_type const& value) -> T` returns a copy of the container with the given value added to the end. Also has an overload that takes a second container, which returns the two joined together.
- `remove<T>(T& container, T::value_type const& value) -> T&` removes every element equal to the given value, and returns the container. Also has an overload that takes a predicate.
- `filter<T>(T const& container, Predicate filterFun) -> T` returns a new container holding only the elements the predicate accepts.
- `reduce<T, R>(T const& container, Reducer reducer) -> R` folds the container into a single value.
- `map<Into>(From const& from, Mapper mapper) -> Into` returns a new container of the given type, holding the result of calling the mapper on each element.
- `min<T>(T const& container) -> T::value_type` returns the smallest element. Also has an overload `min<CT>(T const& container, Member member) -> T`.
- `max<T>(T const& container) -> T::value_type` returns the largest element. Also has an overload `max<CT>(T const& container, Member member) -> T`.
- `reverse<T>(T&& iter) -> ReverseWrapper<T>` wraps a container so that a range-based for loop goes through it backwards.

> :information_source: Most of these functions have equivalents in the C++ standard library.


---

### JsonExpectedValue

This mainly revolves around errors within JSON objects to be annoyingly sticky, since one error means all subsequent calls just do nothing. This fixes that by letting you do all the checks in one go, and `Ok`'ing it once at the end.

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