# Welcome to the Haxiom Wiki

**Haxiom** is a secure, sandboxed Haxe-in-Haxe scripting engine and bytecode Virtual Machine (VM). It allows host applications to parse, compile, optimize, and execute Haxe script code safely and dynamically at runtime.

Designed for game engines, desktop/mobile applications, UI systems, and plugin/modding frameworks, Haxiom provides a high-performance scripting layer with static type checking, AOT compilation, sandboxed security, and zero host-process restart hot-reloading.

---

## Table of Contents & Documentation Structure

### [Architecture & Execution Modes](01-Architecture-and-Execution-Modes)
Comprehensive guide to Haxiom's dual-engine architecture (AST Interpreter vs. HXBC Bytecode VM), execution pipeline, memory limits, and bytecode compression.

**Included Topics**:
- 35. Memory Allocation Watchdog & Limits
- 40. LZ4 Bytecode Compression & HXBC Inspector CLI

### [Getting Started & IDE Integration](02-Getting-Started-and-IDE-Setup)
Setup instructions, IDE-friendly host interop (`#if !haxiom_script`), entry points (`main()`), static scoping, instance reusability, and calling script methods from host code.

**Included Topics**:
- 1. IDE-Friendly Host Interop (`#if !haxiom_script` dummy scope pattern)
- 2. Automatic Entry Point Execution (`main()`)
- 3. Implicit Static Scoping inside Static Methods
- 5. Sequential Execution vs Clean Slate (Instance Reusability)
- 6. Calling Script Functions and Methods Directly from the Host

### [Host Security & Sandboxing Architecture](03-Host-Security-and-Sandboxing)
Complete security reference for sandboxing host objects, property walk protection (`setFieldAccessFilter`), secure host globals, instruction budgets (`maxInstructions`), and meta-scripting risks.

**Included Topics**:
- 7. Sandboxing Host Objects (The Proxy/Wrapper Pattern)
- 11. Deterministic Loop & Instruction Safeguard
- 22. Meta-Scripting & Sandboxing Risks
- 28. Secure Host Globals (Final-by-Default `setGlobal`)
- 30. Sandboxing Architecture: Whitelist Guards vs. Proxy Patterns
- 42. Host Security & Property Walk Protection (`setFieldAccessFilter`)

### [Opaque Host Handles & Handing Over Custom Types](04-Opaque-Host-Handles-and-Custom-Types)
In-depth guide to `haxiom.HostRef<T>` opaque black-box handles and the 5 architectural patterns for passing host classes, structs, and enums to scripts.

**Included Topics**:
- 44. Opaque Host Handles via `haxiom.HostRef<T>`
- 45. Handing Over Custom & Complex Types to Guest Scripts

### [Language Syntax & Operators Support Matrix](05-Language-Syntax-and-Operators)
Complete reference matrix for Haxe constants, literals, operators, precedence, string interpolation, comprehensions, rest arguments (`...args`), finals, and semicolon rules.

**Included Topics**:
- 9. Haxe Constants & Literals Support Matrix
- 10. Haxe Operators Support Matrix
- 12. String Interpolation & Comprehensions
- 13. Rest Arguments (`...args`)
- 14. Finals & Constants
- 15. Semicolon Enforcement Rules
- 34. Comment Blocks & Syntax

### [Object-Oriented Programming (OOP)](06-Object-Oriented-Programming)
OOP features in Haxiom: method overrides (`override`), abstract classes and methods, function binding (`.bind()`), and native integration rules.

**Included Topics**:
- 16. Native Integration Rules & Framework Limitations
- 24. Method Overrides (`override` keyword)
- 25. Abstract Classes and Methods
- 26. Function Binding (`.bind()`)

### [Advanced Type System & Namespacing](07-Advanced-Type-System)
Scope-aware namespacing, wildcard imports (`import package.*;`), `enum abstract` definitions, anonymous structure extensions (`> Parent`), generic constraints (`T:Constraint`), and abstract/generic limitations.

**Included Topics**:
- 20. Host-Driven Dynamic Namespacing & Scope-Aware Shadowing
- 36. Wildcard Package Imports (`import package.*;`)
- 37. `enum abstract` Definitions & Value Synthesis
- 38. Anonymous Structure Extensions (`> ParentTypedef`)
- 39. Generic Type Parameter Constraints (`T:Constraint`)
- 47. Abstract Types, Generic Types, & Compile-Time Metaprogramming Limitations

### [Asynchronous Scripting & Cooperative Fibers](08-Asynchronous-Scripting-and-Fibers)
Non-blocking asynchronous script execution using user-land cooperative fibers (`VMFiber`) and implicit `HaxiomHost.await()` detection.

**Included Topics**:
- 18. Asynchronous Scripting (Fibers) & Implicit Async Detection

### [Error Handling & Exception Debugging](09-Error-Handling-and-Exceptions)
Host callbacks for runtime errors (`onRuntimeError`), namespace halting, manual script `throw` execution, line/column error coordinates, and visual code pointers.

**Included Topics**:
- 21. Callbacks-Based Error Handling & Namespace Halting
- 43. Manual `throw` Execution in Guest Scripts

### [Modular Scripting, FFI & Resources](10-Modular-Scripting-and-Resources)
Modular script imports via `moduleResolver`, compile-time interface proxy generator (`haxiom.construct`), standard library emulation, and embedded script resources (`@:haxiom.resource`).

**Included Topics**:
- 8. Modular Scripting and Dependency Loading
- 17. Automated Compile-Time Interface Proxy Generator (`haxiom.construct`)
- 19. Under the Hood: Built-in Standard Library Emulation
- 41. Embedded Script Resources (`@:haxiom.resource`)

### [Hot-Reloading & Live Script Development](11-Hot-Reloading-and-Live-Development)
Sub-second live hot-reloading architecture, `haxiom.dispose()` lifecycle, cache flushing, and fault-tolerant development workflows.

**Included Topics**:
- 46. Hot-Reloading & Live Script Development

### [Tooling, Compiler Directives & Metadata](12-Tooling-Compiler-Directives-and-Metadata)
Bytecode compilation CLI (`haxiom-cli`), preprocessor conditionals (`#if`), keyword restrictions (`inline`/`extern`), metadata tags (`@:keep`), and macro limitations.

**Included Topics**:
- 23. Metadata Limitation in Guest Scripts
- 27. Haxe Macros Limitation in Guest Scripts
- 29. Bytecode Compilation Command Line Interface (CLI)
- 31. Preprocessor & Compiler Conditionals
- 32. Keyword Restrictions: `inline` vs. `extern`
- 33. Supported Built-In Metadata Tags

