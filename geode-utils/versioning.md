---
title: Versioning
order: 16
---

# Versioning

`class geode::VersionInfo`, `class geode::ComparableVersionInfo`

Geode uses a limited subset of SemVer, being `major.minor.patch` with optional `-beta.x`, `-alpha.x` and `-prerelease.x` tags.

### VersionInfo
- `VersionInfo(size_t major, size_t minor, size_t patch, std::optional<VersionTag> tag = {})` constructs a version number, defaulting to `v1.0.0`. It has the methods `getMajor`, `getMinor`, `getPatch` and `getTag` to retrieve the respective information, and has built-in operator overloads for comparisons.
- `VersionInfo::parse(std::string string) -> Result<VersionInfo>` parses a version from a string such as `v1.2.3` or `1.2.3-beta.1`. The leading `v` is optional, but all three components are required.
- `toVString(bool includeTag = true) -> std::string` formats the version with a leading `v`, such as `v1.2.3-beta.1`.
- `toNonVString(bool includeTag = true) -> std::string` behaves exactly the same as `toVString`, but does not include the `v`.

### ComparableVersionInfo
- `ComparableVersionInfo(VersionInfo const& version, VersionCompare compare)` is a version paired with a comparison, used for requirements such as dependency versions. It's what a string like `>=v1.2.0` parses into, and defaults to `=1.0.0`.
- `ComparableVersionInfo::parse(std::string string) -> Result<ComparableVersionInfo>` parses an optional comparison operator followed by a version. It defaults to >= when no operator is specified. * parses to a comparison that accepts any version.
- `compare(VersionInfo const& version) -> bool` returns whether the given version satisfies the comparison.
- `compareWithReason(VersionInfo const& version) -> VersionCompareResult` is the same check as above, but returns why it failed.

### SemVer comparisons
- `semverCompare(VersionInfo const& current, VersionInfo const& target) -> bool` returns whether the current version can run something built for the target version.
