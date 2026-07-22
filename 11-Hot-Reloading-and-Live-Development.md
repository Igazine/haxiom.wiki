# Hot-Reloading & Live Script Development

Sub-second live hot-reloading architecture, `haxiom.dispose()` lifecycle, cache flushing, and fault-tolerant development workflows.

## Table of Contents

- [1. Hot-Reloading & Live Script Development](#1-hot-reloading--live-script-development)

---

## 1. Hot-Reloading & Live Script Development

Haxiom is designed from the ground up for sub-millisecond script reloading. Because Haxiom operates as an isolated, sandboxed VM/Interpreter inside your Haxe application, host applications can implement live hot-reloading (e.g. updating UI layouts, game balance scripts, or event handlers on the fly) **without restarting the host application process**.

### Core Engine APIs for Hot-Reloading

1. **`haxiom.dispose()`** *(Primary Host API)*:
   Completely tears down the active engine instance. Recycles allocated scope pools, terminates running fibers/threads, unbinds closures, and sets `interp.disposed = true` so any lingering callbacks from the old script safely abort. Calling `dispose()` automatically invokes all internal cache and namespace cleanup routines.

2. **Internal Cleanup Routines** *(Executed automatically by `dispose()` / new engine instances)*:
   - **`haxiom.clearASTCache()`**: Flushes internal AST parse caches so newly modified script files are re-parsed from disk instead of using cached AST structures *(handled automatically internally)*.
   - **`haxiom.clearHaltedNamespaces()`**: Clears all namespace halt flags after a script crash so hot-reloaded scripts execute cleanly *(handled automatically internally)*.

---

### Complete Host Hot-Reloading Implementation Pattern

```haxe
class UIHostApplication {
    var haxiom:Haxiom;
    var uiContainer:SandboxedContainer;
    var scriptPath:String = "scripts/UIBuilder.hx";

    public function new() {
        uiContainer = new SandboxedContainer(stage);
        setupWatcher();
        reloadScript();
    }

    function setupWatcher() {
        // Watch for file modifications on disk (or hotkey trigger)
        FileWatcher.watch(scriptPath, function() {
            trace("Hot-reloading " + scriptPath + "...");
            reloadScript();
        });
    }

    public function reloadScript():Void {
        // 1. Clear current UI elements from host stage
        uiContainer.removeChildren();

        // 2. Dispose old engine instance (if exists)
        if (haxiom != null) {
            haxiom.dispose();
        }

        // 3. Create fresh Haxiom engine instance
        haxiom = new Haxiom();
        haxiom.setGlobal("ScriptContext", { container: uiContainer });

        // 4. Read updated source and interpret
        var updatedSource = sys.io.File.getContent(scriptPath);
        haxiom.interpret(updatedSource);
    }
}
```

---

---