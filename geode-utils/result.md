---
title: Result
order: 1
---

# Result

`class geode::Result<OkType = void, ErrType = std::string>`

`Result` is the type to use for functions that can fail. Instead of throwing a exception or returning a magic value like `-1`, the function returns a `Result` that either holds the success value or an error. The caller is then responsible for handling each case.

> :information_source: Most of the time, you'll see `ErrType` as an `std::string`, being an error message. However, this is not guaranteed.

---

## Creating results

### Ok(value) <small>→ `impl::OkContainer<T>`</small>

Makes a successful result. If `OkType` is void, this will take no arguments.

### Err(value) <small>→ `impl::ErrContainer<T>`</small>

Makes a failed result with the given failure object.

---

To use a result in your function, either return `Ok(...)` or `Err(...)` depending on the success of your code.

```cpp
Result<MyReturnType> doSomething() {
    //...
    if (somethingWentWrong)
        return Err("error message");
    else
        return Ok(returnValue);
}
```

> :information_source: `Err(...)` has `fmt::format` support for when `ErrType` is a string, so you can simply do `return Err("error: {}", myError)` if you need to format.

---

### Checking a result

When you receive a result from a function, it is your responsibility to deal with it as appropriate.

The easiest way to do this is by using `result.isOk()` and `result.isErr()`, which checks if the operation succeeded or failed respectively.

`Result` also supports conversion to a Boolean. It is truthy `Ok`:
```cpp
if (auto result = functionThatReturnsAResult()) {
    //...
}
```

You can retrieve a result's value using `unwrap`. **You must ensure the result is `Ok` first.**
```cpp
auto res = myFunction();
if (res.isOk()) {
    auto val = result.unwrap();
}
```

`result.unwrapErr()` unwraps the error if the result is not `Ok`.

---

### Result\<...\>::isOkAnd(predicate) <small>→ `bool`</small>

Error equivalent: `result.isErrAnd(predicate)`

Returns true if the result is `Ok` and the given predicate returns true for the value it holds. `predicate` is not called if the result is not ok.

```cpp
auto res = integerDivision(6, 3);
if (res.isOkAnd([](int v) {return v > 3;}) {
    // value is greater than 3, we can safely unwrap.
}
```

---

### Result\<...\>::unwrapOr(defaultValue) <small>→ `OkType`</small>

Returns the value held by the result if it is `Ok`, else returns the default value.

```cpp
auto val = integerDivision(6, 3).unwrapOr(-1); // 2
auto val2 = integerDivision(6, 0).unwrapOr(-1); // -1
```

---

### Result\<...\>::unwrapOrDefault() <small>→ `OkType`</small>

Returns the value held by the result if it is `Ok`, else returns a default constructed `OkType`.

```cpp
auto val = integerDivision(6, 0).unwrapOrDefault();
```
---

### Result\<...\>::unwrapOrElse(operation) <small>→ `OkType`</small>

Like `unwrapOr`, except the fallback comes from calling a function that takes no arguments.

```cpp
auto value = integerDivision(6, 0).unwrapOrElse([]() {
    log::warn("falling back to 1");
    return 1;
});
```
---

### Result\<...\>::ok() <small>→ `std::optional<OkType>`</small>

Error equivalent: `result.err()`

Returns the result as an `std::optional`, which will be `nullopt` if the operation failed.

---

## Transforming results

Results can be transformed into new results through using these functions.

---

### Result\<...\>::map(operation) <small>→ `Result<NewOk, ErrType>`</small>

Error equivalent: `result.mapErr(operation)`, calling the given function with the error. Useful for adding extra context to an error.

If the result is `Ok`, calls the function on the value and wraps what it returns in a new `Ok`. The type of the value can change. If the result is an `Err`, it is passed on as it is and the function is never called.

```cpp
auto doubled = integerDivision(6, 3).map([](int v) {return v * 2;}); // Ok(4)
 
// the ok type can change
auto text = integerDivision(6, 3).map([](int v) {return fmt::to_string(v) + "!";}); // Ok("2!")
 
// errors go straight through
auto failed = integerDivision(6, 0).map([](int v) {return v * 2;}); // Err("Division by zero")
```
---

### Result\<...\>::mapOr(defaultValue, operation) <small>→ `T`</small>

Error equivalent: `result.mapOrElse(defaultOperation, operation)`

Calls the function on the value if the result is `Ok` and returns what it returns, or returns `defaultValue` if it is an `Err`.

```cpp
integerDivision(6, 3).mapOr(0, [](int v) { return v * 10; }); // 20
integerDivision(6, 0).mapOr(0, [](int v) { return v * 10; }); // 0
```

---

### Result\<...\>::inspect(operation) <small>→ `Result&`</small>

Error equivalent: `result.inspectErr(operation)`

Calls the function with a `const` reference to the value (for `inspect`, if the result is `Ok`) or to the error (for `inspectErr`, if the result is `Err`), then gives you back the same result unchanged. They exist so you can do something with a value, such as logging it, in the middle of a chain without breaking it up.

```cpp
auto value = integerDivision(6, 3)
    .inspect([](int const& v) {log::info("Got {}", v);})
    .inspectErr([](std::string const& e) {log::error("Failed: {}", e);})
    .unwrapOr(0);
```

---


### Result\<...\>::andThen(operation) <small>→ `Result<NewOk, ErrType>`</small>

Error equivalent: `res.orElse(operation)`


If the result is `Ok`, calls the function on the value and returns **what it returns**, which must itself be a `Result`. If the result is an `Err`, the function is never called and the error is passed on.

For use when each step can fail and depends on the one before it.

The error type of the function's result has to be something the original error type converts to. This almost always just means they are both `std::string`.

```cpp
auto res = utils::numFromString(myNum).andThen([](int v) {
    return integerDivision(100, v);
});
 
utils::numFromString("0").andThen([](int v) {return integerDivision(100, v);});
 
parse("hello").andThen([](int v) {return integerDivision(100, v);});
```

The function can also take no arguments if it doesn't need the value:

```cpp
auto res = doFirstThing().andThen([] {
    return doSecondThing();
});
```
---

### Result\<...\>::flatten() <small>→ `Result<InnerOk, ErrType>`</small>

Flattens a `Result<Result<T, E>, E>` into a `Result<T, E>`. It only works when both the outer and the inner error types are the same.

```cpp
Result<Result<int>> nested = Ok(integerDivision(8, 2));
auto flat = nested.flatten();
```

---

### Result\<...\>::transpose() <small>→ `std::optional<Result<T, ErrType>>`</small>

Swaps a `Result<std::optional<T>, E>` into a `std::optional<Result<T, E>>`.

```cpp
Result<std::optional<int>> res = Ok(std::optional<int>(4));
auto swapped = res.transpose();
 
Result<std::optional<int>> empty = Ok(std::optional<int>());
empty.transpose(); // std::nullopt
```
---