# Developer Preview Support & Test Matrix

This page defines what the current Haxiom developer preview is expected to support, which workflows are part of the active release gate, and which areas should still be treated as unstable.

The intent is practical: a developer-preview build should prove that the advertised engine paths work on the important targets before changes are published.

---

## Supported Targets

The active developer-preview target matrix is:

| Target | Status |
| --- | --- |
| CPP / HXCPP | Primary supported target |
| JavaScript | Primary supported target |
| Neko | Fast local VM sanity target |

Lua and JVM are not part of the active developer-preview gate. They may compile or run in some states, but they are not release blockers until they are restored to the platform matrix.

---

## Supported Workflows

The following workflows are expected to work on the active targets:

- AST interpretation through `Haxiom.interpret()` with `useVM = false`.
- VM execution through `Haxiom.interpret()` with `useVM = true`.
- AST byte persistence through `compileToASTBytes()` and `executeASTBytes()`.
- HXBC bytecode persistence through `compileToBytecodeBytes()` and `executeBytecodeBytes()`.
- HXBC compression through the `compress` argument and the bytecode CLI `-c` option.
- Bytecode inspection through `Haxiom.inspectBytecode()` and `haxelib run haxiom inspect`.
- Rejection of malformed or oversized persisted AST and HXBC input before execution.
- Embedded script resources through `@:haxiom.resource`, including binary `Bytes` payloads.
- Host interop through globals, exposed values, exposed classes, extern declarations, and macro-based package exposure.
- Sandbox-oriented behavior covered by the current tests: blocked host access, instruction limits, memory limits, caller identification, and namespace halting.
- Async/await VM behavior covered by the current async suite.
- DCE as the default optimization behavior, with `enableDCE = false` available as an opt-out.

---

## Stability Boundaries

The following are not stable API promises in this developer preview:

- Exact AST object shape and internal enum layout.
- HXBC binary format compatibility across future preview versions.
- Optimizer internals and exact bytecode instruction sequences.
- Debug symbol format and locals dump layout.
- Complete Haxe language compatibility.
- Behavior on targets outside the active matrix.

Host applications should treat source scripts and bytecode payloads as portable within the same preview generation, but not as a permanent binary compatibility format.

## Execution Mode Security

New `Haxiom` instances use VM mode by default. AST execution requires explicitly setting `useVM = false`.

The bytecode VM is the production execution path for untrusted scripts, deeply recursive workloads, and persisted HXBC payloads. Guest calls, constructors, accessors, declaration initializers, guards, and abstract operators execute through VM-managed frames so guest recursion does not consume the host call stack.

The AST interpreter remains supported for compatibility, diagnostics, and parser-level regression testing. It is a recursive tree-walking evaluator and is not a stack-safe security boundary for adversarial or deeply recursive input. Host applications executing untrusted scripts must use VM mode and keep the applicable instruction and memory limits enabled.

---

## Runtime Isolation Rule

Haxiom runtime state is instance-based by design. Runtime mutable state must not be stored in `static` fields.

Static helper or factory functions are acceptable when they return new instances or operate only on arguments. Haxe macros may use static structure where required by macro conventions, because macro execution happens at host compile time rather than inside a running Haxiom engine instance.

This rule exists because Haxiom does not implement thread-safety primitives internally. Separate Haxiom instances must remain isolated from each other.

---

## Current Test Gates

The current release gates are `.hxml` based:

| Gate | Purpose |
| --- | --- |
| `haxe test_release.hxml` | Sequential aggregate for the developer-preview release bar. |
| `haxe build.hxml` | Fast local sanity gate using the failure-isolation suite on the interpreter target. |
| `haxe test_full.hxml` | Full interpreter gate plus bytecode CLI smoke tests. |
| `haxe test_platforms.hxml` | Active CPP, JavaScript, and Neko platform gate. |
| `haxe test_cli.hxml` | Bytecode CLI compile, inspect, and compressed bytecode smoke test. |

Persisted loaders default to a 64 MiB encoded/decoded size limit through `maxPersistedBytes`. Portable AST JSON additionally defaults to a nesting limit of 512 through `maxPersistedDepth`. Both limits are instance-based and can be set to `0` for explicitly trusted unlimited input.

A developer-preview build should pass all active gates without intentionally commented-out tests or temporary try/catch wrappers that mask failing internal tests.

---

## Regression Sample Policy

Regression samples should be small guest scripts that prove one behavior through every supported execution path:

- AST interpretation.
- VM interpretation.
- AST byte persistence.
- Raw HXBC bytecode.
- Compressed HXBC bytecode.

Cross-target regression samples should avoid host filesystem access unless the test is explicitly gated for `sys` targets. Prefer deterministic scalar, array, object, or string results that can be asserted the same way on CPP, JavaScript, and Neko.

---

## Byte Resources

Haxiom scripts can embed binary data through `Bytes`-typed resources. Any persistence or inspection path that serializes structured data must preserve those bytes explicitly, usually by converting binary payloads to a text-safe representation such as Base64 before writing JSON or other text formats.

Raw bytecode payloads are binary and do not need JSON-compatible encoding internally, but JSON inspection, debug output, generated manifests, and AST persistence helpers must not assume that every script resource is plain text.
