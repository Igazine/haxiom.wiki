# Tooling, Compiler Directives & Metadata

Bytecode compilation CLI (`haxiom-cli`), preprocessor conditionals (`#if`), keyword restrictions (`inline`/`extern`), metadata tags (`@:keep`), and macro limitations.

---

## 23. Metadata Limitation in Guest Scripts

### The Limitation
Haxe's own built-in metadata (such as `@:keep`, `@:deprecated`, etc.) and general custom metadata tags are **not supported** inside Haxiom guest scripts. 

While Haxiom's parser will successfully parse metadata notation (using the `@` symbol), the runtime interpreter and Bytecode VM ignore metadata annotations attached to classes, methods, fields, and expressions. 

* **Host vs. Guest**: Custom metadata annotations on *host* classes registered via FFI are retrievable using Haxiom's Meta API, but you cannot declare or access runtime metadata compiled *inside* a guest script.

---

---

## 27. Haxe Macros Limitation in Guest Scripts

### The Limitation
Haxe's compile-time macro functions (declared with the `macro` keyword) are **not supported** inside Haxiom guest scripts. 

While Haxiom features its own internal macro expansion system for evaluating whitelisted Host macros, you cannot declare or execute Haxe macro functions or utilize Haxe's macro-context APIs inside guest scripts. All script code is evaluated directly at runtime.

---

---

## 29. Bytecode Compilation Command Line Interface (CLI)

Haxiom provides a built-in command line interface to compile Haxe guest scripts into bytecode `.hxbc` files.

### Usage
```bash
haxelib run haxiom bc {input_file} {key}
```

* **`{input_file}`**: The full or relative path to the main Haxiom script (`.hx` file).
* **`{key}`**: An optional encryption key used to encrypt the resulting bytecode.
  > [!WARNING]
  > The encryption key is used for basic source protection/obfuscation and is **not cryptographically secure**.

### Output
The compiled `.hxbc` file is written to **the same directory as the input file**, with the same base name and the `.hxbc` extension.

### Compilation & Bundling Behavior
* **Single-File Bundling**: The compiler recursively scans all `import` statements inside the main script. If an import resolves to a local `.hx` file in the same directory (or classpath root), its AST is parsed and bundled with the main script's AST in dependency-sorted topological order.
* **External Class Exclusions**: Any import that resolves to standard Haxe libraries (`haxe.Timer`), framework classes (such as OpenFL classes), or host FFI wrappers is **not** bundled into the `.hxbc` file. These remain as dynamic references to be resolved by the Host application's environment at runtime.

> [!NOTE]
> The exact bundling boundary (which `.hx` files are included vs excluded) is subject to change. The current behavior includes all local `.hx` files in the same path as the input file, excluding standard library and host framework imports. This needs to be verified against the current implementation.


---

---

## 31. Preprocessor & Compiler Conditionals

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

## 32. Keyword Restrictions: `inline` vs. `extern`

Haxiom enforces specific rules for the Haxe keywords `inline` and `extern` to maintain sandboxing safety and copy-paste code compatibility:

### The `inline` Keyword (Parsed but Ignored)
In standard Haxe, `inline` is a compiler optimization modifier. 
* **Haxiom Support**: The `inline` modifier on functions, constructors, and variables is **syntactically parsed but ignored runtime-wise**. The methods and variables are parsed and compiled as standard non-inlined entities.
* **Why**: Dynamic call-site code substitution in a VM/Interpreter provides minimal benefits while adding massive load-time compilation complexity.
* **Benefit**: Ignoring `inline` at runtime allows developers to seamlessly copy-paste helper libraries and utility classes from standard Haxe codebases (which heavily utilize `inline`) without triggering syntax or compilation errors.

### The `extern` Keyword (Forbidden)
The `extern` keyword is used in standard Haxe to define bindings to external platform-native APIs (e.g. JS libraries, C++ binaries).
* **Haxiom Support**: The `extern` keyword is **strictly forbidden** inside Haxiom guest scripts.
* **Why**: Sandboxed guest scripts must remain completely platform-independent and isolated. Exposing target-specific platforms/libraries directly via `extern` violates sandbox safety rules and breaks cross-target compatibility.
* **Compile-Time Error**: Any top-level class, class member, or expression utilizing `extern` will fail compilation immediately with a `CompileException`:
  `"Haxe externs are not supported in Haxiom guest scripts to ensure cross-target compatibility."`

---

---

## 33. Supported Built-In Metadata Tags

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

