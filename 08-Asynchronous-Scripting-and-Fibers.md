# Asynchronous Scripting & Cooperative Fibers

Non-blocking asynchronous script execution using user-land cooperative fibers (`VMFiber`) and implicit `HaxiomHost.await()` detection.

## Table of Contents

- [1. Asynchronous Scripting (Fibers) & Implicit Async Detection](#1-asynchronous-scripting-fibers--implicit-async-detection)

---

## 1. Asynchronous Scripting (Fibers) & Implicit Async Detection

### The Mechanism
Haxiom supports non-blocking cooperative asynchronous execution. Unlike native platforms that use OS-level threads or standard Haxe which relies on callbacks or native async macros, Haxiom executes guest code on user-land virtual machine **Fibers** (`VMFiber`).

### Implicit Async Detection
No function annotation or metadata (like `@:haxiom.async`) is required. The Haxiom compiler automatically pre-scans function/closure bodies during the Ahead-of-Time (AOT) bytecode compilation pass. If the expression contains a call to `HaxiomHost.await(future)`, the function is marked as `isAsync = true`. 

When called, the function immediately returns a promise-like `Future` to the caller.

### How Fiber Suspension Works
1. When a function executes `HaxiomHost.await(future)`:
2. The VM checks if the future is resolved. If so, it continues execution synchronously.
3. If the future is pending, the VM pauses execution of the current instruction loop, grabs the active VM stack, registers/locals, and call-frame pointers, and stores them in the `VMFiber` object.
4. The VM execution loop yields control back to the host application (allowing the main loop or game engine to render frames).
5. The VM registers a completion callback on the pending `Future`. When the future completes, it restores the `VMFiber` stack and frames, and calls `executeLoop` to resume execution from the exact instruction it paused on.

#### Guest Script Example:
```haxe
class QuestBehavior {
    public static function runQuest() {
        trace("Walking to quest giver...");
        HaxiomHost.await(Player.walkTo(100, 200)); // Suspends fiber
        
        trace("Player arrived. Displaying text dialogue...");
        HaxiomHost.await(Dialogue.show("Greetings traveler!")); // Suspends fiber
        
        trace("Quest dialogue completed.");
    }
}
```

---