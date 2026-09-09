# Host Security & Sandboxing Architecture

Complete security reference for sandboxing host objects, property walk protection (`setFieldAccessFilter`), secure host globals, instruction budgets (`maxInstructions`), and meta-scripting risks.

## Table of Contents

- [1. Sandboxing Host Objects (The Proxy/Wrapper Pattern)](#1-sandboxing-host-objects-the-proxywrapper-pattern)
- [2. Deterministic Loop & Instruction Safeguard](#2-deterministic-loop--instruction-safeguard)
- [3. Meta-Scripting & Sandboxing Risks](#3-meta-scripting--sandboxing-risks)
- [4. Secure Host Globals (Final-by-Default `setGlobal`)](#4-secure-host-globals-final-by-default-setglobal)
- [5. Sandboxing Architecture: Whitelist Guards vs. Proxy Patterns](#5-sandboxing-architecture-whitelist-guards-vs-proxy-patterns)
- [6. Host Security & Property Walk Protection (`setFieldAccessFilter`)](#6-host-security--property-walk-protection-setfieldaccessfilter)
- [7. Handling Return Types & Fluent API Method Chains](#7-handling-return-types--fluent-api-method-chains)
- [8. Host-Side Script Caller Identification (`engine.currentCaller`)](#8-host-side-script-caller-identification-enginecurrentcaller)

---

## 1. Sandboxing Host Objects (The Proxy/Wrapper Pattern)

### The Challenge
If you pass a raw native host object (like a Feathers UI `LayoutGroup` or OpenFL `Sprite`) directly to the guest script (e.g. as a global variable), the script can access any of its native properties at runtime (such as `.parent`, `.stage`, or parent application instances). This allows scripts to walk up the visual tree, potentially escaping the sandbox, even if the variable in the script is annotated with a restrictive interface type like `ILayoutGroup` (which doesn't define those properties).

### Why this happens
1. **Dynamic Runtime Reflection**: Haxiom resolves guest field accesses at runtime using dynamic reflection (`Reflect.getProperty`) on the native object reference.
2. **Optional Static Checking**: By default, type annotations (such as `var container:ILayoutGroup`) are verified only at assignment boundaries (casts and assignments) at runtime. However, if compile-time static type checking is explicitly enabled (`enableStaticTypes = true`), the compiler enforces strict member access and signature validation at compile time, rejecting unauthorized property reads.

### The Solution
Instead of passing the raw native object, **pass a wrapper/proxy object** from the host. This proxy should only expose the specific whitelisted methods and delegate them back to the native object.

#### Host Code Setup (Safe):
```haxe
// Inside your Haxe Host application
function registerGlobals(haxiom:Haxiom) {
    var myGroup = new feathers.controls.LayoutGroup();
    haxiom.setGlobal("ScriptContext", {
        container: {
            // Only expose the specific whitelisted interface methods:
            addChild: function(child:feathers.core.FeathersControl) {
                myGroup.addChild(child); // Delegate to the native container
            }
        }
    });
}
```

#### Guest Script Behavior:
```haxe
class Sandboxing {
    static public function main() {
        var container:ILayoutGroup = ScriptContext.container;
        
        // This will successfully delegate to the native container:
        container.addChild(new Button("Safe Button"));
        
        // This will return null (or throw a runtime field-not-found error 
        // if properties of parent are accessed), since the proxy doesn't have it:
        var parentObj = container.parent; 
        trace(parentObj); // null
    }
}
```

---

---

## 2. Deterministic Loop & Instruction Safeguard

To protect host applications from hanging or locking due to infinite loops (`while(true)`, deep/infinite recursion, etc.) in guest scripts, Haxiom provides a deterministic execution limit safeguard.

### The Mechanism
Haxiom counts the number of operations/instructions executed at runtime. 
* **AST Mode**: Increments the operation counter at the start of every node evaluation.
* **VM Mode**: Increments the counter at the start of every VM bytecode instruction loop cycle.

If the operation count exceeds the specified threshold, the execution terminates immediately and throws a standard `haxiom.ScriptException` containing the active call stack at the threshold breach.

Because it is based on instruction counts rather than time, it is **100% deterministic and platform-independent**, meaning it behaves identically across different CPU speeds, devices, and browser execution environments.

### Host Integration Example
Set the `maxInstructions` property on the `Haxiom` instance (the default is `0`, which disables the safeguard / allows unlimited execution):

```haxe
var engine = new Haxiom();
engine.useVM = true;

// Set maximum instructions allowed per execution (e.g. 50,000 operations)
engine.maxInstructions = 50000;

try {
    engine.interpret("
        class LoopTest {
            static public function main() {
                var count = 0;
                while (true) {
                    count++; // Will exceed 50,000 operations quickly
                }
            }
        }
    ", new haxiom.ScriptContext("LoopTest"));
} catch (e:haxiom.ScriptException) {
    trace("Caught infinite loop safeguard: " + e.message);
    // Outputs: Runtime Error: Instruction limit exceeded (50000 ops) at ...
}
```

---

---

## 3. Meta-Scripting & Sandboxing Risks

### The Challenge of Meta-Scripting
Meta-scripting refers to initializing a Haxiom engine *inside* a running Haxiom guest script (e.g. `var nested = new haxiom.Haxiom();`). 

> [!WARNING]
> **Meta-scripting is NOT RECOMMENDED** due to the security and stability risks it introduces:
> 1. **Sandbox Escapes**: A guest script could instantiate a fresh engine without the host's whitelist restrictions, bypassing security constraints.
> 2. **Native Stack Overflow**: Recursive engine nesting (evaluating a script that spawns an engine to evaluate itself) will quickly exhaust the single-threaded Haxe call stack, causing a hard native crash.

### How it is Controlled
By default, the engine blocks guest scripts from accessing `haxiom.Haxiom`. Meta-scripting is not denied programmatically, but is **only possible** if the host explicitly exposes the class via FFI:
```haxe
engine.registerClass("haxiom.Haxiom", haxiom.Haxiom);
```

If meta-scripting is explicitly exposed, implementing external safeguards (such as limiting nesting depth, enforcing strict instruction limits, and copying whitelists to nested instances) is highly recommended. Enforcing these external sandbox boundaries is outside of Haxiom's core scope.

---

---

## 4. Secure Host Globals (Final-by-Default `setGlobal`)

### The Concept
When the Host application injects variables into the guest script using `setGlobal`, these variables are declared as **final (read-only) by default**. This prevents guest scripts from accidentally or maliciously re-assigning top-level Host variables (which could break Host execution state or leak resources).

### Usage and Override
To support cases where a variable needs to be mutable and bi-directional (allowing guest scripts to write values back to the Host application):
1. **Read-Only (Default)**: Call `setGlobal` with two arguments. Any attempt by a guest script to re-assign the variable will throw a compilation or runtime error.
   ```haxe
   engine.setGlobal("root", mySprite); // Read-only. Script cannot do "root = null;"
   ```
2. **Mutable / Writable**: Pass `true` as the third parameter (`isMutable:Bool`).
   ```haxe
   engine.setGlobal("score", 0, true); // Mutable. Script can run "score = 100;" to update host state.
   ```

### Reference Mutability vs. Variable Binding

It is important to understand the boundary between **variable binding finality** and **underlying object reference mutability** (which is standard Haxe behavior):

1. **Immutable Binding (Default)**: Overwriting the top-level variable reference itself is strictly blocked.
   ```haxiom
   myobj = {}; // BLOCKED: throws "Cannot reassign final variable myobj"
   ```
2. **Mutable Members**: Accessing and mutating the properties or nested fields of a host-defined object is **permitted** by default and directly mutates the actual native instance on the Host.
   ```haxiom
   myobj.name = "john";      // SUCCESS: Mutates myobj.name on the Host
   nestedobj.age = 44;       // SUCCESS: Mutates nestedobj.age on the Host
   nestedobj.sub.name = "X"; // SUCCESS: Mutates nestedobj.sub.name on the Host
   ```

### Sandbox Security: Enforcing Member Immutability via Proxies

If you expose a Host object and need to guarantee that its fields/properties cannot be modified by the script, use **proxy/wrapper objects** to hide setters and expose read-only getter functions or restricted properties:

#### Recommended Safe Wrapper Pattern:
```haxe
var myData = { age: 33, name: "tamas" };

// Safe wrapper to expose to guest scripts:
var safeProxy = {
    // Only expose read-only getters:
    getAge: function() return myData.age,
    getName: function() return myData.name
};

engine.setGlobal("myObj", safeProxy); // Script can read via myObj.getAge() but cannot mutate myData fields!
```

---

---

## 5. Sandboxing Architecture: Whitelist Guards vs. Proxy Patterns

Haxiom utilizes two complementary levels of sandboxing to maintain host security while allowing fine-grained scripting flexibility:

### A. Type-Level Sandboxing (The Whitelist Guard)
* **Objective**: Restrict what native Haxe classes/types (and by extension, system APIs, libraries, and filesystems) are accessible to the guest script.
* **Mechanism**: When `importWhitelist` is active:
  * Guest scripts can only import or resolve classes that are explicitly listed.
  * Haxiom's runtime (`Interp.evalField` and `Interp.assignField`) blocks field reads, field writes, and method executions on raw instances of any class not in the whitelist, throwing a `Security Error`.
  * Deep serialization validation (`checkSafeToSerialize`) recursively inspects structures passed to JSON/Serializer methods, blocking escapes.

### B. Field-Level Sandboxing (The Proxy/Wrapper Pattern)
* **Objective**: Expose native objects (e.g. `Sprite`) while selectively restricting access to dangerous properties (like `.parent` or `.stage`) that the script could walk to escape the sandbox.
* **Mechanism**: 
  * If a class is whitelisted, the script has full access to all fields on its instances.
  * To restrict this access, the host wraps the native instance in an anonymous object proxy (which has no class name and bypasses class-level whitelisting, but only defines a subset of safe fields).

### Sandboxing Coexistence Matrix

| Protection Level | Target Scope | Implementation Strategy |
| :--- | :--- | :--- |
| **Class/Type Isolation** | Prevent access to entire packages (e.g., `sys.io.File`) | Omit from `importWhitelist` |
| **Method/Field Restriction** | Expose an object but hide specific fields (e.g., hide `Sprite.parent`) | Wrap native objects in an anonymous structure proxy |

---

---

## 6. Host Security & Property Walk Protection (`setFieldAccessFilter`)

When passing host objects or display containers to guest scripts, scripts might attempt to access host ancestors by traversing properties like `.parent.parent`, `.stage`, or `.root`. Haxiom provides multiple layers of defense to prevent scripts from hijacking or escaping to host objects.

### 1. Host Property Filter API (`haxiom.setFieldAccessFilter`)

`setFieldAccessFilter` registers an engine-instance security callback that intercepts every property/field lookup across both VM bytecode execution and AST interpretation modes.

#### Key Mechanics:
- **Instance-Scoped**: `setFieldAccessFilter` applies specifically to the `Haxiom` engine instance it is registered on.
- **Target Object Differentiation**: The callback receives `(target:Dynamic, field:String) -> Bool`.
  - **Guest Script Objects** (classes/structs declared inside guest scripts) are instances of `haxiom.HaxiomTypes.HaxiomInstance`.
  - **Host Native Objects** (OpenFL `DisplayObject`, `Stage`, C++/JS native objects) are **not** `HaxiomInstance`.

`HaxiomInstance` is exposed for runtime identity checks only. Its class descriptor, field storage, generic bindings, and constructors are engine-private and must not be inspected or modified by host applications.

By checking `Std.isOfType(target, HaxiomInstance)`, your filter can allow script-created objects to use fields freely while restricting access only on host native objects:

```haxe
import haxiom.HaxiomTypes.HaxiomInstance;
import openfl.display.DisplayObject;

var haxiom = new Haxiom();

haxiom.setFieldAccessFilter(function(target:Dynamic, field:String):Bool {
    // 1. Allow guest script objects (created inside Haxiom) to access all fields
    if (Std.isOfType(target, HaxiomInstance)) {
        return true; 
    }

    // 2. Target is a HOST Native Object (e.g. openfl.display.DisplayObject)
    if (field == "stage" || field == "root") {
        return false; // Deny access to host stage/root -> Throws Security Error!
    }

    // 3. Deny '.parent' property walks if target is a host native DisplayObject
    if (field == "parent" && Std.isOfType(target, DisplayObject)) {
        return false; // Deny escaping above host display objects!
    }

    return true; // Allow all other host field accesses
});
```

#### What happens inside guest scripts:
```haxiom
var mySprite = new Sprite();
container.addChild(mySprite);

trace(mySprite.stage);        // Throws: Security Error: Access to field "stage" is forbidden
trace(mySprite.parent.parent); // Throws: Security Error: Access to field "parent" is forbidden
```

### 2. Boundary Node Container Masking (`SandboxedContainer`)

For display frameworks like OpenFL or Feathers UI, create a `SandboxedContainer` boundary node by overriding `get_parent()` and `get_stage()` so property walks above the container boundary return `null`:

```haxe
package myapp.display;

import openfl.display.DisplayObject;
import openfl.display.DisplayObjectContainer;
import openfl.display.Sprite;
import openfl.display.Stage;

/**
 * A security-sandboxed DisplayObjectContainer wrapper for OpenFL / Lime applications.
 * Acts as a boundary root node for guest scripts, masking `.parent` and `.stage`
 * calls on the boundary container so scripts cannot walk up the host display tree.
 */
class SandboxedContainer extends Sprite {
    /** The real host parent container that actually holds this SandboxedContainer on the stage */
    public var realHostParent:Null<DisplayObjectContainer> = null;

    public function new(?realParent:DisplayObjectContainer) {
        super();
        this.realHostParent = realParent;
        if (realParent != null) {
            realParent.addChild(this);
        }
    }

    /**
     * Override parent getter: Returns null so guest scripts treating this container 
     * as a parent see it as the root of the display hierarchy.
     */
    override public function get_parent():DisplayObjectContainer {
        return null; // Masks the host parent from guest scripts!
    }

    /**
     * Override stage getter: Returns null so guest scripts cannot access host Stage properties.
     */
    override public function get_stage():Stage {
        return null; // Masks the host stage from guest scripts!
    }
}
```

#### How Host Code Registers `SandboxedContainer`:
```haxe
// Pass the sandboxed container instance to guest scripts
var sandboxNode = new SandboxedContainer(mainAppStageContainer);
haxiom.setGlobal("ScriptContext", {
    container: sandboxNode
});
```

#### What happens inside Guest Scripts:
```haxiom
var mySprite = new Sprite();
ScriptContext.container.addChild(mySprite);

trace(mySprite.parent);        // Output: [object SandboxedContainer]
trace(mySprite.parent.parent); // Output: null (get_parent() returned null!)
trace(mySprite.parent.stage);  // Output: null (get_stage() returned null!)
```

### 3. Golden Rule: Expose Custom Proxies, Not Raw Native Classes

To achieve **100% airtight security and sandboxing**, the recommended architectural pattern is to **never expose core system or engine classes directly** (`sys.net.Socket`, `openfl.display.DisplayObjectContainer`, etc.) to guest scripts. Instead, expose 100% custom proxy interfaces, proxy objects, and custom wrapper functions.

#### Principle 1: Display & UI Sandboxing via Custom Proxies
Rather than exposing core display classes like `openfl.display.DisplayObjectContainer` or `openfl.display.Stage`, expose a custom proxy container with dedicated wrapper functions:

```haxe
// Host Proxy Setup — Raw DisplayObjectContainer is NEVER exposed to guest scripts!
haxiom.setGlobal("ScriptContext", {
    sandboxedContainer: {
        addChild: function(childControl:CustomControl) {
            hostNativeContainer.addChild(childControl.getNativeControl());
        }
    }
});
```

#### Principle 2: Networking & System Sandboxing via Proxy Functions
Do **not** expose low-level system classes like `sys.net.Socket` or `sys.io.File` to guest scripts. Instead, create high-level host proxy functions that encapsulate and validate networking operations:

```haxe
// Host Proxy Setup — sys.net.Socket is NEVER exposed to scripts!
haxiom.setGlobal("NetworkAPI", {
    sendGamePacket: function(packetType:String, payloadJson:String):Void {
        // Validate packet format on host side before sending
        if (isValidPacket(packetType, payloadJson)) {
            hostSecureSocket.write(packetType, payloadJson);
        }
    }
});
```

#### Why Proxy Sandboxing is 100% Secure:
1. **Zero Attack Surface**: Guest scripts cannot instantiate or walk properties of native classes because `sys.net.Socket` or `openfl.display.Stage` are never whitelisted or made accessible.
2. **Host Input Validation**: Every action executed by guest scripts passes through host-controlled proxy functions where parameter validation and permission checks are enforced.
3. **Decoupled Engine API**: Guest scripts interact with stable, domain-specific proxy interfaces rather than internal implementation details of the host framework.

---

---

## 7. Handling Return Types & Fluent API Method Chains

### The Challenge of Returned Helper Objects

When host developers expose a library entry point (e.g. `engine.exposeClass("motion.Actuate", motion.Actuate)`), guest scripts often call methods that return instances of **internal helper classes from child packages** that were not explicitly registered.

A classic real-world example is Haxe's `Actuate` tweening library:

```haxe
// Host exposes the main entry point:
engine.exposeClass("motion.Actuate", motion.Actuate);
```

Guest script code executes:
```haxe
motion.Actuate.tween(mySprite, 1.0, {alpha: 0.0}).onComplete(myCallback);
```

#### Why a Security Error Occurs:
1. `Actuate.tween(...)` executes successfully and returns an instance of `motion.actuators.SimpleActuator` (or `GenericActuator`).
2. The script attempts to evaluate `.onComplete(...)` on that returned actuator object.
3. Haxiom checks whether `motion.actuators.SimpleActuator` is whitelisted.
4. Because `SimpleActuator` resides in `motion.actuators.*` and was not explicitly whitelisted, Haxiom's sandbox blocks access and throws a Security Error.

#### Example 2: Property Getters Returning Un-Exposed Helper Objects (`Sprite.graphics`)

A similar situation occurs when accessing object properties that return un-exposed host types:
```haxe
// Host exposes Sprite:
engine.exposeClass("openfl.display.Sprite", Sprite);
```
Guest script code executes:
```haxe
var g = canvas.graphics; // canvas is an openfl.display.Sprite
g.clear();               // canvas.graphics returns an openfl.display.Graphics instance
```
Even though `Sprite` is exposed, `Graphics` (`openfl.display.Graphics`) is a separate host class. Accessing `.clear()` on `g` throws a Security Error unless `Graphics` is explicitly exposed via `engine.exposeClass("openfl.display.Graphics", Graphics)`.

#### Can Exposing & Whitelisting Function Return Types Be Done Automatically?

**No.** Automatically whitelisting returned types would compromise Haxiom's core security model.

If Haxiom automatically whitelisted any type returned by an exposed function, an easily overlooked host method, helper library, or base class getter could return a system-sensitive host object (such as `sys.io.File`, `sys.net.Socket`, or a root application handle). Automatically granting guest scripts field access to every transitively returned type would open unintended attack vectors, undermining the strict sandbox guarantees Haxiom is built to enforce.

For this reason, **all exposed types and packages must remain explicit**. Host developers maintain full, intentional control over which native surfaces guest scripts can access.

---

### Smart Actionable Diagnostic Security Errors

To ensure developers are not left guessing why a return object was blocked, Haxiom provides **actionable diagnostic security error messages** that state the exact non-whitelisted class name and print the precise copy-paste code snippet needed to allow access:

```text
Security Error: Access to field "onComplete" is not allowed on non-whitelisted class "motion.actuators.SimpleActuator".
Hint: To allow field access to this class in your host application, add:
  haxiom.exposePackage("motion.actuators.*") or haxiom.exposeClass("motion.actuators.SimpleActuator", motion.actuators.SimpleActuator)
```

---

### How to Expose Packages & Helper Return Objects

To resolve security blocks on fluent return objects while preserving strict security:

1. **Expose the Specific Package Pattern (`exposePackage`)**:
   ```haxe
   engine.exposeClass("motion.Actuate", motion.Actuate);
   engine.exposePackage("motion.actuators.*"); // Allows field access to all actuators returned by Actuate
   ```

2. **Expose the Specific Class (`exposeClass`)**:
   ```haxe
   engine.exposeClass("motion.actuators.SimpleActuator", motion.actuators.SimpleActuator);
   ```

---

---

## 8. Host-Side Script Caller Identification (`engine.currentCaller`)

Host applications often need to verify which guest script, module, method, and source line triggered a native FFI function call (e.g. for security auditing, action logging, or context-aware permission checks).

Haxiom provides the `engine.currentCaller` instance property on the host engine.

### `ScriptStackFrame` Data Structure

```haxe
typedef ScriptStackFrame = {
    var file:String;        // e.g. "scripts/SnakeGame.hx"
    var className:String;   // e.g. "SnakeGame"
    var methodName:String;  // e.g. "update"
    var line:Int;           // e.g. 195
    var column:Int;         // e.g. 4
}
```

### Usage Example

```haxe
// Expose a host function:
engine.exposeValue("saveGame", function(slotId:Int) {
    var caller:ScriptStackFrame = engine.currentCaller;
    
    if (caller != null) {
        trace('Save requested by ${caller.className}.${caller.methodName} at ${caller.file}:${caller.line}:${caller.column}');
    } else {
        trace("Save called natively by host application code.");
    }
});
```

### Key Behavioral Rules:
* **Host-Only Access**: `engine.currentCaller` is strictly an engine instance property on the host side. Guest scripts have zero access to stack inspection.
* **`null` Return on Native Host Calls**: Returns `null` whenever the host function is invoked directly by native host code or when the script engine is idle.
* **Real-Time Stack Tracking**: Evaluates live execution call frames. Resets to `null` the instant FFI function execution finishes and returns control across the FFI boundary.
* **Cooperative Fiber & Async Parity**: Cooperative fibers (`VMFiber`) preserve call stack frames across `HaxiomHost.await()` points. When a suspended fiber resumes and calls a host method, `engine.currentCaller` accurately identifies the post-await line and column coordinates.

> [!TIP]
> **Unified Host API Family**:
> Haxiom features a clean, unified `expose...` host API family:
> - `haxiom.exposeClass("fq.Name", ClassRef)` (alias for `registerClass`)
> - `haxiom.exposeEnum("fq.Name", EnumRef)` (alias for `registerEnum`)
> - `haxiom.exposeValue("globalName", value)` (alias for `setGlobal`)
> - `haxiom.exposePackage("package.pattern.*")` (alias for `allowPackage`)
