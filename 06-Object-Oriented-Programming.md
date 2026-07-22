# Object-Oriented Programming (OOP)

OOP features in Haxiom: method overrides (`override`), abstract classes and methods, function binding (`.bind()`), and native integration rules.

## Table of Contents

- [1. Native Integration Rules & Framework Limitations](#1-native-integration-rules--framework-limitations)
- [2. Method Overrides (`override` keyword)](#2-method-overrides-override-keyword)
- [3. Abstract Classes and Methods](#3-abstract-classes-and-methods)
- [4. Function Binding (`.bind()`)](#4-function-binding-bind)

---

## 1. Native Integration Rules & Framework Limitations

Haxiom is designed as a platform-agnostic, sandboxed scripting engine. To integrate it successfully into larger Haxe-based systems, you must understand how to navigate target compilation optimizations and external framework boundaries.

### A. Target-Agnostic Philosophy & Framework Warnings

* **Target-Agnostic Logic**: Haxiom is ideal for writing game rules, state systems, plugin behaviors, custom configurations, and orchestrating animations.
* **Avoid Heavy visual bindings**: We highly discourage registering massive, target-dependent frameworks (such as the entirety of OpenFL, Lime, or Feathers UI) directly into Haxiom. These frameworks feature heavy platform-specific bindings, native rendering loops, and deep target-specific dependencies. Attempting to expose their entire class hierarchies via FFI can lead to massive executable sizes, performance penalties, and complex target compilation issues.
* **Prefer Minimal Interface Layers**: Instead of exposing whole native display objects, design clean, minimal API adapter layers (e.g., exposing custom script-safe controller actions or view models) and delegate back to the host framework.

### B. Navigating Dead Code Elimination (DCE)

Haxe uses Dead Code Elimination (DCE) to strip classes and methods that are not explicitly referenced at host compile-time. Because guest scripts are parsed/loaded at runtime, the compiler cannot automatically detect that a class or method is needed by a script.

* **Single Type Preservation**: Annotate specific native types or fields with `@:keep` in the host application to protect them from DCE.
* **Full Namespace Preservation**: If you need to keep an entire framework package/namespace available, use Haxe's compiler-initialization macros in your command line or `.hxml` setup:
  ```bash
  --macro include("openfl.events", true)
  ```
  *(The `true` argument ensures the package is traversed recursively).*
* **Compiler DCE Bypass**: If binary size is not a constraint, you can disable DCE completely using the `-dce no` compiler flag.

### C. Resolution of `static inline` Variable Erasure

In Haxe, `static inline` variables (such as event constants `MouseEvent.CLICK` or `TriggerEvent.TRIGGER`) are evaluated by the Haxe compiler and replaced by their literal values directly at call sites during compile-time. Consequently, the Haxe runtime does not register these fields on the compiled class prototype, meaning reflection tools cannot resolve them at runtime.

#### The Challenge
If a script refers to `MouseEvent.CLICK`, a standard runtime FFI lookup using `Reflect.field` will return `null` because the field has been erased from the host's compiled class.

#### The Solution: Compile-Time Class Registration Macros
Haxiom resolves this cleanly by implementing `FFI.registerClass` as a Haxe **compile-time macro**. 

When the host compiler processes `FFI.registerClass(haxiom, "openfl.events.MouseEvent", openfl.events.MouseEvent)`, the macro:
1. Resolves the type path at compile time.
2. Extracts all public static fields, detecting their raw values (even if inlined).
3. Generates a map of these fields and registers them dynamically onto the Haxiom VM/Interpreter class representation.
4. Allows guest scripts to use `MouseEvent.CLICK` natively and dynamically at runtime.

No special conditional compilation (`#if !macro`) is required for integration code using `FFI.registerClass`.

---

---

## 2. Method Overrides (`override` keyword)

### The Concept
Haxiom enforces standard Haxe rules for method overriding. When a subclass method overrides a parent class method, it **must** be declared using the `override` keyword. 

### Validation Rules
Haxiom validates method overrides at both compile-time (via `StaticTypeChecker`) and runtime (during class registration):
1. **Presence validation**: If a subclass method overrides a parent method, the `override` keyword must be present. Conversely, if a method has `override`, it must exist in the parent class hierarchy.
2. **Signature validation**: The overriding method's signature must match the parent method exactly:
   * Same argument count.
   * Compatible argument types.
   * Same return type.

#### Example:
```haxe
class Parent {
    public function new() {}
    public function show(message:String):Void {
        trace(message);
    }
}

class Child extends Parent {
    public function new() { super(); }
    // Enforced override keyword and matching signature
    override public function show(message:String):Void {
        trace("Child: " + message);
    }
}
```

---

---

## 3. Abstract Classes and Methods

### The Concept
Haxiom supports `abstract class` declarations and `abstract` methods (methods ending in a semicolon with no body). This allows writing abstract base blueprints for guest scripts.

### Validation Rules
1. **Instantiation Guard**: Abstract classes cannot be instantiated using `new MyAbstractClass()`. An error is thrown immediately at compile-time and runtime.
2. **Subclass Completeness**: Any concrete subclass extending an abstract class must implement all inherited abstract methods.
3. **No Override Keyword**: Implementing an abstract method must **not** use the `override` keyword. Using `override` on abstract implementations will trigger compile-time and runtime validation errors.

#### Example:
```haxe
abstract class Animal {
    public function new() {}
    abstract public function sound():String;
}

class Dog extends Animal {
    public function new() { super(); }
    // Implement abstract sound method (must NOT use override)
    public function sound():String {
        return "woof";
    }
}
```

---

---

## 4. Function Binding (`.bind()`)

### The Concept
Standard Haxe supports partial function application using the `.bind()` method on closures and function references. 

### The Solution
Haxiom intercepts field lookups for `"bind"` on all guest closures, VM functions, and Host FFI callbacks, returning a dynamic partial application closure. Arguments provided to `.bind()` are prefixed to any subsequent arguments during invocation.

#### Example:
```haxe
function sum(a:Int, b:Int):Int {
    return a + b;
}

function main() {
    var addTen = sum.bind(10);
    trace(addTen(5)); // Logs: 15
}
```

---