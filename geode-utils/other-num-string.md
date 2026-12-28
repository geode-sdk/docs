---
title: Other number and string manipulation
order: 17
---

# Other number and string manipulation

Other miscellaneous utility functions for interacting with numbers and strings that don't quite fit with the other miscellaneous utilities.

Functions:
- `toBytes(T const& a) -> ByteVector` copies the raw bytes of any object into a vector. **Use with caution**.
- `getOr(std::variant<Args...> const& variant, T const& defValue) -> T` returns the variant's value if it currently holds a T, and the default otherwise.
- `hash(char const* str) -> unsigned int` is a simple `constexpr` hash of a string, for `switch` statements.
- `numToString(Num num, size_t precision = 0) -> std::string` turns a number into a string. For floats, a precision above 0 gives that many decimal places. Precision is ignored for other types.
- `numToAbbreviatedString(Num num) -> std::string` shortens an integer, so 1253 becomes 1.25K.
- `numFromString<Num>(std::string_view str, int base = 10) -> Result<Num, NumParseError>` parses a number from a string.
- `timePointAsString(std::chrono::system_clock::time_point const& tp) -> std::string` formats a time point as text.