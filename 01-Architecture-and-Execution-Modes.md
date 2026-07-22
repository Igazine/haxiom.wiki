# Architecture & Execution Modes

Comprehensive guide to Haxiom's dual-engine architecture (AST Interpreter vs. HXBC Bytecode VM), execution pipeline, memory limits, and bytecode compression.

## Table of Contents

- [1. Memory Allocation Watchdog & Limits](#1-memory-allocation-watchdog--limits)
- [2. LZ4 Bytecode Compression & HXBC Inspector CLI](#2-lz4-bytecode-compression--hxbc-inspector-cli)

---

## 1. Memory Allocation Watchdog & Limits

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

### Logical vs. Physical Memory Safety (FFI / Native Allocations)
It is important to distinguish between **logical allocation units** inside Haxiom guest scripts and **physical RAM footprints** allocated on the Host side via the Foreign Function Interface (FFI).
* **Guest Script Allocations**: Direct script allocations (such as an array containing 2.6 million elements) are fully tracked by Haxiom and will trigger the memory watchdog limit immediately during construction.
* **FFI / Host Allocations**: Instantiating a native host-exposed object (such as calling `new openfl.display.BitmapData(2048, 2048)` which allocates 10MB of actual system/GPU RAM) returns a native binary reference. Because Haxiom does not inspect or measure the native host's memory, this native instantiation only counts as **1 logical allocation unit** (for the variable assignment/instantiation step inside the script).
* **Host Protection Practice**: To prevent guest scripts from crashing the Host application through heavy native FFI allocations:
  1. Enforce size/dimension validation directly inside your host-defined constructor wrappers or factory methods.
  2. Maintain host-side counters/pools of heavy exposed assets, throwing a `ScriptException` if a guest script allocates too many heavy instances.

---

---

## 2. LZ4 Bytecode Compression & HXBC Inspector CLI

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
Host application developers can inspect compiled `.hxbc` files to verify binary integrity, compression ratio, slot requirements, and debug symbols:
```bash
haxelib run haxiom inspect Main.hxbc [optional_key]
```

**Inspector Output Example**:
```
==================================================
              HAXIOM HXBC INSPECTOR               
==================================================
 File Path:                 Main.hxbc
 Total File Size (Disk):    504 bytes
 Uncompressed Payload Size: 1420 bytes
 LZ4 Compression Ratio:     64.5% saved
 HXBC Version:              1
 Max Slots Required:        12
 Asynchronous:             NO
 Encrypted:                 NO
 LZ4 Compressed:            YES
 Checksum:                  0x3A2B1C4D
--------------------------------------------------
 Instruction Count:         142
 Constant Pool Size:        8
 Debug Symbols:             4
 Position Mapping:          18 entries
--------------------------------------------------
 Included Source Files (2):
   * Main.hx
   * utils/MathUtils.hx
--------------------------------------------------
 Compiled Script Types & Declarations (2):
   + package my.app
   + class Player extends Entity implements IRenderable [2 fields, 3 methods: new, update, draw]
--------------------------------------------------
 Bytecode Status:    VALID & SUITABLE FOR HOST RUNTIME
==================================================
```

#### Automated Script Inspection (JSON Format)
For automated 3rd-party script auditing in host tools or pipelines, JSON output can be requested via environment variable `HAXIOM_INSPECT_JSON=1` or the `--json` flag:

```bash
# Via CLI flag
haxelib run haxiom inspect Main.hxbc --json

# Via environment variable
HAXIOM_INSPECT_JSON=1 haxelib run haxiom inspect Main.hxbc
```

**JSON Output Example**:
```json
{
  "filePath": "Main.hxbc",
  "fileSize": 504,
  "uncompressedPayloadSize": 1420,
  "compressionRatio": "64.5%",
  "version": 1,
  "maxSlots": 12,
  "isAsync": false,
  "isEncrypted": false,
  "isCompressed": true,
  "checksum": "0x3A2B1C4D",
  "instructionCount": 142,
  "constantPoolSize": 8,
  "debugSymbolCount": 4,
  "positionMappingCount": 18,
  "debugSymbols": [
    { "slot": 0, "name": "val", "startIp": 2, "endIp": 15 }
  ],
  "sourceFiles": [
    "Main.hx",
    "utils/MathUtils.hx"
  ],
  "compiledTypes": [
    { "kind": "package", "name": "my.app" },
    {
      "kind": "class",
      "name": "Player",
      "parent": "Entity",
      "interfaces": ["IRenderable"],
      "fieldCount": 2,
      "methodCount": 3,
      "methods": ["new", "update", "draw"]
    }
  ],
  "status": "VALID"
}
```

#### Programmatic Engine Inspection API (`Haxiom.inspectBytecode`)
Host applications embedding Haxiom as a library can programmatically inspect bytecode `haxe.io.Bytes` **before execution** using `Haxiom.inspectBytecode(bytes, key)` or `haxiom.inspect(bytes, key)`:

```haxe
import haxiom.Haxiom;
import haxiom.HXBCInfo;

var bytes = sys.io.File.getBytes("Script.hxbc");

// Inspect metadata & structures without executing code
var info:HXBCInfo = Haxiom.inspectBytecode(bytes /*, optionalKey */);

if (info.status == "ENCRYPTED") {
    trace("Script payload is encrypted! Key required.");
} else if (info.status == "VALID") {
    trace('Uncompressed size: ${info.uncompressedPayloadSize} bytes');
    trace('RAM slot requirement: ${info.maxSlots} slots');
    trace('Included source files: ' + info.sourceFiles.join(", "));
    
    // Audit compiled classes & methods
    for (t in info.compiledTypes) {
        if (t.kind == "class") {
            trace('Found class ${t.name} extending ${t.parent} with methods: ' + t.methods.join(", "));
        }
    }
}
```

---