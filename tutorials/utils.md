# Geode Utils

Geode provides many utility functions for common and/or complex tasks. Where possible, a Geode utility function should be used over a standard library implementation, and always over a reimplementation inside a mod.

On this page:
- [Addresser](#geodeaddresser)
- [Casting](#geodecast)
- [File utilities](#geodeutilsfile)
- [Clipboard](#geodeutilsclipboard-clipboard)
- [Game utilities](#geodeutilsgame)
- [Thread utilities](#geodeutilsthread-thread)
- [String manipulation](#geodeutilsstring)
- [ColorProvider](#colorprovider)
- [Abortion](#abortion)
- [Web requests](#geodeutilsweb)
- [Objective-C hooks](#objchook)
- [Cocos utils](#geodeutilscocos-and-related)
- [EventListenerNode](#eventlistenernode)
- [ObjWrapper](#objwrapper)
- [Miscellaneous](#miscellaneous)
- [Versioning](#versioning)
- [Other number and string manipulation](#other-number-and-string-manipulation)

---
# geode::addresser

### addresser::getNonVirtual(Function func) <small>→ `intptr_t`</small>

Returns the real address of the given non-virtual function.
```cpp
auto onNewsAddress = addresser::getNonVirtual(&MenuLayer::onNews);
```

---

### addresser::getVirtual(Function func) <small>→ `intptr_t`</small>
Returns the real address of the given virtual function.
```cpp
auto menuLayerInitAddress = addresser::getVirtual(&MenuLayer::init);
```

---

# geode::cast
> :information_source: In the functions below, you will see two template parameters, representing the class to cast to and the class to cast from respectively. You will most likely only ever need to provide the typename to cast to, as the compiler can usually infer the type being cast from.

---

### cast::union_cast<T, F>(F const v) <small>→ `T`</small>

Reinterprets the memory of the given value as another class of the same size. You should avoid this unless necessary, and prefer `std::bit_cast`.

```cpp
// The C++ standard labels this as undefined behaviour.
float f = 3.14f;
auto bits = cast::union_cast<uint32_t>(f);
```

---

### cast::reference_cast<T, F>(F v) <small>→ `T`</small>

Reinterprets a copy of the given value `v` as a `T`. It copies `v`, treats that copy as if it were a `T` at the same address, and copies a `T` out of it, like `*reinterpret_cast<T*>(&v)`.

> :information_source: If `T` is larger than `F`, this function will read past the end of that copy. If `T` is smaller, only the first `sizeof(T)` bytes will be used.

```cpp
uint32_t value = 0x12341234;
auto firstByte = cast::reference_cast<uint8_t>(value);

// This is undefined behaviour, as uint64_t is larger in size than uint32_t.
auto wrongUsage = cast::reference_cast<uint64_t>(value);
```

---

### cast::base_cast<T, F>(F const obj) <small>→ `T`</small>

Converts a pointer to a base-class subobject into a `T` pointing to the start of the complete object. Used for getting back to the full, most derived object from a pointer to one of its bases, such as an adjusted `this` pointer from a hook on a class that inherits from multiple other classes.

```cpp
// Let's assume, for example's sake, that layer is
// a class derived from FLAlertLayer and another class.
// We want the FULL class, not the FLAlertLayer part.
void doSomething(FLAlertLayer* layer) {
    if (auto* fullObj = cast::base_cast<FullClass*>(layer)) {
        //...
    }    
}    
```

---

### cast::typeinfo_cast<After, Before>(Before ptr) <small>→ `After`</small>

Performs a safe cast down an inheritance chain, ensuring that the given argument is actually of the type being cast to, and returning `nullptr` if it is not.

```cpp
// Say you have CCNode myNode you suspect to be PlayLayer...
if (auto* playLayer = cast::typeinfo_cast<PlayLayer*>(myNode)) {
    //...
}    
```

> :information_source: This function should *always* be used instead of the built-in `dynamic_cast`. The standard library implementation of `dynamic_cast` means that it will typically incorrectly fail for classes from other mods, and from the game itself.

---

### cast::exact_cast<T, F>(F const obj) <small>→ `T`</small>

Performs a cast with a check if the given argument is **exactly** of type `T`, returning `nullptr` if it is not. Unlike `typeinfo_cast`, this does *not* allow derived classes, and will only succeed if the types match exactly.

```cpp
if (auto* menu = cast::exact_cast<CCMenu*>(node)) {
    //...
}    
```

---

# geode::utils::file

### file::createDirectory(asp::fs::PathView path) <small>→ `Result<void, FileError>`</small>

Attempts to create the given directory.

```cpp
auto dirPath = Mod::get()->getSaveDir() / "my_awesome_custom_folder";
auto createRes = file::createDirectory(dirPath);

if (createRes.isErr())
    log::warn("could not create directory: {}", createRes.unwrapErr());
```

---

### file::createDirectoryAll(asp::fs::PathView path) <small>→ `Result<void, FileError>`</small>

Attempts to create the given directory, and all missing parent directories. Unlike `createDirectory`, this will not fail if the path is empty, or if a parent directory is missing, and it will skip existing directories. This is the preferred function if you essentially just want to make sure a given directory exists.

```cpp
auto dirPath = Mod::get()->getSaveDir() / "my_awesome_custom_folder/another_folder/nested_even_deeper";
auto createRes = file::createDirectoryAll(dirPath);

if (createRes.isErr())
    log::warn("could not create directory: {}", createRes.unwrapErr());
```

---

### file::readDirectory(asp::fs::PathView path, bool recursive = false) <small>→ `Result<std::vector<asp::fs::Path>, FileError>`</small>

Attempts to read the contents of the given directory, optionally recursively. Returns the results as a vector of file paths.

```cpp
auto dir = Mod::get()->getSaveDir() / "my_awesome_folder";
auto contentsRes = file::readDirectory(dir);

if (contentsRes.isOk()) {
    for (const auto& path: contentsRes.unwrap()) {
        //...
    }    
}
```
---

### file::moveDirectoryContents(asp::fs::PathView source, asp::fs::PathView target) <small>→ `Result<void, FileError>`</small>

Attempts to move the contents of `source` to `target`. Both `source` and `target` must be directories.

```cpp
auto saveDir = Mod::get()->getSaveDir();
auto dir1 = saveDir / "folder_one";
auto dir2 = saveDir / "folder_two";

auto moveRes = file::moveDirectoryContents(dir1, dir2);
//...
```
---

### file::readString(asp::fs::PathView path) <small>→ `Result<std::string, FileError>`</small>

Attempts to read the contents of the given file as a string.

```cpp
auto contents = file::readString("myfile.txt");
```

---

### file::readBinary(asp::fs::PathView path) <small>→ `Result<ByteVector, FileError>`</small>

Attempts to read the contents of the given file as a byte vector.

```cpp
auto contents = file::readBinary("myfile");
```

---

### file::readJson(asp::fs::PathView path) <small>→ `Result<matjson::Value>`</small>

Attempts to read the contents of the given file as a JSON object.

```cpp
auto contents = file::readBinary("myfile.json");
int val1 = contents["my-key-one"].asInt();
//...
```

---

### file::readFromJson\<T\>(asp::fs::PathView path) <small>→ `Result<T>`</small>

Attempts to read the contents of the given file as a JSON object, then converts it to an instance of the given class `T`.

> :information_source: `T` must be serializable into a `matjson::Value`. This means that if `T` is your own custom class, you'll need to provide a `matjson::Serialize` struct for it, as shown in the example below.

```cpp
struct MyStruct {
    int someVal;
};

template<> struct matjson::Serialize<MyStruct> {
    static matjson::Value toJson(const MyStruct& val) {
        matjson::Value ret;
        ret["someVal"] = val.someVal;
        return ret;
    }

    static Result<MyStruct> fromJson(const matjson::Value& val) {
        GEODE_UNWRAP_INTO(int someVal, val["someVal"].asInt());
        
        MyStruct ret {};
        ret.someVal = someVal;
        return Ok(ret);

    }
};

$execute {
    auto res = file::readFromJson<MyStruct>("myfile.json");
    if (res.isOk()) {
        //...
    }
}
```

---

### file::writeString(asp::fs::PathView path, std::string_view data) <small>→ `Result<void, FileError>`</small>

Attempts to write the given string to the given file.

```cpp
auto res = file::writeString("myfile.txt", "hi there!");
if (res.isErr()) {
    //...
}
```

---

### file::writeBinary(asp::fs::PathView path, ByteSpan data) <small>→ `Result<void, FileError>`</small>

Attempts to write the given byte span to the given file.

```cpp
// ByteSpan is defined as an std::span of const uint8_t,
// so anything that can be converted to that is fine.
std::array<uint8_t, 6> data {0xFF, 0xCC, 0xAB};
auto res = file::writeBinary("myFile", data);

if (res.isErr()) {
    //...
}
```

---

### file::writeStringSafe and file::writeBinarySafe

These are variants of `writeString` and `writeBinary` respectively. They take the same parameters and return the same data as their unsafe variants, but they write the data to a temporary file first before renaming it over the original to help reduce the chance of corruption when writing.

> :information_source: On Android, the safe write behavior is disabled, and these functions will wrap a call to their unsafe counterparts. This is because the safe write behavior can cause significant performance issues on Android devices.

---

### file::writeToJson\<T\>(asp::fs::Path path, T const& data) <small>→ `Result<void, FileError>`</small>

This function serializes the given data into JSON, before attempting to write it to the given file.

> :information_source: Like `file::readFromJson`, this function requires a `matjson::Serialize` definition to exist for custom classes.

```cpp
struct MyStruct {
    int someVal;
};

template<> struct matjson::Serialize<MyStruct> {
    static matjson::Value toJson(const MyStruct& val) {
        matjson::Value ret;
        ret["someVal"] = val.someVal;
        return ret;
    }

    static Result<MyStruct> fromJson(const matjson::Value& val) {
        GEODE_UNWRAP_INTO(int someVal, val["someVal"].asInt());

        MyStruct ret {};
        ret.someVal = someVal;
        return Ok(ret);

    }
};

$execute {
    MyStruct data {.someVal = 3};
    auto res = file::writeToJson<MyStruct>("myfile.json", data);
    
    if (res.isErr()) {
        //...
    }
}
```

---

## Working with ZIP archives


Alongside providing utilities for interacting with standard files and directories, Geode provides utilities for creating, manipulating, and reading ZIP archives.

> :information_source: A zip archive is only finalized once its `Zip` object is destroyed. If you're writing to a zip you intend to process later, make sure it's finalized first.

---

### Zip::create(asp::fs::PathView path) <small>→ `Result<Zip>`</small>

Creates a zip file at the given path, overwriting any existing archive.
```cpp
auto zipRes = file::Zip::create("my-archive.zip");
```

---

### Zip::create() <small>→ `Result<Zip>`</small>

Creates a zip archive in-memory instead of on the disk.
```cpp
auto zipRes = file::Zip::create();
```

---

### Zip::add(asp::fs::PathView entry, ByteSpan data) <small>→ `Result<void>`</small>
(also accepts `std::string_view data`).

Adds the given data as a new file in the archive under the given filename, overwriting an existing one.

```cpp
// for some file::Zip* myZip
std::array<uint8_t, 3> data {0xFF, 0xCC, 0xDD};
auto addRes = myZip->add("my-file", data);
```
In the above example, `myZip` now contains a new file `my-file`, containing the shown byte array.

> :warning: It's best practice to keep entry names in your zip archive unique. This function allows duplicate names, and reading from the zip will hit the first match unless you iterate the entries manually.

---
### Zip::addFrom(asp::fs::PathView file, asp::fs::PathView entryDir = "") <small>→ `Result<void>`</small>

Reads the contents of a file on the disk and adds it as an entry to the zip archive.

```cpp
myZip->add("my-file");
```

> :information_source: The name of the file in the archive will be the same as the name of the file on the disk. To rename it, read the data yourself, then call `add`.


---

### Zip::addAllFrom(asp::fs::PathView dir) <small>→ `Result<void>`</small>

Adds the given directory and everything inside it, recursively, to the archive. The directory name becomes the top-level folder for the added files inside the directory.

```cpp
myZip->addAllFrom("my-directory");
```

---

### Zip::addFolder(asp::fs::PathView entry) <small>→ `Result<void>`</small>

Creates an empty folder under the given name in the archive, appending a trailing `/` if not given in the entry name.

```cpp
myZip->addFolder("folder-name");
```
---

### Zip::getData() <small>→ `ByteVector`</small>

Returns the archive's data as a `ByteVector`.

```cpp
auto dataRes = myZip->getData();

if (dataRes.isOk()) {
    for (auto byte: dataRes.unwrap()) {
        //...
    }
}
```

> :information_source: This function only works if the zip archive is in memory, and will return an empty vector for an archive on the disk. To read disk archives, you should use `file::readBinary`.

---
### Zip::getPath() <small>→ `asp::fs::Path`</small>

Returns the path of the zip this object represents, or an empty string for archives that are in-memory.

```cpp
auto path = myZip->getPath();
```

---

### Unzip::create(asp::fs::PathView file) <small>→ `Result<Unzip>`</small>

Opens a zip file on disk, ready for reading.

```cpp
auto unzipRes = Unzip::create("my-file.zip");

if (unzipRes.isOk) {
    //...
}
```

---

### Unzip::create(ByteSpan data) <small>→ `Result<Unzip>`</small>

Opens a zip from memory, copying its data.

```cpp
auto unzipRes = Unzip::create(myZipData);
```

---

### Unzip::getEntries() <small>→ `std::vector<asp::fs::Path>`</small>

Returns a vector of every entry in the zip data, including directories. No order of entries is guaranteed.

```cpp
auto entries = myUnzip->getEntries();

for (auto entry: entries) {
    //...
}
```

---

### Unzip::hasEntry() <small>→ `bool`</small>

Checks whether an entry exists in this unzip.

```cpp
if (myUnzip->hasEntry("my-entry")) {
    //...
}
```

---

### Unzip::extract(asp::fs::PathView name) <small>→ `Result<ByteVector>`</small>

Extracts a single entry from the unzip into memory. It will fail if the entry does not exist or is a directory.

```cpp
auto entryRes = myUnzip->extract("my-entry-name");
```

---

### Unzip::extractTo(asp::fs::PathView name, asp::fs::PathView path) <small>→ `Result<>`</small>

Extracts the given entry from the archive into the given path on the disk, creating any missing parent directories.

```cpp
auto extractRes = myUnzip->extractTo("my-entry-name", "target-path");
```

---

### Unzip::extractAllTo(asp::fs::PathView dir) <small>→ `Result<>`</small>

Extracts the entire archive into the given directory on the disk, creating any missing directories as required. Overwrites any existing files.

```cpp
auto extractRes = myUnzip->extractAllTo("target-path");
```

> :information_source: This function skips any entry whos path would end up outside `dir`, and logs an error instead of failing completely.

---

### Unzip::setProgressCallback(geode::Function<void(uint32_t current, uint32_t total)> callback) <small>→ `void`</small>

Sets a function that is called when each entry of the archive is extracted, taking the current entry number and the total number of entries. This only applies to `extractAllTo`.

```cpp
myZip->setProgressCallback([](uint32_t current, uint32_t total) -> void {
    log::info("extracting: {} of {}", current, total);
});
```

---

### Unzip::intoDir(asp::fs::PathView from, asp::fs::PathView to, bool deleteZipAfter = false) <small>→ `Result<>`</small>

> :information_source: This function also accepts an extra first argument, being a progress callback identical to that in `setProgressCallback`. 


A one-call helper that opens a zip file, extracts it into the directory `to`, and then optionally deletes the zip archive.

```cpp
auto result = Unzip::intoDir("my-archive.zip", "my-archive", false);
```


---

# geode::utils::clipboard (:clipboard:)

### clipboard::read <small>→ `std::string`</small>

Reads data from the system clipboard.

```cpp
auto data = clipboard::read();
```

---

### clipboard::write(ZStringView data) <small>→ `bool`</small>

Attempts to write data to the system clipboard, returning a `bool` indicating its success.

```cpp
bool success = clipboard::write("my clipboard data");
```

---

# geode::utils::game

Utility functions for interacting with the game.

---

### game::exit(bool saveData) <small>→ `void`</small>

Exits the game, with the option to save data.

```cpp
game::exit(true);
```

---

### game::restart(bool saveData, bool safeMode = false) <small>→ `void`</small>

Restarts the game, with the option to save data from this session, and the option to restart in safe mode.

```cpp
game::restart(true);
game::restart(false, true); // no data saved, and rebooting to safe mode.
```

---

# geode::utils::thread (:thread:)

Various functions for interacting with worker threads.

---

### thread::getName() <small>→ `ZStringView`</small>

Returns the current worker thread's assigned name.

```cpp
log::info("running on thread {}", thread::getName());
```

---

### thread::getDefaultName() <small>→ `std::string`</small>

Returns the default name assigned to the current worker thread.

```cpp
log::info("running on thread with default name {}", thread::getDefaultName());
```
---

### thread::setName(std::string name) <small>→ `void`</small>

Sets the name of the current worker thread.

```cpp
thread::setName("my thread");
```


---
# geode::utils::string

Provides useful functions for manipulating strings.

> :information_source: Some of these functions have variants suffixed with `IP`, being short for **in-place**. Modifications to the string will be done directly on the string supplied rather than returning a separate one with the modification applied.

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

Returns true if `str` ends with `prefix`.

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

# ColorProvider

The `ColorProvider` is a shared collection of named colors. It lets texture packs and themes change colors that a mod would otherwise hardcode. Other mods, and GD itself, usually hardcode UI colors. Registering them here allows texture packs to override them without requiring any special logic to do so.

Most of the functions shown below also have equivalents for working with `ccColor3B` objects.

> :information_source: Like `_spr`, `_cc3b` and `_cc4b` can be used to add your mod's identifier to your own registered colors' IDs. This is highly recommended.

---

### ColorProvider::get() <small>→ `ColorProvider*`</small>

Returns the `ColorProvider` shared instance.

```cpp
auto* provider = ColorProvider::get();
```

---

### ColorProvider::define(std::string id, ccColor4B const& color) <small>→ `ccColor4B`</small>

Registers the given color under the given ID. If a color under the given ID already exists, it does nothing.

```cpp
ColorProvider::get()->define("my-color"_cc4b, ccColor4B {255, 170, 0, 50});
```

> :information_source: There is an overload of this function that accepts `ccColor3B` and assumes an alpha of 255.
---
### ColorProvider::color(std::string_view id) <small>→ `ccColor4B`</small>

Returns the stored color associated with `id`, if present.

```cpp
auto color = ColorProvider::get()->color("my-color"_cc4b);
```

---

### ColorProvider::override(std::string id, ccColor4B const& color) <small>→ `ccColor4B`</small> 

Overrides the color associated with `id`. It does not delete it.

```cpp
ColorProvider::get()->override("my-color"_cc4b, ccColor4B {255, 170, 0, 150});
```

---

### ColorProvider::reset(std::string id) <small>→ `ccColor4B`</small>

Removes the override present for the color associated with `id`, restoring the original.

```cpp
ColorProvider::get()->reset("my-awesome-color"_cc4b);
```

---

# geode::utils::permission

These revolve around requesting OS permissions to perform specific actions.

Right now, Geode only provides APIs to check and request three permissions, being:
- Read all files, allowing access to files on the device that aren't owned by Geode or needed for it to run (`ReadAllFiles`)
- Record audio through the microphone (`RecordAudio`)
- Access the local network (`AccessLocalNetwork`)

> :information_source: `AccessLocalNetwork` represents the "Access nearby devices" permission on Android 16+.

---

### permission::getPermissionStatus(Permission permission) <small>→ `bool`</small>

Checks if the given permission has been granted to Geode.

```cpp
bool canReadAllFiles = permission::getPermissionStatus(Permission::ReadAllFiles);
```
---

### permission::requestPermission(Permission permission, geode::Function<void(bool)> callback) <small>→ `void`</small>

Prompts for the given permission to be granted, taking a callback function to run once the prompt has finished. This callback takes a `bool`, indicating whether the permission was granted.

```cpp
permission::requestPermission(Permission::ReadAllFiles, [](bool granted) -> void {
    if (granted)
        log::info("ReadAllFiles was granted!");
});
```

> :information_source: On Windows and macOS, all of these permissions will always be true unless they have been specifically restricted. On Android, they must always be granted manually by the user, and on iOS, only `RecordAudio` can be granted.

---

```cpp
auto status = permission::getPermissionStatus(Permission::ReadAllFiles);
permission::requestPermission(Permission::ReadAllFiles);
```

---

# Abortion

Utility functions for terminating the game if it hits an invalid state. Try to avoid these unless absolutely necessary.

---
### utils::terminate(ZStringView reason) <small>→ `void`</small>

Causes a crash for the specified reason. Do not use unless absolutely necessary.

```cpp
geode::utils::terminate("the game has entered an unrecoverable state.");
```

---
### utils::unreachable(ZStringView reason = "") <small>→ `void`</small>

Used for when unreachable code is executed, hence indicating an illegal state has been entered. Calls `terminate` internally.

```cpp
utils::unreachable("unreachable code has been executed!");
utils::unreachable(); // default message
```

> :warning: `utils::unreachable` has been superseded by `std::unreachable` in C++23, which should be used instead.

---

# geode::utils::web

These are a set of tools designed to allow you to create, send and receive web requests easily and efficiently from within your mod.

See [Web Requests](/tutorials/fetch).

---

# ObjcHook

`ObjcHook` is a class used to place hooks on Objective-C functions. They are only necessary on Apple-based operating systems, where some of the root application logic is written in Objective-C. Windows and Android will both error with "Wrong platform" when you attempt to use this.

> :information_source: Most developers will never need to use these systems. If you think you might, double check, and make sure that this really is the best way to accomplish your goal. 

Hooks take a similar form to [manual hooks](/tutorials/manualhooks), where you write an explicit detour elsewhere in your codebase.

---
### ObjcHook::create(char const* className, char const* selectorName, Func function, HookMetadata metadata = HookMetadata()) <small>→ `Result<std::shared_ptr<Hook>>`</small>

Creates a new hook on the given Objective-C function, as shown in the example below.

---

### Example
```cpp
#ifdef GEODE_IS_MACOS
#include <Geode/utils/ObjcHook.hpp>
#include <objc/message.hpp>

void gameDidSaveHook(id self, SEL sel) {
    // your hook code...
    
    // here, we'll call the original by dispatching the message again.
    reinterpret_cast<void(*)(id, SEL)>(objc_msgSend)(self, sel);
}

$execute {
    if (auto hook = ObjcHook::create("AppController", "gameDidSave", &gameDidSaveHook)) {
        (void)Mod::get()->claimHook(hook.unwrap());
    }
}

#endif
```

---

# Tasks

Tasks were removed in Geode v5. Use the [Async API](/tutorials/async) instead.

---

# geode::utils::cocos and related

Geode has many utilities for interfacing with the cocos2d-x engine and its nodes.

---

## geode::Ref\<T\>

`geode::Ref<T>` will ensure that the referenced object **will not be cleaned up so long as the reference lives, provided no other code manually releases it.** You can think of it like an `std::shared_ptr<T>`, but for cocos-derived classes.
It increments the internal reference counter on creation, and decrements it on deletion.

---
### geode::Ref\<T\>::data() <small>→ `T*`</small>

Returns a pointer to the underlying managed object.

```cpp
geode::Ref<CCNode> myNode = //...
CCNode* managedObject = myNode.data();
```
---

### geode::Ref\<T\>::swap(T* other) <small>→ `void`</small>

Swaps the underlying managed object with the one given. The object currently being retained will have `release` called on it, and the new object to be retained will have `retain` called on it.

```cpp
Ref<CCNode> nodeOne;
CCNode* nodeTwo = //...
nodeOne.swap(nodeTwo);
```

---

### geode::Ref\<T\>::take() <small>→ `T*`</small>

Takes the underlying object from the `Ref` without releasing it, leaving the `Ref` empty, and making you responsible for releasing the object manually.

```cpp
Ref<CCNode> nodeOne;
CCNode* node = nodeOne.take();

// we must do this once we are done to prevent a memory leak.
node->release();
```

---
## geode::WeakRef\<T\>

`geode::WeakRef<T>` is similar to a `geode::Ref<T>`, except it doesn't stop the object from being destroyed. It's like an `std::weak_ptr<T>` for cocos-derived classes.

---

### geode::WeakRef\<T\>::lock() <small>→ `Ref<T>`</small>

"Locks" the referenced object, returning a `geode::Ref` to it. Prevents it from being destroyed so long as the returned `Ref` is still alive.

```cpp
WeakRef<CCNode> myNodeWeak;

if (auto myNode = myNodeWeak.lock()) {
    //myNode will persist in here.
}
```

---

### geode::WeakRef\<T\>::swap() <small>→ `void`</small>

Identical to `Ref<T>::swap()`.

---

### geode::WeakRef\<T\>::valid() <small>→ `bool`</small>

Checks whether the `WeakRef` points to a valid object (i.e. if the object pointed to is still alive)

```cpp
WeakRef<CCNode> myNode;

//later...
if (myNode.valid()) {
    // myNode is still alive
}
```
---
# EventListenerNode

An `EventListenerNode` allows you to essentially tie the lifetime of an event listener to the lifetime of a `CCNode`. It's a class derived from a `CCNode` that stores an event's `ListenerHandle` internally.

---

### EventListenerNode::create(ListenerHandle&& handle) <small>→ `EventListenerNode*`</small>

Creates an `EventListenerNode` with the given `ListenerHandle`, and autoreleases it.

```cpp
auto* node = EventListenerNode::create(
    MyEvent.listen([](/* event args */) {
        //...
    })
);
```

---

### EventListenerNode::create(Event event, Callback&& callback, int priority) <small>→ `EventListenerNode*`</small>

Like the previous overload, except it takes the given event and calls `.listen()` on it for you, and allows you to place a priority on your callback.

```cpp
auto* node = EventListenerNode::create(myEvent, 
    [](/* event args */) {
        //...
    }, 1
);
```

---

# ObjWrapper

A class that wraps a GD object. It allows you to tie data to an object that you would otherwise have to create an entire derived class for yourself.

---

### ObjWrapper\<T\>::create(T const& value) <small>→ `ObjWrapper*`</small>
Also takes `T&& value`.

Creates an `ObjWrapper` from the given value and autoreleases it.

```cpp
// for some button btn
btn->setUserObject(ObjWrapper<int>::create(5));
```
---

### ObjWrapper\<T\>::GetValue() <small>→ `T&`</small>

Returns a reference to the stored value.

```cpp
auto& val = myWrapper->getValue();
```
---

### ObjWrapper\<T\>::SetValue(T&& value) <small>→ `void`</small>

Overwrites the stored value.

```cpp
myWrapper->setValue(5);
```
---

# geode::cocos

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

```cpp
// recursively sets the touch priority of the children based on itself
handleTouchPriority(this)
```

---

## Versioning
Geode uses a limited subset of SemVer, being `major.minor.patch` with optional `-beta.x`, `-alpha.x` and `-prerelease.x` tags.

### VersionInfo
- `VersionInfo(size_t major, size_t minor, size_t patch, std::optional<VersionTag> tag = {})` is a version number, defaulting to `v1.0.0`. It has the methods `getMajor`, `getMinor`, `getPatch` and `getTag` to retrieve the respective information, and has built-in operator overloads for comparisons.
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

---

# Miscellaneous - Other

### SeedValue

GD uses these for random number encoding, etc. You won't need to use them.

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

---

### geode::utils::map

- `contains(std::unordered_map<T, R, H> const& map, FunctionRef<bool(R)> containFunc) -> bool` returns whether any value in the map satisfies the predicate.
- `select(std::unordered_map<T, R, H> const& map, FunctionRef<bool(R)> selectFunc) -> R` returns the first value that satisfies the predicate, or a default-constructed `R` if none match.
- `selectAll(std::unordered_map<T, R, H> const& map, FunctionRef<bool(R)> selectFunc) -> std::vector<R>` returns every value that satisfies the predicate.
- `values(std::unordered_map<T, R, H, K, A> const& map) -> std::vector<R>` returns all the values in the map.
- `keys(std::unordered_map<T, R, H, K, A> const& map) -> std::vector<T>` returns all the keys in the map.
- `remap(std::unordered_map<T1, V1, H1> const& map, Function<std::pair<T2, V2>(std::pair<T1, V1>)> remapFunc) -> std::unordered_map<T2, V2, H2>` converts the map into a new one of a different type. The function is called with each key-value pair and returns the pair to insert into the new map.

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

### Other number and string manipulation
- `toBytes(T const& a) -> ByteVector` copies the raw bytes of any object into a vector. **Use with caution**.
- `getOr(std::variant<Args...> const& variant, T const& defValue) -> T` returns the variant's value if it currently holds a T, and the default otherwise.
- `hash(char const* str) -> unsigned int` is a simple `constexpr` hash of a string, for `switch` statements.
- `numToString(Num num, size_t precision = 0) -> std::string` turns a number into a string. For floats, a precision above 0 gives that many decimal places. Precision is ignored for other types.
- `numToAbbreviatedString(Num num) -> std::string` shortens an integer, so 1253 becomes 1.25K.
- `numFromString<Num>(std::string_view str, int base = 10) -> Result<Num, NumParseError>` parses a number from a string.
- `timePointAsString(std::chrono::system_clock::time_point const& tp) -> std::string` formats a time point as text.