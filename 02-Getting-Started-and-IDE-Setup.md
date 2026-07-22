# Getting Started & IDE Integration

Setup instructions, IDE-friendly host interop (`extern` declarations & `#if !haxiom_script`), entry points (`main()`), static scoping, instance reusability, and calling script methods from host code.

## Table of Contents

- [1. IDE-Friendly Host Interop (`extern` declarations & `#if !haxiom_script`)](#1-ide-friendly-host-interop-extern-declarations--if-haxiom_script)
- [2. Automatic Entry Point Execution (`main()`)](#2-automatic-entry-point-execution-main)
- [3. Implicit Static Scoping inside Static Methods](#3-implicit-static-scoping-inside-static-methods)
- [4. Sequential Execution vs Clean Slate (Instance Reusability)](#4-sequential-execution-vs-clean-slate-instance-reusability)
- [5. Calling Script Functions and Methods Directly from the Host](#5-calling-script-functions-and-methods-directly-from-the-host)

---

## 1. IDE-Friendly Host Interop (`extern` declarations & `#if !haxiom_script`)

### The Challenge
When scripts live outside the host's classpath or reference host-provided APIs, referencing undeclared symbols directly produces compilation errors and red squiggles in IDEs and the Haxe Language Server (LSP).

### The Solutions

#### Approach 1: Native `extern` Surface Declarations (Recommended)
Declare `extern class` or `extern` static methods directly inside guest scripts. Extern declarations provide 100% native IDE autocompletion and type checking without generating VM bytecode or needing preprocessor conditionals:

```haxe
extern class HostRenderer {
    static function render(id:Int, x:Float, y:Float):Void;
}

class Demo {
    static public function main() {
        HostRenderer.render(1, 10.0, 20.0);
    }
}
```

#### Approach 2: Preprocessor Dummy Scopes (`#if !haxiom_script`)
Use Haxiom's runtime preprocessor flag `haxiom_script` to hide dummy declarations from the runtime interpreter while exposing them to the local IDE compilation context:

```haxe
#if !haxiom_script
class ScriptContext {
    public static var container:Dynamic;
}
#end

class Demo {
    static public function main() {
        trace("Main container: " + ScriptContext.container);
    }
}
```

#### Host Code:
```haxe
var haxiom = new Haxiom();
// Expose the container as a field of the global 'ScriptContext' object
haxiom.setGlobal("ScriptContext", {
    container: myVisualContainer
});
haxiom.interpret(scriptContent);
```

### IDE and LSP Autocomplete Setup Guidelines

To ensure a seamless development experience for guest scripts (including autocomplete, type check verification, and Haxe Language Server (LSP) diagnostics without errors or red squiggles):

* **Include the Haxelib**: It is **highly recommended** to include the `haxiom` haxelib directly in your development/project build file (e.g. your `.hxml` project configuration or the `<haxelib name="haxiom" />` entry for OpenFL/Lime projects).
* **Global Engine Types**: A global `HaxiomHost` class (along with other core types like `haxiom.guest.Future`) is available inside guest scripts. These types are only recognized and auto-completed by the IDE if the `haxiom` library is active in the IDE's classpath context.
* **SDK Distribution for Modding / Plugins**: If scripts are authored by third-party users who do not have access to the full `haxiom` library, the Host application developer should distribute lightweight stub classes (e.g., a mock `haxiom/guest/HaxiomHost.hx` declaring `public static function await<T>(future:Future<T>):T`) in their public plugin SDK to satisfy the guest IDE's compiler.

---

---

## 2. Automatic Entry Point Execution (`main()`)

### The Challenge
Haxe scripts in Haxiom traditionally execute as flat files with top-level expressions. However, standard Haxe requires all code to reside within a class, starting with a `static public function main()`. Flat code outside of class blocks causes standard Haxe parsers to flag syntax errors.

### The Solution
Write the script as a valid standard Haxe file defining a class with a static `main()` method. At parse time, Haxiom's preprocessor (`appendMainCallIfPresent`) detects the class, checks if it defines a static `main()`, and automatically appends a call to `mainClass.main()` to the compiled AST block if no call was explicitly written.

#### Valid Script Format:
```haxe
class MyScript {
    static public function main() {
        trace("Hello from script entry point!");
    }
}
```

---

---

## 3. Implicit Static Scoping inside Static Methods

### The Challenge
Inside a class's static methods (like `main()`), Haxe permits referencing static class fields and methods directly without prefixing them with the class name (e.g. referencing `ran` instead of `MyScript.ran`).
When Haxiom evaluates these methods, `currentThis` is set to the class descriptor (`HaxiomClass`) rather than an instance. Assumptions that `currentThis` is always a `HaxiomInstance` will fail lookup, causing static variable reads/writes to fallback to the local method scope or throw exceptions.

### The Solution
Both the AST Interpreter and Bytecode VM handle static scoping rules:
* **Interpreter (`Interp.hx`)**: In `EIdent` and `EAssign` cases, if `currentThis` is a `HaxiomClass`, check if the target identifier is declared as a static field or static method on that class. If so, read/write/bind to the class's `staticFields` map.
* **Bytecode VM (`VM.hx`)**: In `OP_GET_VAR` and `OP_SET_VAR` opcodes, if `interp.currentThis` is a `HaxiomClass` object, verify if the symbol is a static member and read/write to `staticFields` instead of falling back to scope variable lookups.

---

### The Challenge
Standard Haxe `trace` is a compiler-macro accepting multiple arguments (e.g. `trace("Coordinates: ", x, y)`).

### The Solution
Haxiom's runtime environment registers `trace` using `Reflect.makeVarArgs`, allowing it to capture an undefined/arbitrary number of arguments. It joins their string representations together into a single comma-separated string, forwarding the output to `haxe.Log.trace`.

Passing multiple arguments works natively out of the box:
```haxe
trace("Coordinates: ", x, y); // Logs: Coordinates: 10, 20
```

---

---

## 4. Sequential Execution vs Clean Slate (Instance Reusability)

### The Mechanism
Haxiom supports reusing a single `Haxiom` instance sequentially to interpret/execute multiple scripts. 
* **State Retention**: The internal `interp.globals` map is preserved across sequential calls to `interpret()` or `execute()`.
* **Declared Types/Variables Persistence**: Any class definition, variable, or FFI registration (`engine.registerClass`) declared in script A is preserved and accessible to script B run on the exact same `Haxiom` instance.
* **GC Efficiency**: Reusing a single instance avoids allocating fresh scopes, class lists, and parser states, while utilizing the compiled AST caches.

### Best Practices

#### When to Reuse a Single Instance
Use a single sequential instance when:
1. You have a modular structure (e.g. Script A acts as a library/setup module, and Script B is the behavior runner using functions defined in Script A).
2. You want to register FFI mappings and classes only once during initialization to save CPU cycles.

#### When to Create a New Instance (Clean Slate)
Instantiate a new `Haxiom` object every time you run a script when:
1. You want absolute isolation between script runs (preventing global variable collisions or class redefinition errors).
2. You are executing sandboxed scripts from untrusted or unrelated guest sources.
3. You want a simple way to garbage collect all script state (nullifying the `Haxiom` instance garbage collects all VM/Interpreter references).
4. **Explicit Resource & Timer Disposal (`engine.dispose()`)**: If a script initiated active loops, background timers (`haxe.Timer`), or async fiber callbacks, host event loops will hold active references to them. You must explicitly call `engine.dispose()` to unbind timers/fibers, halt callbacks, and allow the host GC to clean up the engine state completely.

---

---

## 5. Calling Script Functions and Methods Directly from the Host

### `Haxiom.interpret()` vs `Haxiom.execute()`

* **`interpret(source:String, ?onDone:T->Void)`**: Compiles, parses, preprocesses, and evaluates a raw script string from scratch. It is the main entry point for running a source code string.
* **`execute(ast:haxiom.AST.Expr)`**: Executes a pre-compiled Haxiom AST (`haxiom.AST.Expr`) directly (either by evaluating the nodes recursively or compiling them to VM bytecode chunks). It is called internally by `interpret()`.

### Invoking Script Methods from Haxe Code

When you interpret class/function definitions, they are registered within the engine's globals. Rather than parsing strings every time you want to invoke a function or method, you can resolve the function closure once and call it directly from Haxe code.

#### Automatic Closure Wrapping
Haxiom automatically wraps guest-defined functions and methods into standard Haxe closure signatures. Functions with up to 4 arguments are wrapped as direct positional parameter closures (e.g. `(a, b) -> Dynamic`), while functions with 5 or more arguments utilize `Reflect.makeVarArgs`. Consequently, you can invoke them directly from the host using standard Haxe method calling syntax (`func(arg1, arg2)`) regardless of the number of arguments.

#### Implementation Workflow:
1. **Load and Run Definitions**: Run the script's AST/source containing class declarations once. This registers them in the globals but does not execute method bodies.
2. **Retrieve Closure**: Use `engine.interpret("ClassName.methodName")` to get the bound method closure from the interpreter.
3. **Invoke Directly**: Cast the closure to `Dynamic` and execute it as a regular Haxe function.
4. **Instance Methods**: Instantiate the class using `engine.interpret("new ClassName()")` and register the instance via `engine.setGlobal("myInst", inst)` to resolve and extract bound instance closures (e.g. `engine.interpret("myInst.myMethod")`).

#### Example Integration Code:
```haxe
var engine = new Haxiom();
engine.useVM = true;

// Load script definitions
var script = "
    class Calculator {
        static public function multiply(a:Int, b:Int):Int {
            return a * b;
        }
        public function add(a:Int, b:Int):Int {
            return a + b;
        }
    }
";
engine.interpret(script);

// Retrieve and execute static method
var multiplyFunc:Dynamic = engine.interpret("Calculator.multiply");
var result:Int = multiplyFunc(6, 7); 
trace(result); // Outputs: 42

// Instantiate class and register as a global
var inst:Dynamic = engine.interpret("new Calculator()");
engine.setGlobal("myInst", inst);

// Retrieve and execute instance method
var boundAddFunc:Dynamic = engine.interpret("myInst.add");
var instanceResult:Int = boundAddFunc(15, 25);
trace(instanceResult); // Outputs: 40
```

---