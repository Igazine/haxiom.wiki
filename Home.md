# Welcome to the Haxiom Wiki

**Haxiom** is a secure, sandboxed Haxe-in-Haxe scripting engine and bytecode Virtual Machine (VM). It allows host applications to parse, compile, optimize, and execute Haxe script code safely and dynamically at runtime.

Designed for game engines, desktop/mobile applications, UI systems, and plugin/modding frameworks, Haxiom provides a high-performance scripting layer with static type checking, AOT compilation, sandboxed security, and zero host-process restart hot-reloading.

---

## Project Vision & Goals

Haxiom was created to fill a long-standing gap in the Haxe ecosystem: **a native, secure, cross-target scripting engine tailored specifically for Haxe developers**.

### Why Haxiom?
* **A True Core Scripting Engine for Haxe**: Historically, running dynamic scripts in Haxe required platform-specific solutions like CPPIA or Neko. These tools are restricted to specific targets, lack sandboxing, and allow loaded modules to inspect or mutate host objects without boundaries. Haxiom provides a pure Haxe-in-Haxe scripting engine that matches standard Haxe syntax, allowing developers to write guest scripts naturally with near-zero mental overhead.
* **100% Cross-Target Consistency**: Written entirely in pure Haxe without target-native dependencies, C bindings, or platform hacks. Haxiom executes identically across all Haxe targets—whether running in a Web Browser (JS/Wasm), a Mobile App (iOS/Android via HXCPP), or a Desktop Application (HashLink, C++, JVM).
* **Portable Script & Bytecode Distribution**: Both raw Haxe scripts (`.hx`) and compiled binary bytecode payloads (`.hxbc`) are fully portable. You can compile scripts once using the CLI tool and distribute them across different host applications, operating systems, and target builds without re-compilation.
* **Empowering Modding & Plugin Ecosystems**: Designed from the ground up to make building 3rd-party plugin hubs, user-generated content (UGC) systems, and modding frameworks simple, safe, and highly extensible.
* **Speed, Flexibility & Uncompromising Security**: Engineered to combine maximum execution speed (via the Register Bytecode VM) with strict sandboxed security (instruction budgets, memory watchdogs, property walk filters, and un-spoofable `HostRef<T>` handles) to ensure complete isolation between host memory and guest scripts.

### What Haxiom Is Not
* **Not a 1-to-1 Compiler Replacement**: Haxiom does **not** aim to replicate the entire Haxe compiler or its compile-time metaprogramming engine. Due to the dynamic nature of a runtime interpreter/VM, compile-time features such as Haxe macros, custom monomorphized `@:generic` classes, and complex abstract operator overloads cannot be evaluated dynamically at runtime, and Haxiom does not attempt to do so. Instead, Haxiom focuses on execution speed, safety, and runtime predictability.

---

## HXBC Bytecode & Security Architecture

Haxiom incorporates a **defense-in-depth security model** for both script evaluation and binary bytecode (`.hxbc`) execution. 

While no dynamic scripting runtime or VM can claim absolute invulnerability—especially given the evolving nature of host target runtimes (JavaScript, HashLink, C++, JVM)—Haxiom implements a comprehensive suite of safeguards designed to isolate guest script execution and protect host applications from unauthorized access or hostile payloads.

### Safety Measures & Defense Mechanisms

* **Static Bytecode Verification (`BytecodeVerifier`)**: Before any `.hxbc` bytecode payload is passed to the execution engine, it undergoes a mandatory static verification pass. The verifier validates opcode range boundaries (`0..75`), ensures instruction operands match expected lengths, checks constant pool indices, bounds-checks local slot access, and verifies jump targets.
* **Header, Checksum & Payload Validation**: Bytecode payloads are prefixed with a magic signature (`HXBC`), version checks, and payload CRC32 checksums. Optional payload encryption prevents casual payload tampering.
* **High-Level VM Execution**: HXBC bytecode contains **no raw memory pointers, raw memory offsets, or direct native code execution**. Opcodes execute as managed operations inside a high-level Haxe interpreter loop. Unrecognized or malformed instructions hit a safe default handler (`throw 'Unsupported opcode $op'`) that halts script execution without crashing the host process.
* **Host Sandboxing & Import Whitelisting (`importWhitelist`)**: Scripts cannot access un-whitelisted host classes or native APIs (e.g. system file IO, process spawning). Reflection proxies (`getSafeTypeProxy()`, `getSafeReflectProxy()`) block dynamic instantiation or private field tampering of non-whitelisted host objects.
* **Resource Watchdogs & Safeguards**: To prevent Denial-of-Service (DoS) attacks via infinite loops or excessive memory allocation, Haxiom includes an instruction budget watchdog (`maxInstructions`), cooperative fiber yield limits (`VMFiber`), and a Heap Memory Watchdog (`memoryLimit`).

---

## Table of Contents & Documentation Structure

### [Architecture & Execution Modes](01-Architecture-and-Execution-Modes)
Comprehensive guide to Haxiom's dual-engine architecture (AST Interpreter vs. HXBC Bytecode VM), execution pipeline, memory limits, and bytecode compression.

**Topics Covered**:
- 1. Dual-Engine Architecture: AST Interpreter vs. Register Bytecode VM
- 2. Memory Allocation Watchdog & Limits
- 3. LZ4 Bytecode Compression & HXBC Inspector CLI

### [Getting Started & IDE Integration](02-Getting-Started-and-IDE-Setup)
Setup instructions, IDE-friendly host interop (`extern` declarations & LSP integration), entry points (`main()`), static scoping, instance reusability, and calling script methods from host code.

**Topics Covered**:
- 1. IDE-Friendly Host Interop (`extern` declarations)
- 2. Automatic Entry Point Execution (`main()`)
- 3. Implicit Static Scoping inside Static Methods
- 4. Sequential Execution vs Clean Slate (Instance Reusability)
- 5. Calling Script Functions and Methods Directly from the Host

### [Host Security & Sandboxing Architecture](03-Host-Security-and-Sandboxing)
Complete security reference for sandboxing host objects, property walk protection (`setFieldAccessFilter`), secure host globals, instruction budgets (`maxInstructions`), and meta-scripting risks.

**Topics Covered**:
- 1. Sandboxing Host Objects (The Proxy/Wrapper Pattern)
- 2. Deterministic Loop & Instruction Safeguard
- 3. Meta-Scripting & Sandboxing Risks
- 4. Secure Host Globals (Final-by-Default `setGlobal`)
- 5. Sandboxing Architecture: Whitelist Guards vs. Proxy Patterns
- 6. Host Security & Property Walk Protection (`setFieldAccessFilter`)

### [Opaque Host Handles & Handing Over Custom Types](04-Opaque-Host-Handles-and-Custom-Types)
In-depth guide to `haxiom.HostRef<T>` opaque black-box handles and the 5 architectural patterns for passing host classes, structs, and enums to scripts.

**Topics Covered**:
- 1. Opaque Host Handles via `haxiom.HostRef<T>`
- 2. Handing Over Custom & Complex Types to Guest Scripts

### [Language Syntax, Operators & Directives](05-Language-Syntax-and-Operators)
Complete reference matrix for Haxe constants, literals, operators, precedence, string interpolation, comprehensions, rest arguments (`...args`), finals, semicolon rules, preprocessor conditionals (`#if`), keywords (`inline`/`extern`), and built-in metadata.

**Topics Covered**:
- 1. Haxe Constants & Literals Support Matrix
- 2. Haxe Operators Support Matrix
- 3. String Interpolation & Comprehensions
- 4. Rest Arguments (`...args`)
- 5. Finals & Constants
- 6. Semicolon Enforcement Rules
- 7. Comment Blocks & Syntax
- 8. Preprocessor & Compiler Conditionals
- 9. Keyword Semantics: `inline` vs. `extern` (LSP Host Surfaces)
- 10. Supported Built-In Metadata Tags
- 11. Static Extensions (`using` Keyword)

### [Object-Oriented Programming (OOP)](06-Object-Oriented-Programming)
OOP features in Haxiom: method overrides (`override`), abstract classes and methods, function binding (`.bind()`), and native integration rules.

**Topics Covered**:
- 1. Native Integration Rules & Framework Limitations
- 2. Method Overrides (`override` keyword)
- 3. Abstract Classes and Methods
- 4. Function Binding (`.bind()`)

### [Advanced Type System & Namespacing](07-Advanced-Type-System)
Scope-aware namespacing, wildcard imports (`import package.*;`), `enum abstract` definitions, anonymous structure extensions (`> Parent`), generic constraints (`T:Constraint`), and abstract/generic limitations.

**Topics Covered**:
- 1. Host-Driven Dynamic Namespacing & Scope-Aware Shadowing
- 2. Wildcard Package Imports (`import package.*;`)
- 3. `enum abstract` Definitions & Value Synthesis
- 4. Anonymous Structure Extensions (`> ParentTypedef`)
- 5. Generic Type Parameter Constraints (`T:Constraint`)
- 6. Abstract Types, Generic Types, & Compile-Time Metaprogramming Limitations
- 7. Reflection & Type API Limitations (`Reflect` & `Type` APIs)

### [Asynchronous Scripting & Cooperative Fibers](08-Asynchronous-Scripting-and-Fibers)
Non-blocking asynchronous script execution using user-land cooperative fibers (`VMFiber`) and implicit `HaxiomHost.await()` detection.

**Topics Covered**:
- 1. Asynchronous Scripting (Fibers) & Implicit Async Detection

### [Error Handling & Exception Debugging](09-Error-Handling-and-Exceptions)
Host callbacks for runtime errors (`onRuntimeError`), namespace halting, manual script `throw` execution, line/column error coordinates, and visual code pointers.

**Topics Covered**:
- 1. Callbacks-Based Error Handling & Namespace Halting
- 2. Manual `throw` Execution in Guest Scripts

### [Modular Scripting, FFI & Resources](10-Modular-Scripting-and-Resources)
Modular script imports via `moduleResolver`, compile-time interface proxy generator (`haxiom.construct`), standard library emulation, and embedded script resources (`@:haxiom.resource`).

**Topics Covered**:
- 1. Modular Scripting and Dependency Loading
- 2. Automated Compile-Time Interface Proxy Generator (`haxiom.construct`)
- 3. Under the Hood: Built-in Standard Library Emulation
- 4. Embedded Script Resources (`@:haxiom.resource`)

### [Hot-Reloading & Live Script Development](11-Hot-Reloading-and-Live-Development)
Sub-second live hot-reloading architecture, `haxiom.dispose()` lifecycle, cache flushing, and fault-tolerant development workflows.

**Topics Covered**:
- 1. Hot-Reloading & Live Script Development

### [Tooling & Bytecode CLI](12-Tooling-and-CLI)
Bytecode compilation & inspection CLI (`haxelib run haxiom bc/inspect`).

**Topics Covered**:
- 1. Metadata Limitation in Guest Scripts
- 2. Haxe Macros Limitation in Guest Scripts
- 3. Bytecode Compilation & Inspection Command Line Interface (CLI)

### [Best Practices & Security Guidelines](13-Best-Practices)
Essential guidelines, safety patterns, error-handling callbacks, proxy wrapping, resource disposal, and IDE setup.

**Topics Covered**:
- 1. Always Capture Compiler and Runtime Errors in Your Host App
- 2. Never Expose Native Host Objects Directly (Use Proxies & HostRef<T>)
- 3. Avoid Abstract Types, Generic Constraints, and Complex Metaprogramming in Guest Scripts
- 4. Set Hard Limits for Memory and Instruction Execution Budgets
- 5. Explicitly Dispose Engines (`engine.dispose()`) to Prevent Memory & Fiber Leaks
- 6. Use `extern` Declarations for Clean IDE Auto-Complete
- 7. Treat Haxiom Scripts as Modular Extensions, Not Application Runtimes
- 8. Thread Safety & Multi-Threaded Execution Guidelines

### [Developer Preview Support & Test Matrix](14-Developer-Preview-Support-and-Test-Matrix)
Current developer-preview support contract, active target matrix, release gates, regression sample policy, and byte resource persistence expectations.

**Topics Covered**:
- 1. Supported CPP, JavaScript, and Neko preview targets
- 2. Supported execution, bytecode, embedded resource, interop, sandbox, async, and DCE workflows
- 3. Stability boundaries for AST internals, HXBC format, optimizer internals, and target parity
- 4. Runtime instance isolation rule
- 5. Current `.hxml` test gates and regression sample policy
- 6. Binary resource handling expectations
