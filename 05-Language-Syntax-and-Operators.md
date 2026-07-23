# Language Syntax, Operators & Directives

Complete reference matrix for Haxe constants, literals, operators, precedence, string interpolation, comprehensions, rest arguments (`...args`), finals, semicolon rules, preprocessor conditionals (`#if`), keywords (`inline`/`extern`), and built-in metadata.

## Table of Contents

- [1. Haxe Constants & Literals Support Matrix](#1-haxe-constants--literals-support-matrix)
- [2. Haxe Operators Support Matrix](#2-haxe-operators-support-matrix)
- [3. String Interpolation & Comprehensions](#3-string-interpolation--comprehensions)
- [4. Rest Arguments (`...args`)](#4-rest-arguments-args)
- [5. Finals & Constants](#5-finals--constants)
- [6. Semicolon Enforcement Rules](#6-semicolon-enforcement-rules)
- [7. Comment Blocks & Syntax](#7-comment-blocks--syntax)
- [8. Preprocessor & Compiler Conditionals](#8-preprocessor--compiler-conditionals)
- [9. Keyword Restrictions: `inline` vs. `extern`](#9-keyword-restrictions-inline-vs-extern)
- [10. Supported Built-In Metadata Tags](#10-supported-built-in-metadata-tags)
- [11. Static Extensions (`using` Keyword)](#11-static-extensions-using-keyword)

---

## 1. Haxe Constants & Literals Support Matrix

The table below outlines which Haxe constants, literals, and keywords are supported in Haxiom, along with key limitations to keep in mind when writing guest scripts:

| Example | Type | Supported? | Details / Workaround |
| :--- | :--- | :--- | :--- |
| **`42`, `0xFF42`, `0b1010`** | `Int` | **Yes** | Fully supported. Decimal, hexadecimal (`0x`), and binary (`0b`) integer literals are tokenized correctly. |
| **`0.32`, `2.1e5`** | `Float` | **Yes** | Fully supported. Scientific notation (e.g. `2.1e5`) is correctly processed as a Float. |
| **`3.`** | `Float` | **No** | **Not supported** as a standalone literal. Haxiom expects a digit after the dot to treat it as a Float. `3.` parses as integer `3` and a trailing dot token, resulting in a syntax compile error. Write `3.0` instead. |
| **`true`, `false`** | `Bool` | **Yes** | Fully supported. |
| **`~/haxe/gi`** | `EReg` | **No** | **Not supported**. Haxiom does not include regex engines to keep binary sizes minimal on all targets. The `~` character is strictly parsed as the bitwise NOT operator (`TBitNot`). |
| **`null`** | `T` | **Yes** | Fully supported. |
| **`"XXX"`, `'XXX'`** | `String` | **Yes** | Fully supported. Single-quoted strings support Haxe-style runtime variable interpolation (e.g., `'value: $val'`). |
| **`"X".code`, `'X'.code`** | `Int` | **No** | **Not supported**. Unlike standard Haxe (which resolves this to a character code at compile-time), Haxiom evaluates this at runtime as reading the `code` field on a string object. It returns `null`. Use `"X".charCodeAt(0)` instead. |
| **`MyEnum.Haxe`** | `T` | **Conditional** | • **Native host enums** (imported into the script): **Supported**; resolves correctly via reflection.<br>• **Guest script enums** (declared inside the script): **Partially supported**. In Haxiom, constructors of guest enums are registered directly into the local/global scope. Therefore, you refer to them directly as `Haxe` or `Dog(...)` rather than `MyEnum.Haxe` or `MyEnum.Dog(...)`. |
| **`[1, 2, 3]`, `[]`** | `Array<T>` | **Yes** | Fully supported. Instantiates a native Haxe Array. |
| **`["a" => 1]`** | `Map<T, U>` | **Yes** | Fully supported. Under the hood, Haxiom automatically determines whether to construct a `StringMap`, `IntMap`, or `ObjectMap` depending on the types of the keys provided. |
| **`{foo: true}`, `{}`** | `T` | **Yes** | Fully supported. Evaluates to standard native Haxe anonymous objects. |
| **`1...3`** | `IntIterator` | **Yes** | Fully supported. Evaluates to a standard Haxe `IntIterator` range object. |
| **`object?.fieldName`** | `T` | **Yes** | Fully supported. Safe navigation / optional chaining returns `null` if the object is `null` instead of throwing a null reference runtime exception. |
| **`value ?? "fallback"`** | `T` | **Yes** | Fully supported. Null-coalescing operator returns the right-hand side if the left-hand side is `null`. |


---

---

## 2. Haxe Operators Support Matrix

The table below outlines the support and behavior for Haxe operators in Haxiom:

### Unary Operators
| Operator | Operation | Operand Type | Position | Supported? | Result / Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`~`** | Bitwise negation | `Int` | Prefix | **Yes** | Returns `Int`. |
| **`!`** | Logical negation | `Bool` | Prefix | **Yes** | Returns `Bool`. |
| **`-`** | Arithmetic negation | `Float`/`Int` | Prefix | **Yes** | Returns numeric negated value. |
| **`++`** | Increment | `Float`/`Int` | Prefix & Postfix | **Yes** | Modifies variable and returns same type. |
| **`--`** | Decrement | `Float`/`Int` | Prefix & Postfix | **Yes** | Modifies variable and returns same type. |

### Arithmetic Binary Operators
| Operator | Operation | Operand 1 | Operand 2 | Supported? | Result Type / Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`%`** | Modulo | `Float`/`Int` | `Float`/`Int` | **Yes** | Returns `Float`/`Int`. |
| **`*`** | Multiplication | `Float`/`Int` | `Float`/`Int` | **Yes** | Returns `Float`/`Int`. |
| **`/`** | Division | `Float`/`Int` | `Float`/`Int` | **Yes** | Returns `Float` (standard float division). |
| **`+`** | Addition | `Float`/`Int` | `Float`/`Int` | **Yes** | Returns `Float`/`Int`. |
| **`-`** | Subtraction | `Float`/`Int` | `Float`/`Int` | **Yes** | Returns `Float`/`Int`. |

### String Concatenation Operators
| Operator | Operation | Operand 1 | Operand 2 | Supported? | Result Type / Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`+`** | Concatenation | `any` | `String` | **Yes** | Returns `String`. |
| **`+`** | Concatenation | `String` | `any` | **Yes** | Returns `String`. |
| **`+=`** | Concatenation | `String` | `any` | **Yes** | Mutates variable to concat string representation. |

### Ternary Conditional Operator
| Operator | Operation | Operand 1 | Operand 2 | Operand 3 | Supported? | Result Type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`?:`** | Condition | `Bool` | `any` | `any` | **Yes** | Matches Haxe's conditional expression. |

### Operator Precedence & Associativity Matrix
Haxiom parses the following operators with correct Haxe precedence rules and associativity:

| Operator(s) | Operation Type | Associativity | Supported? | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`!`, `++`, `--`** | Postfix unary operators | Right | **Yes** | Fully supported. |
| **`~`, `!`, `-`, `++`, `--`** | Prefix unary operators | Right | **Yes** | Fully supported. |
| **`%`** | Modulo | Left | **Yes** | Fully supported. |
| **`*`, `/`** | Multiplication, division | Left | **Yes** | Fully supported. |
| **`+`, `-`** | Addition, subtraction | Left | **Yes** | Fully supported (handles string concatenation). |
| **`<<`, `>>`, `>>>`** | Bitwise shifts | Left | **Yes** | Fully supported. |
| **`&`, `\|`, `^`** | Bitwise operators | Left | **Yes** | Fully supported. |
| **`==`, `!=`, `<`, `<=`, `>`, `>=`** | Comparison | Left | **Yes** | Fully supported. |
| **`...`** | Interval | Left | **Yes** | Fully supported. |
| **`&&`** | Logical AND | Left | **Yes** | Fully supported (with short-circuit evaluation). |
| **`\|\|`** | Logical OR | Left | **Yes** | Fully supported (with short-circuit evaluation). |
| **`@`** | Metadata | Right | **Yes** | Fully supported for AST and reflection tags. |
| **`?:`** | Ternary conditional | Right | **Yes** | Fully supported. |
| **`%=`, `*=`, `/=`, `+=`, `-=`** | Compound assignment | Right | **Yes** | Fully supported (desugared to assignment + binop). |
| **`<<=`, `>>=`, `>>>=`, `&=`, `\|=`, `^=`** | Other compound assignment | Right | **No** | Not tokenized/supported currently. |
| **`=>`** | Map arrow / Extractor match | Right | **Yes** | Fully supported in Map declarations and Pattern matching switch cases. |

---

---

## 3. String Interpolation & Comprehensions

Haxiom supports standard Haxe-style single-quoted string interpolation, array comprehensions, and map comprehensions in both VM and AST execution modes.

### String Interpolation (Single-Quotes only)
Interpolation allows embedding Haxe expressions directly within single-quoted string literals using the `$` syntax. Double-quoted strings (`"..."`) are treated as literal constants and are not interpolated.

```haxe
var name = "Tamas";
trace('hello $name'); // Logs: hello Tamas

var person = {name: "Tamas", age: 44};
trace('hello ${person.name}'); // Logs: hello Tamas
```

### Array Comprehensions
Array comprehensions provide a functional-like syntax to build new arrays using loops (`for` and `while`) inside bracket notation. These are desugared at parse-time into array declarations populated via `.push()` calls.

```haxe
// Loop-based array comprehension
var a = [for (i in 0...10) i]; 
// a is [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

// While-based array comprehension
var i = 0;
var b = [while (i < 10) i++];
// b is [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### Map Comprehensions
Map comprehensions use the same loop structure, but construct key-value associations using the arrow operator (`=>`). Map comprehensions initialize an empty `haxiom.DynamicMap` at parse-time and populate it via `.set(key, value)` calls inside the loop.

```haxe
// Loop-based map comprehension
var a = [for (i in 0...5) i => 'number ${i}'];
trace(a.get(2)); // Logs: number 2

// While-based map comprehension
var i = 0;
var b = [while (i < 5) i => 'number ${i++}'];
trace(b.get(4)); // Logs: number 4
```

---

---

## 4. Rest Arguments (`...args`)

Haxiom supports standard Haxe rest arguments using the prefix `...` syntax (e.g. `...args:Dynamic`).

### Slicing and Array Packing
When a function defines a rest argument as its last parameter, Haxiom packs all remaining caller arguments from that position onwards into a single array slice. This array slice is passed to the function's internal scope.

### Target Wrapping (`Reflect.makeVarArgs`)
Any function or method containing a rest argument is wrapped internally using Haxe's `Reflect.makeVarArgs`. This enables calling the function directly from either the host (using dynamic native function calls) or within the script with any number of arguments.

#### Example:
```haxe
function log(...args:Dynamic) {
    for (a in args) {
        trace(a);
    }
}
log("hello", "world", {name: "Tamas"}, 44);
// Logs:
// hello
// world
// {name: Tamas}
// 44
```

---

---

## 5. Finals & Constants

Haxiom provides compile-time and runtime mutability checks to enforce read-only variables and fields declared with the `final` keyword.

### Local Variables
Enforces read-only local variables (e.g. `final name = "tamas";`).
* **Compile-Time Exceptions**: Reassigning a final local variable (e.g. `x = 100`) or mutating it using unary increment/decrement operators (e.g. `x++`) triggers a compile-time `CompileException` before execution.
* **Closure Protection**: Reassigning local final variables from within nested closures is also blocked and throws compilation errors.

### Class Member Fields
Enforces read-only class instance fields (e.g. `public final name:String;`).
* **Constructor Exception**: Final member fields can only be assigned within their class constructor (`new`).
* **Outside Assignment Exception**: Attempting to set them inside a standard method or directly on the instance outside the constructor throws a runtime `ScriptException` ("Cannot reassign final field outside of constructor").

### Class Static Fields
Enforces read-only class static fields (e.g. `public static final ID = "xyz";`).
* **Write Prevention**: Reassigning static final fields inside or outside the class throws a runtime `ScriptException` ("Cannot reassign static final field").

#### Example of Invalid Code:
```haxe
class Demo {
    static public function main() {
        final name = "tamas";
        name = "john"; // Throws compile error
    }
}
```

---

---

## 6. Semicolon Enforcement Rules

To align with standard Haxe compiler syntax rules, Haxiom strictly enforces semicolons on all statement-level expressions and declarations.

### Enforced Semicolons
Semicolons are required to terminate the following constructs:
* **Declarations**: `package`, `import`, `using`, local variable declarations (`var`, `final`), `typedef`, and class member fields / interface method declarations.
* **Control Flow Statements**: `return`, `break`, `continue`, `throw`, and `do-while` loops (after the `while(...)` condition).
* **Expression Statements**: All general expression statements (e.g. function calls, assignments, binary operations) evaluated at the block level or top-level.

### Semicolon Exemptions
In line with standard Haxe syntax, semicolons are NOT required or expected in the following contexts:
* **Compound Constructs**: `class`, `interface`, `abstract` definitions, `switch` blocks, and code blocks (`{ ... }`).
* **Yielding Expressions in Comprehensions**: The final expression yielding values inside array and map comprehensions (e.g., `[for (i in 0...5) i]`).
* **Conditional Control Flow Branches**: Semicolons are optional directly before an `else` branch of an `if` statement, or a `catch` block of a `try` statement (e.g. `if (true) trace(1) else trace(2);`).
* **Block Termination**: Semicolons can be omitted on the last expression statement directly preceding a block's closing brace `}` (e.g. `{ var x = 1; trace(x) }`).

---

---

## 7. Comment Blocks & Syntax

Haxiom supports standard Haxe syntax for both line-level and block-level comments inside guest scripts:

### Line Comments
Line comments begin with double forward slashes `//` and ignore all character inputs until the end of the line.
```haxe
// This is a line comment
var x = 10; // Inline comment
```

### Block Comments
Block comments begin with `/*` and end with `*/`. They can span across multiple lines.
* **Empty comments**: `/**/` is successfully supported and ignored.
* **JSDoc/HaxeDoc comments**: Comments starting with `/**` (like `/** JSDoc */`) are parsed correctly.
* **Nested comments**: Haxiom supports nested block comments of arbitrary depth, keeping track of nesting levels using depth counters:
```haxe
/* This is a block comment
   /* with nested elements */
   and text continues here */
```

---

---

## 8. Preprocessor & Compiler Conditionals

### Strict Sandbox Restriction
To prevent target-specific dependencies from leaking into guest scripts (which would break their cross-target compatibility), guest scripts are restricted to using only `"haxiom_script"` and `"haxiom.script"` compiler conditionals (along with logical operations like `!`, `&&`, and `||`). 

Any attempt to use target-specific or custom compiler conditionals (such as `#if openfl`, `#if debug`, or `#if js`) inside a guest script will trigger a compile-time `CompileException` with the exact line and column location of the offending directive.

### Valid Conditions
* **`#if haxiom_script`**: Evaluates to `true` (standard flag indicating Haxiom execution context).
* **`#if haxiom.script`**: Evaluates to `true` (provided for backward compatibility).
* **`#if !haxiom_script`**: Evaluates to `false` (commonly used to hide dummy classes/mocks from the Haxiom interpreter that are only needed for the IDE/Language Server).

#### Example:
```haxe
#if !haxiom_script
// Expose mock context to local Haxe Language Server
class ScriptContext {
    public static var container:Dynamic;
}
#end

class Demo {
    static public function main() {
        #if haxiom_script
        trace("Executing inside Haxiom!");
        #else
        trace("Executing natively!");
        #end
    }
}
```

---

---

## 9. Keyword Restrictions: `inline` vs. `extern`

Haxiom enforces specific rules for the Haxe keywords `inline` and `extern` to maintain sandboxing safety and copy-paste code compatibility:

### The `inline` Keyword (Parsed but Ignored)
In standard Haxe, `inline` is a compiler optimization modifier. 
* **Haxiom Support**: The `inline` modifier on functions, constructors, and variables is **syntactically parsed but ignored runtime-wise**. The methods and variables are parsed and compiled as standard non-inlined entities.
* **Why**: Dynamic call-site code substitution in a VM/Interpreter provides minimal benefits while adding massive load-time compilation complexity.
* **Benefit**: Ignoring `inline` at runtime allows developers to seamlessly copy-paste helper libraries and utility classes from standard Haxe codebases (which heavily utilize `inline`) without triggering syntax or compilation errors.

### The `extern` Keyword (LSP-Safe Host Surface Declarations)
In standard Haxe, `extern` defines bindings to native platform APIs. In Haxiom, the `extern` keyword is supported to provide **LSP-safe host surface declarations** for guest scripts.

* **Haxiom Support**: `extern class` definitions and `extern` class members (methods and fields) are parsed, type-checked, and registered in static type tables, but **produce zero bytecode instructions** at runtime.
* **Why**: Guest scripts often need IDE autocompletion, hover documentation, and static type-checking when referencing host-provided APIs (`engine.registerClass`, `engine.setGlobal`). Declaring `extern` classes and members inside guest scripts enables full LSP support without polluting VM bytecode or creating redundant runtime classes.
* **Member Visibility**: Members of an `extern class` default to `public` visibility automatically.

#### Syntax & Usage Examples

1. **`extern class` Declaration**:
```haxe
extern class HostRenderer {
    static var drawCount:Int;
    static function render(entityId:Int, x:Float, y:Float):Void;
}

class Main {
    static public function main():Void {
        HostRenderer.render(101, 12.5, 45.0);
    }
}
```

2. **Class-Member `extern` Method**:
```haxe
class GameLoop {
    extern static public function hostLog(message:String):Void;

    static public function update():Void {
        hostLog("Frame updated");
    }
}
```

#### Enforced Syntax Rules & Limitations

1. **Sealed Extern Classes (No Inheritance)**:
   - `extern class` definitions cannot use `extends` (Compile Error: `"Extern classes in Haxiom cannot use 'extends'"`).
   - Guest classes cannot extend an `extern class` (Compile Error: `"Cannot extend extern class '<Name>'"`).
   - *Rationale*: Host objects are provided and managed by the host application. Dynamic runtime subclassing of host native classes from guest script space introduces security leaks and method dispatch ambiguity.

2. **Explicit Return Type Required**:
   - `extern` methods must explicitly declare a return type (Compile Error: `"Extern methods must explicitly define a return type"`).

3. **Root-Level Function/Var Prohibited**:
   - `extern` functions and variables must be declared inside a class or must be `extern class` definitions. Floating `extern function foo():Void;` at script root level is prohibited (Compile Error: `"Extern variables and functions must be declared inside a class or must be extern classes"`).

4. **Runtime Host Binding Requirement**:
   - Invoking an `extern` method or accessing an `extern class` that was not bound by the host application (`engine.registerClass` / `engine.setGlobal`) will raise a runtime exception: `ScriptException: Unbound Host Extern '<Name>'`.

---

---

## 10. Supported Built-In Metadata Tags

Haxiom implements native support (both compile-time and runtime) for a specific set of Haxe's built-in metadata tags:

### 1. Private Access Controls
* **`@:access(Target)`**: Forces private access to a class, package, or class member `Target` (e.g., `@:access(Account)` or `@:access(Account.internalAccess)`) for the annotated class or method.
* **`@:allow(Target)`**: Allows a class, package, or class member `Target` to access the private members of the annotated class.
* **`@:noPrivateAccess`**: Disables all private visibility checks for the annotated class or method, permitting access to any private field/method.

### 2. Dead Code Elimination (DCE) Preservation
* **`@:keep`**: Marks a class, method, or class field to be preserved from guest-script Dead Code Elimination (DCE). Even if there are zero references in the script, the annotated entity is kept in the output.
* **`@:keepSub`**: Extends `@:keep` behavior transitively to the annotated class and all of its subclasses. Any subclass extending a class marked with `@:keepSub` will automatically be preserved from DCE.

---

---

## 11. Static Extensions (`using` Keyword)

Haxiom natively supports Haxe **Static Extensions** via the `using` keyword in both AST Interpreter mode and Bytecode VM mode. Static extensions allow "pseudo-extending" existing types without modifying their source code by declaring static methods whose first argument matches the extending type.

### Supported Use Cases

#### 1. Standard Library Modules (`using StringTools`, `using Lambda`)
```haxe
using StringTools;
using Lambda;

class Main {
    static public function main() {
        var name = "   tamas   ";
        trace(name.trim()); // StringTools.trim(name) -> "tamas"
        
        var numbers = [10, 20, 30];
        trace(numbers.has(20)); // Lambda.has(numbers, 20) -> true
    }
}
```

#### 2. Host-Exposed Extension Classes
Host applications can expose custom helper classes containing static methods and bring them into scope with `using`:
```haxe
using MyHostExtensions;

var val = 21;
trace(val.doubleVal()); // MyHostExtensions.doubleVal(val) -> 42
```

#### 3. Local Script Extension Classes
Guest scripts can define local helper classes inside the script file and extend types using `using`:
```haxe
class LocalExt {
    public static function square(n:Int):Int {
        return n * n;
    }
}

using LocalExt;

class Main {
    static public function main() {
        var num = 5;
        trace(num.square()); // LocalExt.square(num) -> 25
    }
}
```

---