---
title: Random
order: 3
---

# Random

`namespace geode::utils::random`

Provides utilities that revolve around pseudorandom numbers.

---

### Generator

`class geode::utils::random::Generator`

A pseudorandom number generator class which uses the [RomuTrio algorithm](https://www.romu-random.org/).

Methods:
- `seed(uint64_t seed) -> void` re-seeds the generator with the given seed.
- `next() -> uint64_t` generates the next random integer.
- `generate<T> -> T` generates a random number of type `T`.
- `generate<R = void, T, Y, Out> generate(T min_, T max_) -> R` returns a random value of type `R` (if specified), in the range [min, max].
- `min() -> uint64_t` returns the minimum value that can be generated. Always 0.
- `max() -> uint64_t` returns the maximum value that can be generated. Always the limit of `uint64_t`.

A default-constructed `generator` is seeded using `secureU64()`.

> :information_source: For templated generator functions, the type to generate a random value for must either be an integer type, a floating-point type, or a Boolean type. For Booleans, the generated value will either be true or false, for integer types, it will be within the limits for that type, and for floating-point types, it will always fall in the range `0.0f` - `1.0f` **excluding 1.0f**. This applies to all templated generator functions shown on this page.

---

### random::secureU64() <small>→ `uint64_t`</small>

Generates a random unsigned 64-bit integer using the operating system.

```cpp
auto myInt = random::secureU64();
```
---

### random::nextU64() <small>→ `uint64_t`</small>

Generates a random unsigned 64-bit integer using the thread-local generator.

```cpp
auto myInt = random::nextU64();
```
---

### random::generate\<T\>() <small>→ `T`</small>

Generates a random value of type `T`.

```cpp
auto val = random::generate<int>();
```

---

### random::generate\<T, Y\>(T min, Y max) <small>→ `auto`</small>

Generates a random value in the range min to max.

---

### random::shuffle\<Iter\>(Iter begin, Iter end) <small>→ `void`</small>

Shuffles an iterator range in-place.

```cpp
// assuming these are valid ranges.
random::shuffle(myContainer.begin() + 3, myContainer.begin() + 5);
```
---

### random::shuffle\<T\>(T& cont) <small>→ `void`</small>

Shuffles the given container in place.

```cpp
random::shuffle(myContainer);
```
---

### random::choice\<T\>(T& cont) <small>→ `T&`</small>

Returns a reference to a random element in `cont`. `cont` must not be empty.

```cpp
auto& randomElement = random::choice(myContainer);
```
---

### random::chance(double probability)

Returns true with the chosen probability, otherwise false. Like flipping a biased coin.

```cpp
auto flip = random::chance(0.65);
```
---

### random::generateString(size_t length, std::string_view alphabet) <small>→ `std::string`</small>

Generates a random string of length `length` using the given `alphabet`.

```cpp
auto str = random::generateString(3, "abcdefg");
```
---

### random::generateHexString(size_t length) <small>→ `std::string`</small>

Generates a random hex string of length `length`.

```cpp
auto str = random::generateHexString(5);
```
---

### random::generateAlphanumericString(size_t length) <small>→ `std::string`</small>

Generates a random alphanumeric string of length `length`.

```cpp
auto str = random::generateAlphanumericString(15);
```
---

### random::generateUUID() <small>→ `std::string`</small>

Generates a random UUID v4 string.

```cpp
auto uuid = random::generateUUID();
```
---

### random::fillBytes(void* buffer, size_t size) <small>→ `void`</small>

Fills the given buffer with random bytes.

```cpp
random::fillBytes(&myBuffer, 5);
```

> :warning: Make sure that `size` does not exceed the size of `buffer`.

---

### random::uniformInt\<T\>(T min, T max, Generator& gen) <small>→ T</small>

Generates a random uniformly distributed integer value of `T`.

```cpp
auto num = random::uniformInt<int>(3, 6, myGenerator);
```
---

### random::uniformReal\<T\>(T min, T max, Generator& gen) <small>→ T</small>

Generates a random uniformly distributed floating-point value of `T`.

```cpp
auto num = random::uniformReal<float>(3.0f, 6.0f, myGenerator);
```
---