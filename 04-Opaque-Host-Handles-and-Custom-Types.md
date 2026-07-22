# Opaque Host Handles & Handing Over Custom Types

In-depth guide to `haxiom.HostRef<T>` opaque black-box handles and the 5 architectural patterns for passing host classes, structs, and enums to scripts.

## Table of Contents

- [1. Opaque Host Handles via `haxiom.HostRef<T>`](#1-opaque-host-handles-via-haxiomhostreft)
- [2. Handing Over Custom & Complex Types to Guest Scripts](#2-handing-over-custom--complex-types-to-guest-scripts)

---

## 1. Opaque Host Handles via `haxiom.HostRef<T>`

When host applications need to share host-side objects (`Sprite`, `Socket`, `DatabaseHandle`) with guest scripts without exposing their internal fields, properties, or display structures, Haxiom provides **`haxiom.HostRef<T>`**.

### Key Security Guarantees
1. **Absolute Zero Script Fields & Methods**:
   `HostRef<T>` instances are 100% static black-box tokens inside guest scripts. Inspecting properties or calling methods on a `HostRef` inside scripts returns `null` or throws an error.
2. **Host-Private Registry**:
   The actual underlying host object lives ONLY in host-private memory (`Map<HostRef<Dynamic>, { value: Dynamic, interp: Null<Interp> }>`). No reference pointers exist inside the script object itself.
3. **Un-spoofable Identity Verification**:
   `HostRef.unwrap(ref)` strictly checks `Type.getClass(ref) == HostRef` (rejecting subclasses) and `registry.exists(ref)` (rejecting script-created or spoofed objects).
4. **IDE & LSP Auto-Completion**:
   `haxiom.HostRef` is registered in Haxiom's standard library and default FFI whitelist. Script developers writing `import haxiom.HostRef;` get **100% full VSCode / Haxe Language Server auto-completion, parameter hints, and static type checking**.
5. **Decoupled Memory Lifetime**:
   Host objects wrapped in `HostRef` handles are managed in host memory, keeping guest script heap accounting (`maxMemory`) focused 100% on guest script allocations. Calling `HostRef.free(ref)` removes the handle entry from host registry memory when no longer needed.

### Usage Example

#### Host Application Setup:
```haxe
import haxiom.Haxiom;
import haxiom.HostRef;
import openfl.display.Sprite;

var haxiom = new Haxiom();

haxiom.setGlobal("HostAPI", {
    // 1. Host creates and returns an opaque HostRef handle
    spawnEnemy: function(x:Float, y:Float):HostRef<Sprite> {
        var sprite = new Sprite();
        sprite.x = x;
        sprite.y = y;
        hostStage.addChild(sprite);
        return HostRef.wrap(sprite);
    },

    // 2. Host receives handle from script and unwraps it safely
    moveEnemy: function(handle:Dynamic, newX:Float, newY:Float):Void {
        var sprite:Sprite = HostRef.unwrap(handle);
        if (sprite == null) {
            throw "Security Error: Invalid or spoofed HostRef handle!";
        }
        sprite.x = newX;
        sprite.y = newY;
    },

    // 3. Host frees the handle when no longer needed
    destroyEnemy: function(handle:Dynamic):Void {
        var sprite:Sprite = HostRef.unwrap(handle);
        if (sprite != null && sprite.parent != null) {
            sprite.parent.removeChild(sprite);
        }
        HostRef.free(handle); // Removes handle from host registry memory
    }
});
```

#### Guest Script Code (VSCode / IDE Supported):
```haxiom
import haxiom.HostRef;
import openfl.display.Sprite;

class GameScript {
    public static function main() {
        // Full LSP completion & parameter type hints for HostRef<Sprite>!
        var enemyHandle:HostRef<Sprite> = HostAPI.spawnEnemy(100, 200);

        // Guest scripts CANNOT inspect internal sprite fields:
        trace(enemyHandle.x);     // null
        trace(enemyHandle.stage); // null

        // Guest scripts pass handle back to host APIs:
        HostAPI.moveEnemy(enemyHandle, 150, 250);
    }
}
```

---

---

## 2. Handing Over Custom & Complex Types to Guest Scripts

When building host-script architectures, host applications frequently need to hand over custom host types (host classes, UI controls, data structs, enums, or native handles) to guest scripts. Haxiom provides 5 architectural patterns for handing over complex types, each tailored to specific security and access requirements.

### Summary Matrix

| Pattern | How Script Accesses It | Host Security Level | IDE / LSP Type Support |
| :--- | :--- | :---: | :---: |
| **1. Native Class (`registerClass`)** | Fields, methods, & `new` constructor | Standard (`fieldAccessFilter` / `importWhitelist`) | ✅ Full |
| **2. Auto-Exposed (`@:haxiom.expose`)** | Fields, methods, & `new` constructor | Standard (`fieldAccessFilter` / `importWhitelist`) | ✅ Full |
| **3. Struct Payloads (`{ ... }`)** | Reads/writes fields directly | Data-only | ✅ Full |
| **4. Opaque Handles (`HostRef<T>`)** | Indivisible black-box handle token | **100% Airtight Security** | ✅ Full (`import haxiom.HostRef`) |
| **5. Native Enums (`registerEnum`)** | Pattern-matching & variant construction | Standard | ✅ Full |

---

### Pattern 1: Native Class Registration (`haxiom.registerClass`)

Use when guest scripts need to directly call methods, access fields, or instantiate a host class using `new`:

```haxe
// 1. Host registers the native class
haxiom.registerClass("openfl.display.Sprite", openfl.display.Sprite);

// 2. Host passes a custom instance to script globals
var playerSprite = new openfl.display.Sprite();
haxiom.setGlobal("player", playerSprite);
```

- **Runtime Execution**: Reads/writes fields and invokes methods via native Haxe reflection and VM Polymorphic Inline Caching.
- **Whitelist Integration**: Automatically adds `"openfl.display.Sprite"` to `importWhitelist` so scripts can write `import openfl.display.Sprite;` and use `var s:Sprite;` type annotations.
- **LSP Surface Declarations (`extern class`)**: Guest scripts can declare `extern class Sprite { ... }` to enable IDE autocompletion and static type-checking for registered host classes without generating runtime bytecode.

---

### Pattern 2: Macro Auto-Exposed Classes (`@:haxiom.expose`)

Use for application classes when you want automatic exposure without writing manual `registerClass` calls for every single class:

```haxe
@:keep
@:haxiom.expose
class PlayerData {
    public var name:String;
    public var health:Float;

    public function new(name:String, health:Float) {
        this.name = name;
        this.health = health;
    }

    public function heal(amount:Float):Void {
        this.health += amount;
    }
}
```

- **Runtime Execution**: The build-time macro collects `@:haxiom.expose` classes into a manifest (`haxiom_exposed_classes`). Calling `haxiom.registerExposedClasses()` registers all exposed classes, methods, and constructors in one call.

---

### Pattern 3: Anonymous Objects / Struct Payloads (`{ ... }`)

Use for lightweight data payloads, config dictionaries, or host proxy API bundles:

```haxe
// Pass an anonymous object / struct payload directly to script globals
haxiom.setGlobal("GameConfig", {
    title: "Cyber Adventure",
    maxPlayers: 4,
    gravity: 9.8
});
```

- **Runtime Execution**: Scripts read and write fields directly (`GameConfig.title`). Structural type-checking works seamlessly against typedefs (e.g. `typedef Config = { title:String, maxPlayers:Int }`).

---

### Pattern 4: Opaque Black-Box Handles (`haxiom.HostRef<T>`)

Use for **100% airtight security and sandboxing** when guest scripts need to hold onto host objects (e.g. `Sprite`, `Socket`, `DatabaseHandle`) **without allowing scripts to inspect, modify, or walk their fields**:

```haxe
// 1. Host wraps a native host object in an opaque HostRef handle
var spriteHandle = HostRef.wrap(myNativeSprite);
haxiom.setGlobal("myHandle", spriteHandle);

// 2. Guest script receives 'myHandle'
// Inside script: myHandle has ZERO accessible fields (myHandle.x returns null)

// 3. Guest script passes 'myHandle' back to a host proxy function
HostAPI.moveSprite(myHandle, 100, 200);

// 4. Host unwraps the token with 100% un-spoofable verification
var realSprite:Sprite = HostRef.unwrap(myHandle);
realSprite.x = 100;
```

---

### Pattern 5: Native Enums (`haxiom.registerEnum`)

Use for passing host Enums and Enum values to guest scripts:

```haxe
enum GameState {
    Menu;
    Playing(score:Int);
    GameOver;
}

// 1. Register enum
haxiom.registerEnum("game.GameState", GameState);

// 2. Pass enum value to script
haxiom.setGlobal("currentState", GameState.Playing(100));
```

- **Runtime Execution**: Scripts can pattern-match enum variants in `switch` statements, extract payloads, and construct enum values.

---