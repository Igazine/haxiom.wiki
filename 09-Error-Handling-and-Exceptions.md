# Error Handling & Exception Debugging

Host callbacks for runtime errors (`onRuntimeError`), namespace halting, manual script `throw` execution, line/column error coordinates, and visual code pointers.

## Table of Contents

- [1. Callbacks-Based Error Handling & Namespace Halting](#1-callbacks-based-error-handling--namespace-halting)
- [2. Manual `throw` Execution in Guest Scripts](#2-manual-throw-execution-in-guest-scripts)

---

## 1. Callbacks-Based Error Handling & Namespace Halting

Haxiom provides a callbacks-based, unified error handling system that separates compilation issues from execution-phase crashes, allowing hosts to keep their plugin setups stable and responsive.

### Exposing Error Callbacks
Host applications register callbacks to hook into compilation or runtime error events:

```haxe
var engine = new Haxiom();

// Capture syntax errors, static type mismatch, or macro compile errors
engine.onCompilerError = function(e:ScriptException) {
    trace("Script failed to compile: " + e.message);
};

// Capture null pointer exceptions, array out of bounds, or safeguard limit triggers
engine.onRuntimeError = function(e:ScriptException) {
    trace("Script crashed during execution: " + e.formattedStackTrace);
};
```

* **Silent Suppression**: Registering these callbacks automatically suppresses throws, returning `null` from `compile()` or `interpret()` instead of throwing exceptions and crashing the host process.
* **Fault-Tolerant Halting**: When an execution exception triggers `onRuntimeError` inside a package namespace (e.g. `plugin_a`), the engine automatically halts that namespace. Any subsequent calls targeting functions or classes inside `plugin_a` are immediately blocked and return `null` safely. This contains failures but does not make package namespaces security boundaries.

---

---

## 2. Manual `throw` Execution in Guest Scripts

Guest scripts in Haxiom can manually throw exceptions using standard Haxe `throw` statements (e.g. `throw "Error message"`, `throw 404`, or `throw { code: 500, message: "Internal Error" }`).

### 1. In-Script Exception Handling (`try ... catch`)

If a guest script executes a `throw` statement inside a script-level `try ... catch` block, the exception is intercepted directly inside the guest script environment:

```haxiom
try {
    throw "Manual validation error!";
} catch (err:String) {
    trace("Caught inside script: " + err);
}
```
- In **AST Mode**, `Interp` evaluates the thrown expression and matches the script's `catch` type/pattern.
- In **VM Bytecode Mode**, `OP_THROW` pops the thrown value off the stack, looks up the active `try/catch` instruction offset table, and jumps control to the script's `catch` block handler.

### 2. Uncaught Script Throws & Host Wrapping

If a script executes a manual `throw` that is **not caught** within the script (or thrown at top-level), Haxiom intercepts the raw thrown value and automatically packages it into a strongly-typed `haxiom.ScriptException`:

```haxiom
// Uncaught manual throw at script top-level
throw { code: 404, message: "Resource Not Found" };
```

#### What the Host Application Receives:
1. **Raw Object Preservation (`rawValue`)**:
   The exact original thrown value (String, Int, Anonymous Struct, or Class Instance) is accessible on `scriptException.rawValue`:
   ```haxe
   try {
       haxiom.interpret("throw { code: 404, message: 'Resource Not Found' };");
   } catch (e:haxiom.ScriptException) {
       var payload:Dynamic = e.rawValue;
       trace("Original code: " + payload.code); // Output: 404
   }
   ```
2. **Exact Source Location Coordinates & Code Frame**:
   The engine attaches line numbers (`e.line`), column numbers (`e.col`), file name (`e.file`), and a formatted visual code pointer:
   ```
   Runtime Error: { code: 404, message: Resource Not Found } at script:1:1
   >> 1 | throw { code: 404, message: "Resource Not Found" };
        | ^
       at toplevel (script:1:1)
   ```
3. **Guest Call Stack Trace**:
   The exception carries the exact guest call stack leading up to the `throw` statement (`e.callStack`).

### 3. Engine Halting & Error Callbacks

- **With `onRuntimeError` Callback**:
  If the host registered an `engine.onRuntimeError = function(e:ScriptException) { ... }` handler, Haxiom automatically halts the offending script's package namespace (`haxiom.isNamespaceHalted(ns)` becomes `true`), passes `ScriptException` to `onRuntimeError`, and returns `null` from `interpret()`, preventing host process crashes.
- **Without `onRuntimeError` Callback**:
  The `ScriptException` is thrown directly to the host's native `try { ... } catch (e:ScriptException)` block.

---
