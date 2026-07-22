# Language Syntax & Operators Support Matrix

Complete reference matrix for Haxe constants, literals, operators, precedence, string interpolation, comprehensions, rest arguments (`...args`), finals, and semicolon rules.

## Table of Contents

- [1. Haxe Constants & Literals Support Matrix](#1-haxe-constants-literals-support-matrix)
- [2. Haxe Operators Support Matrix](#2-haxe-operators-support-matrix)
- [3. String Interpolation & Comprehensions](#3-string-interpolation-comprehensions)
- [4. Rest Arguments (`...args`)](#4-rest-arguments-args)
- [5. Finals & Constants](#5-finals-constants)
- [6. Semicolon Enforcement Rules](#6-semicolon-enforcement-rules)
- [7. Comment Blocks & Syntax](#7-comment-blocks-syntax)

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