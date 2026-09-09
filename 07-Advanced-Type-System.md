# Advanced Type System & Namespacing

Scope-aware namespacing, wildcard imports (`import package.*;`), `enum abstract` definitions, anonymous structure extensions (`> Parent`), generic constraints (`T:Constraint`), and abstract/generic limitations.

## Table of Contents

- [1. Host-Driven Dynamic Namespacing & Scope-Aware Shadowing](#1-host-driven-dynamic-namespacing--scope-aware-shadowing)
- [2. Wildcard Package Imports (`import package.*;`)](#2-wildcard-package-imports-import-package)
- [3. `enum abstract` Definitions & Value Synthesis](#3-enum-abstract-definitions--value-synthesis)
- [4. Anonymous Structure Extensions (`> ParentTypedef`)](#4-anonymous-structure-extensions-parenttypedef)
- [5. Generic Type Parameter Constraints (`T:Constraint`)](#5-generic-type-parameter-constraints-tconstraint)
- [6. Abstract Types, Generic Types, & Compile-Time Metaprogramming Limitations](#6-abstract-types-generic-types--compile-time-metaprogramming-limitations)
- [7. Reflection & Type API Limitations (`Reflect` & `Type` APIs)](#7-reflection--type-api-limitations-reflect--type-apis)

---

## 1. Host-Driven Dynamic Namespacing & Scope-Aware Shadowing

### The Challenge
Host applications may need several cooperating script modules in one `Haxiom` instance. Without separate package namespaces, two modules defining the same class name (e.g. `class Main`) would conflict. Furthermore, standard Haxe permits shadowing core/exposed types, but hardcoded type check constraints in Haxiom bypass scope checks for primitive names.

### The Solution

#### 1. Scope-Aware Type Shadowing
Haxiom resolves type declarations by checking the active execution scope for shadowing/redefinition of core or native Haxe types (e.g., custom `String` or custom `List`) before executing primitive checks. This ensures that any redefined type compiles, assigns, and type-checks against its local definition, while standard literals (like string literals `""`) continue to resolve to native host types correctly.

#### 2. Host-Driven Shared Module Context
By passing `packageName` in the per-call `ScriptContext`, the host application can load cooperating modules under distinct package names inside a single Haxiom instance:
* **Validation**: The injected namespace must only contain alphanumeric characters, underscores, and dots, and start with a letter/underscore.
* **Compilation**: If the script has no package declaration, Haxiom automatically compiles it into the injected package namespace (e.g. `plugin_a`).
* **Conflict Resolution**: Since different scripts are compiled into distinct namespaces (`plugin_a.Main` vs. `plugin_b.Main`), their class names do not collide.
* **Developer Experience**: Script developers write clean, package-free code as if it were in the global namespace. Relative type resolution maps class dependencies automatically.

Modules loaded into the same `Haxiom` instance share an execution context and can address each other by fully qualified name. Package namespaces are not security boundaries. Use an independent `Haxiom` instance for every plugin or script that requires complete runtime separation.

#### Example Host Implementation:
```haxe
var engine = new Haxiom();
engine.useVM = true;

// Load script A (defines class Main) in namespace "plugin_a"
engine.interpret(scriptCodeA, new ScriptContext(null, null, "plugin_a"));

// Load script B (defines class Main) in namespace "plugin_b"
engine.interpret(scriptCodeB, new ScriptContext(null, null, "plugin_b"));

// Instantiate both at runtime
var instA:Dynamic = engine.interpret("
    class CreateA {
        static public function main() { return new plugin_a.Main(); }
    }
", new ScriptContext("CreateA"));
var instB:Dynamic = engine.interpret("
    class CreateB {
        static public function main() { return new plugin_b.Main(); }
    }
", new ScriptContext("CreateB"));

// Call their methods
var msgA = engine.resolveField(instA, "getMsg")();
var msgB = engine.resolveField(instB, "getMsg")();
```

---

---

## 2. Wildcard Package Imports (`import package.*;`)

Haxiom supports package-wide wildcard import syntax inside guest scripts:

```haxe
import haxe.ds.*;
import openfl.display.*;

class Main {
    static public function main() {
        var map = new StringMap();
        var list = new List();
    }
}
```

### Resolution Order & Sandboxing
When a wildcard import (such as `import package.path.*;`) is executed:
1. **FFI Exposed Abstracts**: Scans instance-bound exposed abstracts for registered abstracts matching the package prefix.
2. **Host Whitelisted Classes/Enums**: Scans `haxiom.importWhitelist` (if configured by the Host) for allowed native classes or enums starting with the package prefix.
3. **Auto-Whitelisted Types**: Scans macro-generated whitelisted types (`autoWhitelistedTypes`).
4. **Standard Haxe Libraries**: Scans core standard library packages (such as `haxe.ds.*`, `haxe.io.*`).
5. **Module Resolvers**: Queries dynamic module resolvers for imported package modules.
6. **Local Scope Package Objects**: Binds package namespaces declared in local/global script scope.

> [!IMPORTANT]
> Wildcard imports strictly respect the Host application's sandboxing rules (`importWhitelist`). A guest script cannot import non-whitelisted classes through wildcard imports unless they are explicitly permitted or whitelisted by the Host.

---

---

## 3. `enum abstract` Definitions & Value Synthesis

Haxiom natively supports Haxe 4 `enum abstract` type definitions inside guest scripts:

```haxe
// Integer-backed enum abstract with explicit & auto-incremented values
enum abstract Direction(Int) {
    var UP = 10;
    var DOWN; // auto-incremented to 11
    var LEFT; // auto-incremented to 12
    var RIGHT; // auto-incremented to 13
}

// String-backed enum abstract with explicit & auto-assigned values
enum abstract Status(String) {
    var OK = "success";
    var Pending; // auto-assigned to "Pending"
    var Error;   // auto-assigned to "Error"
}
```

### Auto-Synthesis Rules
* **Integer / Float Enum Abstracts**: If an explicit integer value is assigned (e.g. `UP = 10`), subsequent unassigned enum fields auto-increment starting from `11`. If no initial value is provided, auto-increment starts at `0`.
* **String Enum Abstracts**: Unassigned fields automatically synthesize string constants matching their identifier names (e.g. `var Pending;` evaluates to `"Pending"`).
* **Pattern Matching**: Enum abstract constants function as static constants and match cleanly inside `switch` statements and conditional expressions.

---

---

## 4. Anonymous Structure Extensions (`> ParentTypedef`)

Haxiom supports structure extension syntax inside `typedef` or anonymous structure type declarations:

```haxe
typedef Point2D = {
    var x:Int;
    var y:Int;
}

// Point3D inherits x:Int and y:Int from Point2D
typedef Point3D = {
    > Point2D,
    var z:Int;
}

var p:Point3D = { x: 10, y: 20, z: 30 };
```

When type-checked or evaluated, fields from all parent structure extensions are dynamically flattened and merged into the target type definition.

---

---

## 5. Generic Type Parameter Constraints (`T:Constraint`)

Haxiom supports type parameter constraints on classes, interfaces, typedefs, and functions (e.g. `<T:IRenderable>`):

```haxe
class Measurable {
    public var size:Int;
    public function new(s:Int) {
        this.size = s;
    }
}

// Container enforces that T must extend or implement Measurable
class Container<T:Measurable> {
    public var item:T;
    public function new(item:T) {
        this.item = item;
    }
    public function getSize():Int {
        return this.item.size;
    }
}
```

* **Static Type Checking**: When `staticTypes = true`, Haxiom verifies that substitute type arguments satisfy parameter constraints and generates a compile error if a mismatch occurs.
* **Runtime Verification**: Haxiom verifies type constraints during class instantiation and generic type binding at runtime.

---

---

## 6. Abstract Types, Generic Types, & Compile-Time Metaprogramming Limitations

In standard Haxe, **Abstract Types** (`abstract Name(Type)`) and **Generic Classes** (`@:generic class Container<T>`) are compile-time constructs. The official Haxe compiler erases abstract wrappers into underlying types and monomorphizes generic classes at build time.

Because Haxiom parses, compiles, and evaluates Haxe script code **dynamically at runtime**, compile-time metaprogramming and type erasure behave differently within guest scripts.

---

### 1. Supported Abstract & Generic Features in Haxiom

| Feature | Support Status | Description |
| :--- | :---: | :--- |
| **`enum abstract`** | ✅ Fully Supported | Auto-synthesis of integer counters & string names, full `switch` case matching. |
| **Implicit Casts (`from`/`to`)** | ✅ Fully Supported | Automatic conversion between abstract wrappers and underlying types during assignments and function calls. |
| **Generic Type Annotations** | ✅ Fully Supported | Type annotations like `Array<String>`, `Map<K, V>`, and `HostRef<T>` are validated in Static Type Checking mode. |
| **Host-Exposed Abstracts & Generics** | ✅ Fully Supported | Core Haxe abstracts (`Null<T>`, `Int`, `Float`) and host-exposed generic structures exposed via engine instance methods. |

---

### 2. Limitations & Unsupported Features

Due to Haxiom operating at runtime without the full Haxe compiler macro/monomorphization engine, the following features are not supported (or have specific limitations):

1. **Custom Guest `@:generic` Monomorphization**:
   Guest scripts cannot define custom `@:generic` classes that generate separate monomorphized classes for each type parameter. Generic parameters in script-defined classes are treated as dynamic runtime bounds.

2. **Custom Guest Abstract Operator Overloading (`@:op`, `@:arrayAccess`)**:
   Custom `@:op` operator overloads (e.g. overloading `+` or `[]` on a guest-defined abstract) require compile-time AST rewriting. In guest scripts, methods must be called explicitly unless exposed as a native host abstract.

3. **Macro Code Execution (`macro` functions)**:
   Haxe macros execute inside the Haxe compiler during host compilation. Guest scripts cannot define or execute `macro` functions or manipulate Haxe ASTs at runtime.

4. **Host Generic Target Parity (C++ / HashLink)**:
   When passing host-defined generic classes to scripts via FFI, native targets like HXCPP or HashLink may require explicit type monomorphization on the host side to prevent target-specific casting errors.

---

### 3. Recommended Design Patterns

- **Use `typedef` for Data Contracts**: Instead of wrapping script data in complex abstract types, use structural `typedef` definitions (`typedef Point = {x:Float, y:Float}`) which are lightweight and fully type-checked.
- **Expose Host Abstracts via FFI**: If your application relies on complex abstract types with custom operator logic, define and expose them from the host application using `engine.registerClass` or `@:haxiom.expose`.
- **Use `HostRef<T>` for Opaque Host Handles**: For host-side generic or abstract references that scripts should not inspect, wrap them in `haxiom.HostRef<T>`.

---

---

## 7. Reflection & Type API Limitations (`Reflect` & `Type` APIs)

Haxiom enforces specific restrictions regarding Haxe's standard reflection (`Reflect`) and type inspection (`Type`) APIs inside guest scripts.

### Why Standard Haxe Reflection is Restricted in Guest Scripts
1. **Dynamic Virtual Types vs. Native RTTI**:
   In standard Haxe, `Reflect` and `Type` operate on native target Run-Time Type Information (RTTI) and compiled class prototypes. In Haxiom, guest script classes (`HaxiomClass`) and instances (`HaxiomInstance`) are dynamic virtual structures managed by Haxiom's interpreter/VM. Passing a guest script object to native `Reflect.field()` or `Type.getClass()` inspects the underlying Haxiom engine wrapper rather than the script's virtual class.
2. **Sandbox & Security Isolation**:
   Exposing unrestricted `Reflect` or `Type` APIs to guest scripts would allow scripts to inspect host-internal class hierarchies, resolve un-whitelisted host classes (via `Type.resolveClass`), or invoke private native methods, creating a major security risk.

### Sub-API Support Matrix

| API Method | Status in Guest Scripts | Behavior / Reason | Recommended Workaround |
| :--- | :---: | :--- | :--- |
| **`Reflect.field` / `setField`** | ❌ Not Supported / Restricted | Does not resolve dynamic guest script fields; blocked by security sandboxing. | Use direct field access (`obj.fieldName`) or anonymous structure indexing. |
| **`Reflect.callMethod`** | ❌ Not Supported | Cannot dynamically reflect onto native host methods or guest closures. | Call methods directly (`obj.methodName(...)`) or use `Function.bind()`. |
| **`Reflect.fields` / `hasField`** | ❌ Not Supported | Static class methods are erased on compiled host targets (CPP, HL). | Use structural `typedef` definitions or host-exposed helper methods. |
| **`Type.getClass` / `getClassName`** | ❌ Not Supported | Returns the internal `HaxiomInstance` host class rather than the script class. | Use `Std.isOfType(obj, MyClass)`. |
| **`Type.createInstance`** | ❌ Not Supported | Native `Type.createInstance` cannot instantiate virtual guest script classes. | Use standard constructor syntax (`new MyClass(args)`). |
| **`Type.getEnumConstructs`** | ❌ Not Supported | Does not resolve guest enum constructors. | Refer to enum constructors directly by name. |
| **`Std.isOfType(obj, Cls)`** | ✅ **Fully Supported** | **Haxiom overrides `Std.isOfType`** inside guest scripts to properly resolve virtual script inheritance! | Use `Std.isOfType(obj, MyClass)` for all type checking. |

### Recommended Alternatives
* **Type Verification**: Always use `Std.isOfType(obj, MyClass)`. Haxiom's emulated `Std` library safely resolves both native host types and virtual guest classes.
* **Dynamic Instantiation**: Use standard Haxe `new` expressions (`new MyClass()`), or use `haxiom.construct("ClassName")` from the Host side.
