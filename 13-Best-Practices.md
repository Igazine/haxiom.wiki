# Best Practices & Security Guidelines

This page summarizes core best practices, architectural patterns, and security guidelines for integrating Haxiom into host applications and writing guest scripts.

## Table of Contents

- [1. Always Capture Compiler and Runtime Errors in Your Host App](#1-always-capture-compiler-and-runtime-errors-in-your-host-app)
- [2. Never Expose Native Host Objects Directly (Use Proxies & HostRef<T>)](#2-never-expose-native-host-objects-directly-use-proxies--hostreft)
- [3. Avoid Abstract Types, Generic Constraints, and Complex Metaprogramming in Guest Scripts](#3-avoid-abstract-types-generic-constraints-and-complex-metaprogramming-in-guest-scripts)
- [4. Set Hard Limits for Memory and Instruction Execution Budgets](#4-set-hard-limits-for-memory-and-instruction-execution-budgets)
- [5. Explicitly Dispose Engines (`engine.dispose()`) to Prevent Memory & Fiber Leaks](#5-explicitly-dispose-engines-enginedispose-to-prevent-memory--fiber-leaks)
- [6. Use `#if !haxiom_script` Dummy Scopes for IDE Auto-Complete](#6-use-if-haxiom_script-dummy-scopes-for-ide-auto-complete)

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

## 6. Use `#if !haxiom_script` Dummy Scopes for IDE Auto-Complete

To enable full Haxe Language Server (LSP) autocomplete, type checking, and inline diagnostics in VS Code without red squiggles or compilation errors, use Haxiom's preprocessor flag:

```haxe
#if !haxiom_script
// Dummy mock context for local IDE Language Server
class ScriptContext {
    public static var container:Dynamic;
}
#end

class MainScript {
    static public function main() {
        trace("Container: " + ScriptContext.container);
    }
}
```
