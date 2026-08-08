# Best Practices & Security Guidelines

This page summarizes core best practices, architectural patterns, and security guidelines for integrating Haxiom into host applications and writing guest scripts.

## Table of Contents

- [1. Always Capture Compiler and Runtime Errors in Your Host App](#1-always-capture-compiler-and-runtime-errors-in-your-host-app)
- [2. Never Expose Native Host Objects Directly (Use Proxies & HostRef<T>)](#2-never-expose-native-host-objects-directly-use-proxies--hostreft)
- [3. Avoid Abstract Types, Generic Constraints, and Complex Metaprogramming in Guest Scripts](#3-avoid-abstract-types-generic-constraints-and-complex-metaprogramming-in-guest-scripts)
- [4. Set Hard Limits for Memory and Instruction Execution Budgets](#4-set-hard-limits-for-memory-and-instruction-execution-budgets)
- [5. Explicitly Dispose Engines (`engine.dispose()`) to Prevent Memory & Fiber Leaks](#5-explicitly-dispose-engines-enginedispose-to-prevent-memory--fiber-leaks)
- [6. IDE & Language Server (LSP) Autocomplete: `extern` Declarations vs. `#if !haxiom_script`](#6-ide--language-server-lsp-autocomplete-extern-declarations)
- [7. Treat Haxiom Scripts as Modular Extensions, Not Application Runtimes](#7-treat-haxiom-scripts-as-modular-extensions-not-application-runtimes)
- [8. Thread Safety & Multi-Threaded Execution Guidelines](#8-thread-safety--multi-threaded-execution-guidelines)

---

## 1. Always Capture Compiler and Runtime Errors in Your Host App

Host applications should always wrap script compilation and execution in proper exception blocks, as well as register the `onRuntimeError` callback.

### Best Practice Example:
```haxe
var engine = new Haxiom();

// 1. Register global runtime error callback for logging and telemetry
engine.onRuntimeError = function(e:ScriptException) {
    trace('[Haxiom Error] ${e.message} at line ${e.line}, col ${e.column}');
};

// 2. Safe execution wrapping
try {
    engine.interpret(scriptContent);
} catch (e:CompileException) {
    trace('Syntax/Compile Error: ${e.message} (Line ${e.line}, Col ${e.column})');
} catch (e:ScriptException) {
    trace('Runtime Script Error: ${e.message}');
} catch (e:Dynamic) {
    trace('Unexpected Error: ${e}');
}
```

---

---

## 2. Never Expose Native Host Objects Directly (Use Proxies & HostRef<T>)

Exposing raw native host objects (e.g. OpenFL `Sprite`, Feathers UI components, or application singletons) directly to guest scripts allows scripts to walk property chains (such as `.parent.stage.mainApp`) and potentially escape the sandbox.

### Best Practice Solutions:

1. **Proxy Objects**: Wrap native host objects in lightweight anonymous structures or proxy wrappers that expose only specific, whitelisted methods and fields.
2. **Opaque Handles (`haxiom.HostRef<T>`)**: When a guest script needs to hold onto a host instance without accessing its internal fields or methods directly, wrap it inside `haxiom.HostRef.wrap(hostInstance)`. The handle is 100% un-spoofable and prevents guest scripts from inspecting or mutating internal state.

---

---

## 3. Avoid Abstract Types, Generic Constraints, and Complex Metaprogramming in Guest Scripts

While Haxiom supports basic Haxe abstract types and generic structures, Haxe abstracts, operator overloads, and generic type constraints are primarily compile-time Haxe features.

### Best Practice Guidelines:
* **Prefer Primitive & Core Types**: Use standard Haxe types (`Int`, `Float`, `String`, `Bool`, `Array`, `Map`), classes, interfaces, and anonymous structures inside guest scripts.
* **Keep Scripts Simple**: Avoid declaring complex custom `abstract` types with implicit `from`/`to` casts or operator overloads inside guest scripts. Perform complex type conversions on the Host side whenever possible.

---

---

## 4. Set Hard Limits for Memory and Instruction Execution Budgets

When executing user-authored or untrusted scripts, always enforce execution budgets to prevent infinite loops (`while(true) {}`) or runaway allocations from freezing or crashing the host process.

```haxe
var engine = new Haxiom();
engine.maxInstructions = 1000000; // Limit execution to 1,000,000 instructions
engine.maxMemory = 500000;         // Limit memory to 500,000 logical allocation units
engine.maxPersistedBytes = 16 * 1024 * 1024; // Limit encoded and decoded AST/HXBC data
engine.maxPersistedDepth = 256;     // Limit portable AST JSON nesting
```

---

---

## 5. Explicitly Dispose Engines (`engine.dispose()`) to Prevent Memory & Fiber Leaks

Ongoing loops, active timers, cooperative fibers (`VMFiber`), and registered namespace listeners will **only be garbage-collected if `engine.dispose()` is explicitly called**.

```haxe
// When unloading a plugin, destroying a scene, or hot-reloading:
engine.dispose();
```

---

---

## 6. IDE & Language Server (LSP) Autocomplete: `extern` Declarations

To enable full Haxe Language Server (LSP) autocomplete, inline hover docs, and type-checking in VS Code without red squiggles, use `extern` class declarations:

### Native `extern` Surface Declarations (Recommended)

Haxiom natively supports `extern class` and `extern` class member declarations. Externs produce **zero bytecode instructions** at runtime while providing the Haxe Language Server with complete type signatures for autocompletion:

```haxe
// Native Haxiom extern declaration (LSP-safe, zero VM bytecode produced)
extern class HostRenderer {
    static var drawCount:Int;
    static function render(entityId:Int, x:Float, y:Float):Void;
}

class MainScript {
    static public function main():Void {
        // Full autocompletion, hover docs, and type checking in your IDE!
        HostRenderer.render(101, 12.5, 45.0);
    }
}
```

---

---

## 7. Treat Haxiom Scripts as Modular Extensions, Not Application Runtimes

Haxiom scripts (and compiled `.hxbc` bytecode payloads) should always be treated as **modular extensions** that build on top of, and extend, your core host application rather than monolithic applications that attempt to replace host runtimes.

### Key Architectural Guidelines:

* **Modular Script Design**: A Haxiom module should extend host functionality (e.g., game rules, custom entity behaviors, level logic, or UI plugin components) rather than replacing the host app or redefining its core runtime logic. Platform-agnostic modules can easily be shared across host applications, operating systems, and target platforms to provide a consistent user experience.
* **Preserve Platform Independence**: Avoid bundling target-specific host functionality (such as direct `sys.FileSystem` or `sys.io.File` access, network functions, such as socket intialization) directly inside guest scripts. Doing so can break the Virtual Machine on targets like Web Browsers (JavaScript/Wasm) or mobile platforms.
* **Respect Framework Lifecycles**: Application frameworks (such as OpenFL, Lime, or Feathers UI) feature their own specialized application bootstrapping processes. For example, an OpenFL application relies on a `project.xml` manifest, window setup, hardware initialization, and platform-specific event loops. While it is technically possible to register framework types inside Haxiom, guest scripts should **never** attempt to bootstrap the entire framework or manage core event loops directly. Looking at OpenFL's API, playing a sound, or creating a new window in an OpenFL app might look the same on all supported platforms, but it's only the surface - deep below the public-facing APIs there's always much more happening, that's directly tied to the actual platform the app is running on.
* **Host-First Initialization**: Perform all environment setup, framework bootstrapping, and window creation on the Host side. Expose clean, high-level hooks, event callbacks, or plugin contracts to guest scripts.
* **Develop Plugin Hosts with Extra Care**: Create separate Haxiom instances and sandboxes (whitelists) for your core modules and for 3rd-party plugins. Consider creating individual, independent Haxiom instances for untrusted modules that can run in custom sandboxes. Share only safe, secure, and sandboxed APIs with 3rd-party modules (eg. a `PluginHost.createTextArea()` API endpoint can create several thousand TextArea instances in the host app, while a `PluginHost.setText(component:HostRef<TextArea>, value:String)` function only changes the content of a single, shared TextArea instance). Consider creating separate, permission-based logic (APIs, sandboxes, whitelists, etc) for UI plugins, database modules, etc. Always escape strings, implement proper safeguards in your public API.

---

---

## 8. Thread Safety & Multi-Threaded Execution Guidelines

When embedding Haxiom inside multi-threaded host applications (e.g., multi-core game engines, background worker threads, or server clusters), it is important to understand Haxiom's concurrency model.

### Key Concurrency Principles:

* **Target Thread Environment Inheritance**: Haxiom by nature inherits the threading model of the target platform and host application. It is the host developer's responsibility to ensure that any host-exposed callbacks or FFI methods invoked by guest scripts are thread-safe.
* **Zero Engine-Internal Synchronization**: The Haxiom engine is **lock-free and un-synchronized by default**. It does not spawn background OS threads on its own, nor does it use internal synchronization primitives (`Mutex`, `Condition`, `Semaphore`, `Lock`). Concurrent access to a *single* Haxiom engine instance across multiple host worker threads requires host-side synchronization locks to avoid race conditions.
* **Isolated Instance Architecture (Shared-Nothing Parallelism)**: Each `Haxiom` instance maintains its own completely isolated execution environment (VM stack, heap allocations, fiber scheduler, and scope tables). Guest scripts inside an instance run entirely separately in their own virtual space.
* **Recommended Parallel Pattern**: Instantiating separate `Haxiom` engine instances on dedicated host worker threads is **100% thread-safe and highly encouraged**. Running one Haxiom engine per worker thread provides zero-lock concurrency and yields substantial performance gains for parallel entity processing, background simulation steps, multi-faceted plugin hosts, or multi-tenant server tasks.
