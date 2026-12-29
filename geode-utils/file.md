---
title: File utilities
order: 3
---

# File utilities

`namespace geode::utils::file`

Provides various utilities for interacting with files on the disk.

---
### FileError

A `FileError` is the main error class for failed filesystem operations. It has three types:
- `Unknown`, when the reason for failure is unknown
- `AspError`, when the reason for failure comes from the underlying `asp` function(s) used
- `TemporaryFileError`, when the failure is to do with temporary files

There are two methods you need to know about:
- `value()`, which returns the underlying error enum
- `toString()`, which formats the error as a human-readable string

---

### PickMode

An enum used for file picker functions to determine the type of media that can be picked. Has three options:
- `OpenFile`, to choose a folder to open
- `SaveFile`, to choose a file for you to overwrite later
- `OpenFolder`, to choose a directory to open

---

### Filter

A small nested struct inside `FilePickOptions` (see below). It has two attributes:
- `std::string description`, being the name of the filter.
- `StringSet files`, being the file extensions the filter allows.
---

### FilePickOptions

A small helper struct used to set options for picking files. Has two attributes:
- `std::optional<asp::fs::Path> defaultPath`, being the default path to use if no file/folder was picked.
- `std::vector<Filter> filters`, being the filters to apply to the file pick operation.

---
### Type aliases

- `PickResult` is equivalent to `Result<std::optional<asp::fs::Path>>`.
- `PickManyResult` is equivalent to `Result<std::vector<asp::fs::Path>>`.
- `StringSet` is equivalent to `std::unordered_set<std::string, StringHash, std::equal_to<>>`
- `StringHash` is a small helper struct for hashing strings.

---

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
auto contents = file::readJson("myfile.json");
if (contents.isErr()) {
    log::warn("Failed to read JSON: {}", contents.unwrapErr());
    return;
}

auto json = contents.unwrap();
auto value = json["my-key-one"].asInt();

if (value.isOk()) {
    int val1 = value.unwrap();
}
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
std::array<uint8_t, 3> data {0xFF, 0xCC, 0xAB};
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

### file::openFolder(asp::fs::PathView path) <small>→ `bool`</small>

Opens a file/folder in the system file explorer UI, returning its success.

```cpp
bool didOpen = file::openFolder("myDir/myFolder");
```

---

### file::pick(PickMode mode, FilePickOptions options) <small>→ `arc::Future<PickResult>`</small>

Opens the native file picker to select a file or directory.

```cpp
file::pick(file::PickMode::OpenFolder, myOptions);
```

---

### file::pickMany(FilePickOptions options) <small>→ `arc::Future<PickManyResult>`</small>

Opens the native file picker to select many files and/or directories.

```cpp
file::pick(myOptions);
```

---

## Working with ZIP archives


Alongside providing utilities for interacting with standard files and directories, Geode provides utilities for creating, manipulating, and reading ZIP archives. These come in the form of two classes: `Zip` and `Unzip`.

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
auto result = myZip->addFrom("my-file.txt", "assets");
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
auto data = myZip->getData();

for (auto byte: data) {
    //...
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

if (unzipRes.isOk()) {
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
myUnzip->setProgressCallback([](uint32_t current, uint32_t total) -> void {
    log::info("Extracting: {} of {}", current, total);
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