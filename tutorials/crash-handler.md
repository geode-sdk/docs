# Crash handler integration

Since v6.2.0, Geode now uses our internal [crashy](https://github.com/geode-sdk/crashy) library for crash handling. Besides just fixing some long-standing issues with crashlogs (inconsistencies between platforms, no crashlog on stack overflow), this refactor had another important goal: **make crash handler more configurable**.

## Stack overflow handling

Previously, recursion or the presence of massive stack variables would cause a stack overflow, and lead to the game silently exiting on all platforms. The refactor addressed this issue, and such crashes *should* usually lead to a crashlog being presented like usual. There are two exceptions:

* Wine currently has a bug with stack overflow handling, so the handler sometimes fails in Wine/Proton
* If you're utilizing multithreading in your mod, you should know that stack overflow crashes that happen outside of main thread may not be handled by default unless you enable a handler for that thread. See [this part](https://github.com/geode-sdk/crashy#stack-overflows) of crashy readme for how to do it.

## Info providers

The `InfoProvider` class allows you to add a hook to the crash handler to dynamically add information to the crash report. This can be very useful for example for mod menus to add a list of enabled hacks or settings, which may help in debugging the crash:

```cpp
struct MyProvider : crashy::InfoProvider {
    void provide(crashy::CrashContext& ctx, crashy::ReportBuilder& builder) override {
        builder.addSection(
            crashy::SectionOrder::Exception + 10, // put it after exception info and before stack trace
            "AwesomeMod info",
            "Hacks enabled: 3\nVibes: passed\n"
        );
    }
};

$on_mod(Loaded) {
    auto handler = crashy::CrashHandler::get();
    handler->addInfoProvider(new MyProvider());
}
```

The crash handler will invoke your provider and your section will appear in the crash report:
```
=== Exception Information ===
Faulty Module: Z:\home\dankpc\gd\main\Geode.dll
Instruction Address: 0x6f83acd02bb1 (Geode.dll + 0x752bb1)
Exception Code: 0x0 (User Exception)
Crashed thread: Main
Exception Detail: We ran into a fatal error!

=== AwesomeMod info ===
Hacks enabled: 3
Vibes: passed

=== Stack trace ===
...
```

## Sinks

If you want to hook into the very last part of crash processing and look at the complete crash report, you can create a custom sink. Geode itself already provides a sink that saves the crashlog file (and on Windows, one that shows a crash window), and you can add custom sinks easily:

```cpp
struct MySink : crashy::Sink {
    void process(crashy::CrashReport& report) override {
        // From here you can do many things, such as:
        // Get the report as a complete string (most straightforward)
        std::string_view str = report.toString();

        // Iterate over the text of sections manually
        for (auto& s : report.sections()) {
            // s.body, s.title ...
        }

        // Or even read the values of the crash context directly
        auto& ctx = report.context();
        // ctx.exception.kind, ctx.crashTime, ctx.frames, ...
    }
};

$on_mod(Loaded) {
    auto handler = crashy::CrashHandler::get();
    handler->addSink(new MySink());
}
```

Be advised that it's not recommended to do any risky actions in a sink (or any other providers for that matter). Quickly saving a text file to a disk is generally okay, but making network requests in the same process that just crashed can be problematic.

## Triggering crashes

The `<Geode/utils/terminate.hpp>` header still works like previously, as a proxy for `crashy::triggerCrash` that can still be used:

```cpp
#include <Geode/utils/terminate.hpp>

void doCrash() {
    geode::utils::terminate("We ran into a fatal error!");
}
```

This will trigger a crash, show your custom message and which mod triggered the crash, similar to this:

```
=== Exception Information ===
Faulty Module: C:/Program Files (x86)/Steam/steamapps/common/Geometry Dash/Geode.dll
Instruction Address: 0x6f214ac52bb1 (Geode.dll + 0x752bb1)
Exception Code: 0x4000 (User Exception)
Crashed thread: Main
Exception Detail: A mod has deliberately asked the game to crash.
Reason: We ran into a fatal error!
Faulty Mod: Blaze v1.0.0 (dankmeme.blaze)
```

If you want full control, you can use that function directly:

```cpp
#include <crashy/CrashHandler.hpp>

// Custom exception code, prefer to make it random and unique
// Optional, but can be set to handle in an exception classifier
static constexpr uint32_t MY_CODE = 0x3fafe88d;

void doCrash() {
    crashy::triggerCrash({
        .message = "We ran into a fatal error!",
        .userData = /* custom data pointer you can set, or leave as null */,
        .code = MY_CODE,
    });
}
```

This allows you to make a custom exception classifier and add more information to the report:
```cpp
struct MyClassifier : crashy::ExceptionClassifier {
    bool classify(crashy::CrashContext& ctx, crashy::ExceptionInfo& info) override {
        // Ensure this is our custom exception
        if (info.kind != crashy::ExceptionKind::User || info.nativeCode != MY_CODE) {
            return false;
        }

        // ctx.exceptionDescription currently holds the message that was passed, and here we can dynamically enhance it with some data
        ctx.exceptionDescription = fmt::format(
            "We decided to crash: {}",
            ctx.exceptionDescription
        );

        // Return `true` if you want to stop other classifiers from running
        return true;
    }
};

$on_mod(Loaded) {
    auto handler = crashy::CrashHandler::get();
    handler->addExceptionClassifier(new MyClassifier());
}
```

This will present a crashlog similar to this:
```
=== Exception Information ===
Faulty Module: C:/Program Files (x86)/Steam/steamapps/common/Geometry Dash/Geode.dll
Instruction Address: 0x6fcb68012bb1 (Geode.dll + 0x752bb1)
Exception Code: 0x3fafe88d (User Exception)
Crashed thread: Main
Exception Detail: We decided to crash: We ran into a fatal error!
```

## Other extensions

Besides the aforementioned ones, crashy has some other extension points like `Symbolizer`, `PreCaptureHook` and `ImageClassifier` which are more niche but could still be useful for some. We recommend you check the documentation comments in these classes to figure out how they work, in case you need them.
