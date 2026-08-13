# Modular Scripting, FFI & Resources

Modular script imports via `moduleResolver`, compile-time interface proxy generator (`haxiom.construct`), standard library emulation, and embedded script resources (`@:haxiom.resource`).

## Table of Contents

- [1. Modular Scripting and Dependency Loading](#1-modular-scripting-and-dependency-loading)
- [2. Automated Compile-Time Interface Proxy Generator (`haxiom.construct`)](#2-automated-compile-time-interface-proxy-generator-haxiomconstruct)
- [3. Under the Hood: Built-in Standard Library Emulation](#3-under-the-hood-built-in-standard-library-emulation)
- [4. Embedded Script Resources (`@:haxiom.resource`)](#4-embedded-script-resources-haxiomresource)

---

## 1. Modular Scripting and Dependency Loading

To build modular script architectures where multiple script files import and depend on one another, Haxiom provides two main strategies:

### Option 1: Sequential Compilation (Host-Driven)
The host compiles and evaluates all dependency files one by one on the same `Haxiom` instance. Since the instance retains class definitions in the global scope across subsequent runs, the final script can reference classes defined by earlier scripts:

```haxe
var engine = new Haxiom();
engine.interpret(moduleASource); // Registers class 'A'
engine.interpret(moduleBSource); // Registers class 'B'

engine.interpret(mainSource, new ScriptContext("Main", "embedded/Main.hx"));
// Main can use 'A' and 'B' directly, and only Main.main() is auto-executed
```

### Option 2: Automatic Lazy Loading (`moduleResolver`)
Configure Haxiom's `moduleResolver` callback. When Haxiom encounters an import statement (e.g. `import helper.MathUtils;`) and the class is not yet defined, it will query your custom callback to fetch the source code dynamically:

```haxe
engine.moduleResolver = function(modulePath:String):String {
    // Convert "helper.MathUtils" to local assets path
    var relativePath = "assets/scripts/" + modulePath.split(".").join("/") + ".hx";
    if (openfl.utils.Assets.exists(relativePath)) {
        return openfl.utils.Assets.getText(relativePath);
    }
    return null; // Fall back to native Haxe reflection lookup
};
```

---

### Asynchronous Loading in Web Browsers
Because browser loaders (like `fetch` or OpenFL's assets loader) are asynchronous, you cannot block the main thread inside the synchronous `moduleResolver` callback. To run modular scripts asynchronously in the browser, use one of the two patterns below:

#### Pattern A: In-Memory Bundle Cache (Easiest)
Asynchronously pre-fetch all script assets into a local Map on startup, and use a synchronous resolver to retrieve them:

```haxe
// Pre-fetched asynchronously at application load time
var loadedScripts:Map<String, String> = [
    "helper.MathUtils" => "class MathUtils { ... }",
    "feathers.controls.CustomBtn" => "class CustomBtn { ... }"
];

// Configure the resolver to query the pre-loaded cache
engine.moduleResolver = function(modulePath:String):String {
    return loadedScripts.get(modulePath);
};
```

#### Pattern B: Static AST Import Scanning
Parse the main script's AST first, scan for any `EImport` statements, fetch the corresponding dependencies asynchronously in parallel, and then execute the script once all dependencies are loaded:

```haxe
// 1. Parse the main script to AST (does not execute)
var mainAst = engine.compile(mainSource);

// 2. Scan mainAst for EImport nodes recursively
var dependencies = [];
function findImports(e:haxiom.AST.Expr) {
    if (e == null) return;
    switch (e.def) {
        case EImport(path, _):
            dependencies.push(path.join("."));
        case EBlock(exprs):
            for (c in exprs) findImports(c);
        default:
    }
}
findImports(mainAst);

// 3. Asynchronously fetch dependencies in parallel
Promise.all([for (dep in dependencies) fetchDep(dep)]).then(() -> {
    // 4. Once loaded into the cache, execute the AST
    engine.execute(mainAst);
});
```

---

---

## 2. Automated Compile-Time Interface Proxy Generator (`haxiom.construct`)

### The Challenge
A common use-case for Haxiom is to write modular guest classes (e.g. plugins or mods) that implement a shared interface defined by the host application.
On strongly-typed targets (such as C++ for native desktop/mobile apps, or HashLink), a dynamic `HaxiomInstance` reference cannot be directly cast to a native Haxe interface at runtime. Doing so results in a runtime Class Cast Exception. Creating manual wrapper/proxy adapter classes for every interface is tedious and introduces boilerplate code on the host side.

### The Solution: Compile-Time Proxy Generation
Haxiom provides an automated, macro-based proxy generator via the `haxiom.construct` API. 

At compile-time:
* The macro (`construct`) inspects the expected interface type, normally inferred from the host variable's type or supplied as an optional second argument.
* It gathers all member methods, variables, and properties from the target interface and its extended parents.
* It dynamically defines and injects a typed proxy wrapper class (within the `haxiom.proxies` package namespace) that implements the target interface, delegating all operations back to the engine's runtime environment.

At runtime, `construct()` resolves the named guest class directly, verifies that it explicitly implements the requested host interface, and validates its public method/property contract before running its constructor. Interface identity is fully qualified: a guest-defined interface with the same short name, or even a guest declaration that attempts to occupy the host interface's fully-qualified path, is rejected. Incompatible guest classes fail immediately at `construct()` rather than on the first delegated method call. The class name is parsed as a type path and is never concatenated into executable guest source.

#### 1. Define the Shared Interface (on the Host):
```haxe
package interfaces;

interface IPlugin {
	function doSomething():Void;
	function calc(a:Int, b:Int):Int;
}
```

#### 2. Define the Guest Class (without a static main entry point):
```haxe
package plugin;
import interfaces.IPlugin;

class MyPlugin implements IPlugin {
	public function new() {
		trace("Guest Plugin constructed!");
	}

	public function doSomething():Void {
		trace("Doing work in script...");
	}

	public function calc(a:Int, b:Int):Int {
		return a + b;
	}
}
```

#### 3. Load the Class and Instantiate:
To instantiate the guest class, first execute the script code using standard Haxiom APIs (e.g., `interpret` or `executeBytecodeBytes`) to load the class definition, and then call `haxiom.construct`:

```haxe
var haxiom = new Haxiom();
// Allow the sandboxed guest script to import the host's interface
haxiom.importWhitelist = ["interfaces.*"];

// 1. Load the class definition into the engine
var source = sys.io.File.getContent("plugin/MyPlugin.hx");
haxiom.interpret(source, new ScriptContext("MyPlugin", "plugin/MyPlugin.hx"));

// 2. Validate, instantiate, and adapt to the interface type
var plugin:IPlugin = haxiom.construct("plugin.MyPlugin");
plugin.doSomething();
trace(plugin.calc(10, 20)); // Outputs: 30
```

---

### Important Integration Notes

#### Sandboxing & Whitelisting (`importWhitelist`)
Because Haxiom compiles and executes guest scripts under a strict sandbox, guest scripts are not allowed to import or access host packages by default. 
* To allow guest scripts to implement host-defined interfaces (e.g., `interfaces.IPlugin`), you **must** whitelist that package namespace on the `Haxiom` instance (e.g. `haxiom.importWhitelist = ["interfaces.*"];`).
* **Note:** You only need to set this whitelist **once** during the initialization of the `Haxiom` instance. Subsequent script loads/interprets on that instance do not require any duplicate configuration.

#### Inferred vs Explicit Interface Types
You can invoke the `construct` macro in two ways:
1. **Inferred via variable type**:
   ```haxe
   var plugin:IPlugin = haxiom.construct("PluginClassName");
   ```
2. **Explicit via macro argument**:
   ```haxe
   var plugin = haxiom.construct("PluginClassName", IPlugin);
   ```
   *The explicit syntax is useful when the surrounding expression does not provide an expected interface type.*

`construct()` supports host-defined interfaces only. A guest class is represented internally by `HaxiomInstance`, so it cannot be cast to or returned as a native host class. The generated object is a native proxy implementing the host interface.

Host interface fields must use delegating property accessors such as `var name(get, never):String` or `var enabled(get, set):Bool`. Plain `var` and `default,null` fields require physical storage in the native object and therefore cannot transparently represent guest state; `construct()` rejects these declarations at host compile time.

Generic host interfaces are not currently supported and are rejected at host compile time rather than generating an unsafe proxy.

Guest classes used with `construct()` must currently provide a zero-argument constructor. Classes requiring constructor arguments are rejected before instantiation.

Typed proxy calls enforce a conversion boundary in both directions:

* `Bool`, `Int`, `Float`, and `String` cross as values.
* `haxe.io.Bytes`, arrays, and anonymous structures are recursively validated and copied. Guest mutation therefore cannot silently mutate the host's original container or byte buffer, and the host cannot retain a guest-owned mutable container by accident.
* `Dynamic` accepts only a recursive graph composed of supported primitive values, bytes, arrays, anonymous structures, and exact `HostRef` handles.
* An exact `haxiom.HostRef<T>` crosses as an opaque handle. Native objects must not be smuggled through `Dynamic`; wrap them in `HostRef` explicitly.
* Raw guest instances, functions, native class instances, and unsupported enum or abstract values are rejected with a path-specific boundary error. Host interface declarations using unsupported boundary types are rejected at host compile time.

Guest objects returned from interface methods are not automatically adapted to additional host interfaces. Model such results as supported value structures or add a separate typed adaptation step. If guest code needs to call methods on an allowed boundary type such as `haxe.io.Bytes`, the host must still expose those methods through the normal FFI sandbox; boundary support does not bypass `importWhitelist`, class exposure, or field-access filters.

#### Multi-level Package Paths
Haxiom has native, full support for guest classes declared within nested package structures. Dotted package paths (e.g., `"my.package.Plugin"`) are recursively registered in the engine's globals tree and successfully resolved at runtime during instantiation.
```haxe
var plugin = haxiom.construct("my.package.Plugin", IPlugin);
```

---

---

## 3. Under the Hood: Built-in Standard Library Emulation

Haxiom comes with a lightweight, built-in emulation layer for standard Haxe classes (`Math`, `String`, `Array`, `Map`, `Date`, `Xml`, `StringTools`, `List`, and `Std`) to ensure guest scripts can compile and execute using core Haxe expressions out of the box.

### The Challenge of Native Class Mapping
You might wonder why Haxiom wraps the `Std` class dynamically using a custom anonymous object (`stdObj`) in `Interp.hx` rather than passing the native host `Std` class reference directly.

There are two major technical reasons for this proxy wrapping pattern:

1. **Custom `isOfType` Resolution**:
   In standard Haxe, calling `Std.isOfType(value, Type)` checks native compiler prototypes. However, because Haxiom classes (`HaxiomClass`) and instances (`HaxiomInstance`) are dynamic types parsed and evaluated at runtime, the native host Haxe runtime cannot resolve their class hierarchies. 
   Therefore, Haxiom overrides the `Std.isOfType` global implementation inside the scripting environment to inspect dynamic guest inheritance structures recursively, returning `true` for compatible interfaces, classes, and abstracts.
2. **Haxe Cross-Platform Reflection Limitations**:
   Ideally, we would populate the `stdObj` dynamically at runtime using Haxe reflection:
   ```haxe
   for (field in Reflect.fields(Std)) {
       Reflect.setField(stdObj, field, Reflect.field(Std, field));
   }
   ```
   However, in Haxe, **dynamic reflection on class static methods is undefined or platform-specific**. On compiled native targets like C++ and HashLink, `Reflect.fields(Std)` returns an empty array because static class methods are optimized and erased from runtime field lists. To remain 100% platform-independent and run identically on all targets, Haxiom explicitly maps standard methods (`string`, `int`, `random`, `parseInt`, `parseFloat`) inside its core library configs.

### Extensibility & Overriding
Because these built-in libraries are exposed as standard global variables, you can extend or customize the `Std` library context dynamically from the host at runtime without modifying Haxiom's source code:

```haxe
// Fetch the built-in Std wrapper
var std:Dynamic = engine.getGlobal("Std");

// Add a custom function or override existing ones
std.customHelper = function(x:Int) {
    return x * 10;
};
```

---

---

## 4. Embedded Script Resources (`@:haxiom.resource`)

Haxiom supports embedding static binary files (images, audio, configuration files, text assets) directly into compiled script bytecode using `@:haxiom.resource('./relative/path.ext')`.

> [!IMPORTANT]
> **Compile-Time Embedding**: `@:haxiom.resource` is resolved while producing an AST or bytecode payload. The CLI Bytecode Compiler (`haxelib run haxiom bc`) installs its own filesystem-backed resource provider and packs the resolved bytes into the compiled `.hxbc` payload. The engine itself performs no filesystem access.

### What Happens in Runtime-Parsed Scripts (`haxiom.interpret()`)?
If a script containing `@:haxiom.resource` is compiled dynamically through `haxiom.interpret()`, `compileToASTBytes()`, or `compileToBytecodeBytes()`:
- **Zero Host Filesystem Access**: To preserve strict host sandboxing and security, Haxiom's runtime interpreter/VM does **not** read files from the host's physical disk at runtime.
- **Explicit Host Provisioning**: The host must provide the bytes using `haxiom.addResource()`, `haxiom.setResourceProvider()`, or a compile-time `haxe.Resource`. An unresolved resource produces a compile error.

---

### Syntax Guidelines
- Must be attached to class/abstract field declarations (`var picture:Bytes;` or `var configText:String;`).
- Must use standard `var fieldName:Type;` syntax (`final` is **not** used because uninitialized `final` fields trigger syntax/LSP errors in Haxe IDEs).
- Explicit initializers (`var pic:Bytes = Bytes.alloc(10);`) are prohibited and trigger a **Compile Error** at build time.
- Resource files missing from disk relative to the compiling script file trigger a **Compile Error** during CLI AOT compilation.

#### Guest Script Example:
```haxe
import haxe.io.Bytes;

class AssetDemo {
    @:haxiom.resource("./assets/logo.jpg")
    public var logo:Bytes; // Embedded raw binary bytes

    @:haxiom.resource("./assets/config.json")
    public var configText:String; // Automatically decoded UTF-8 String

    public function new() {}

    public function render() {
        trace("Logo byte length: " + logo.length);
        trace("Config text: " + configText);
    }
}
```

### Pluggable & Virtual Resource Resolution
On target environments without direct disk access (or for host applications loading assets dynamically from memory, bundles, or network caches), Haxiom provides pluggable resource provider APIs with **zero conditional compilation directives (`#if sys`)**:

```haxe
var haxiom = new Haxiom();

// Option 1: Register in-memory virtual resources
haxiom.addResource("./assets/logo.jpg", myBytesInstance);

// Option 2: Provide a custom host resource resolver function
haxiom.setResourceProvider(function(path:String):Bytes {
    return myAssetLoader.getAssetBytes(path);
});
```

### Resolution Hierarchy
When `@:haxiom.resource('./path.ext')` is evaluated, Haxiom resolves the asset in the following order:
1. Registered in-memory virtual resources (`haxiom.addResource`).
2. Custom host resource provider callback (`haxiom.setResourceProvider`).
3. Standard `haxe.Resource.getBytes(path)`.

The engine does not fall back to disk, networking, or another system API. System-facing hosts and tools may implement those policies inside their resource provider callback.

### Bytecode Inspection & Auditing
Host application developers can inspect all embedded resources (including path keys and size in bytes) before execution via `Haxiom.inspectBytecode()` or `haxelib run haxiom inspect --json`:

```haxe
var info = Haxiom.inspectBytecode(bytecodeBytes);
if (info.embeddedResources != null) {
    for (res in info.embeddedResources) {
        trace('Resource path: ${res.path}, Size: ${res.size} bytes');
    }
}
```

---
