# Architecture & Execution Modes

Comprehensive guide to Haxiom's dual-engine architecture (AST Interpreter vs. HXBC Bytecode VM), execution pipeline, memory limits, and bytecode compression.

## Table of Contents

- [1. Dual-Engine Architecture: AST Interpreter vs. Register Bytecode VM](#1-dual-engine-architecture-ast-interpreter-vs-register-bytecode-vm)
- [2. Memory Allocation Watchdog & Limits](#2-memory-allocation-watchdog--limits)
- [3. LZ4 Bytecode Compression & HXBC Inspector CLI](#3-lz4-bytecode-compression--hxbc-inspector-cli)
- [4. Low-Level VM State Machine (`VMState`)](#4-low-level-vm-state-machine-vmstate)

---

## 1. Dual-Engine Architecture: AST Interpreter vs. Register Bytecode VM

Haxiom features a flexible **dual-engine execution model**, allowing host applications to execute Haxe script code via either direct **AST Interpretation** or a high-performance **Register Bytecode Virtual Machine (VM)**.

```
                   +------------------------+
                   |  Haxe Source Code      |
                   +-----------+------------+
                               |
                               v
                   +------------------------+
                   |  Lexer & Parser        |
                   +-----------+------------+
                               |
                               v
                   +------------------------+
                   |  Haxiom AST Tree       |
                   +-----+------------+-----+
                         |            |
         (useVM = false) |            | (useVM = true)
                         v            v
           +---------------+        +----------------------+
           | AST           |        | Bytecode Compiler    |
           | Interpreter   |        +----------+-----------+
           +---------------+                   |
                                               v
                                    +----------------------+
                                    | HXBC Register VM     |
                                    +----------------------+
```

---

### Execution Modes Overview

#### Mode 1: Direct AST Interpreter (`useVM = false`)
In AST mode, Haxiom tokenizes and parses Haxe source code into an Abstract Syntax Tree (AST) using `Lexer.hx` and `Parser.hx`, then evaluates expression nodes directly using recursive tree-walking via `Interp.hx`.

* **Instant Start Time**: Zero bytecode compilation step required prior to execution.
* **Ideal Use Cases**: Rapid prototyping, quick single-expression evaluations, live interactive REPLs, and instant hot-reload verification.
* **Config**: `engine.useVM = false;`

#### Mode 2: Register Bytecode Virtual Machine (`useVM = true`)
In VM mode, Haxiom compiles the AST into compact register-based bytecode instructions (`HXBC` format) using `BytecodeCompiler.hx`. The compiled bytecode is then executed in a tight register loop inside `VM.hx`.

* **Maximum Execution Performance**: Achieves up to **1,200x speedups** over direct AST tree-walking.
* **Dead Code Elimination (DCE)**: Prunes unused private class methods, unreachable statements after interrupts (`return`, `throw`), and unused pure local variables.
* **Ahead-of-Time (AOT) Method Compilation**: Compiles class methods AOT directly into register bytecode chunks.
* **Bytecode Serialization**: Allows scripts to be compiled once into binary files (`.hxbc`) or compressed buffers and executed instantly without re-parsing source code.
* **Config**: `engine.useVM = true;` (default setting).

---

### Mode Comparison Matrix

| Feature / Metric | AST Interpreter (`useVM = false`) | Bytecode VM (`useVM = true`) |
| :--- | :---: | :---: |
| **Execution Performance** | Baseline Tree-Walking | Up to **1,200x Faster** (Register Loop) |
| **Startup / Parse Time** | Near-Zero | Minor compilation step (or instant from pre-compiled `.hxbc`) |
| **Dead Code Elimination** | No | **Yes** (Prunes dead functions, variables & blocks) |
| **Binary Serialization** | AST Binary Payload | Compact **HXBC Bytecode** (with optional LZ4) |
| **Pre-Compilation CLI** | No | **Yes** (`haxelib run haxiom bc`) |
| **Memory Footprint** | AST Node Trees | Recycled VM Stack Arrays & Frame Pools |

---

---

## 2. Memory Allocation Watchdog & Limits

Haxiom implements a virtualized memory watchdog to protect host applications from memory leaks, runaway allocations, or out-of-memory (OOM) crashes caused by malicious or buggy guest scripts.

### The Logical Allocation Unit System
Because standard Haxe does not expose low-level heap metrics across all compiling targets (such as C++, JS, and HashLink), Haxiom measures memory usage deterministically in **Logical Allocation Units**.

Haxiom monitors and intercepts memory-sensitive operations at runtime, allocating units as follows:
* **Array / Vector Resizing**: Pushing items (e.g. `myarr.push()`) or directly assigning out-of-bounds indices (e.g. `myarr[1000] = val`) tracks allocation units matching the array size expansion.
* **Objects & Collections**: Instantiating maps, lists, JSON structures, or class instances allocates units proportional to their element counts or field counts.
* **Variable Mutations**: Declaring local variables or writing new properties to dynamic objects allocates `1` unit.

### Configuring Memory Limits
The host application can enforce a strict memory threshold:
```haxe
var haxiom = new Haxiom();
haxiom.maxMemory = 500000; // Limit execution to 500,000 logical allocation units
```

* **Safeguard Enforcement**: If the guest script exceeds this threshold during execution, the Haxiom VM/Interpreter halts immediately and throws a `haxiom.ScriptException` with a descriptive message:
  `Runtime Error: Memory limit exceeded (500000 units)`
* **Disabling the Watchdog**: Set `maxMemory` to `0` (the default value) to run scripts with no logical memory checks (subject only to the host's platform-native heap memory constraints).

Persisted input is bounded separately from runtime allocations. `maxPersistedBytes` defaults to 64 MiB for encoded and decoded AST/HXBC payloads, while `maxPersistedDepth` defaults to 512 levels for portable AST JSON. These per-engine limits reject oversized allocations and deeply nested AST input before execution. Set either value to `0` only when unlimited trusted input is required.

### Logical vs. Physical Memory Safety (FFI / Native Allocations)
It is important to distinguish between **logical allocation units** inside Haxiom guest scripts and **physical RAM footprints** allocated on the Host side via the Foreign Function Interface (FFI).
* **Guest Script Allocations**: Direct script allocations (such as an array containing 2.6 million elements) are fully tracked by Haxiom and will trigger the memory watchdog limit immediately during construction.
* **FFI / Host Allocations**: Instantiating a native host-exposed object (such as calling `new openfl.display.BitmapData(2048, 2048)` which allocates 10MB of actual system/GPU RAM) returns a native binary reference. Because Haxiom does not inspect or measure the native host's memory, this native instantiation only counts as **1 logical allocation unit** (for the variable assignment/instantiation step inside the script).
* **Host Protection Practice**: To prevent guest scripts from crashing the Host application through heavy native FFI allocations:
  1. Enforce size/dimension validation directly inside your host-defined constructor wrappers or factory methods.
  2. Maintain host-side counters/pools of heavy exposed assets, throwing a `ScriptException` if a guest script allocates too many heavy instances.

---

---

## 3. LZ4 Bytecode Compression & HXBC Inspector CLI

Haxiom provides pure Haxe LZ4 compression for `.hxbc` bytecode files and an inspection utility for host developers.

### Bytecode Compilation with Compression (`bc -c`)
```bash
# Compile and compress script into LZ4 .hxbc binary format
haxelib run haxiom bc Main.hx optional_key -c
```
* **Pure Haxe Execution**: Uses a 100% target-agnostic LZ4 block compressor (`src/haxiom/LZ4.hx`). Zero external C dependencies.
* **Flag Header**: Sets bit 2 (`FLAG_COMPRESSED = 4`) in the 14-byte `HXBC` binary header.
* **Transparent Loading**: `Haxiom.executeBytecodeBytes()` automatically detects the LZ4 compression flag and decompresses the payload on the fly.

### HXBC Bytecode Inspector (`inspect`)
Host developers can inspect the header, constant pools, and bytecode instructions of compiled `.hxbc` files using the built-in CLI inspector:

```bash
haxelib run haxiom inspect path/to/script.hxbc [key] [--json]
```

#### Sample Output:
```json
{
  "filePath": "script.hxbc",
  "magic": "HXBC",
  "version": 1,
  "isCompressed": true,
  "compressionRatio": "68.4%",
  "constantPoolSize": 42,
  "instructionCount": 128,
  "status": "OK"
}
```

---

## 4. Low-Level VM State Machine (`VMState`)

Haxiom features a low-level engine lifecycle state machine (`VMState`), giving host applications explicit visibility and safeguards across engine execution phases.

```mermaid
graph TD
    UNINIT["VMState.UNINITIALIZED"] -->|"engine.interpret()"| RUNNING["VMState.RUNNING"]
    RUNNING -->|"Top-level script finishes"| IDLE["VMState.IDLE"]
    IDLE -->|"engine.call() / execute()"| RUNNING
    RUNNING -->|"Fiber await()"| SUSPENDED["VMState.SUSPENDED"]
    SUSPENDED -->|"Future resolves"| RUNNING
    RUNNING -->|"Unhandled Error / Budget Limit"| HALTED["VMState.HALTED"]
    HALTED -->|"engine.reset() / new interpret()"| UNINIT
    ANY["ANY STATE"] -->|"engine.dispose()"| DISPOSED["VMState.DISPOSED"]
```

### Lifecycle States (`VMState`)

- **`VMState.UNINITIALIZED`**: Engine instance instantiated; no script evaluated yet.
- **`VMState.RUNNING`**: Actively evaluating AST expression trees or VM bytecode opcodes.
- **`VMState.IDLE`**: Top-level script initialization finished. Scope pools, compiled bytecode, exported functions, and host bindings are retained for zero-overhead method calls or signal execution.
- **`VMState.SUSPENDED`**: Engine execution paused on a cooperative `VMFiber` `await()` suspension while waiting for a `Future` to resolve.
- **`VMState.HALTED`**: Engine halted due to an unhandled script exception, memory limit, or instruction budget limit.
- **`VMState.DISPOSED`**: Terminal state following `engine.dispose()`. All internal scopes and instance resources are freed.

### Host API & State Management
- **State Property**: Query `engine.state` (returns `VMState`).
- **State Guards**: Executing code on a `DISPOSED` engine throws an explicit exception (`"Cannot execute on disposed Haxiom engine instance"`).
- **Resetting Engine State**: `engine.reset()` clears halted error flags and resets `engine.state` to `UNINITIALIZED`. Note that calling `reset()` on a `DISPOSED` engine is a safe no-op (`DISPOSED` remains terminal).
- **Auto-Reset Re-Evaluation**: Calling `engine.interpret(newScript)` on a `HALTED` engine automatically resets state to `UNINITIALIZED` prior to executing the new script.
