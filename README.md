# ProperTee v0.47.0

**ProperTee** is a lightweight scripting language for property-based data processing. It features intuitive syntax, powerful dynamic access patterns, and cooperative multithreading — designed for configuration, data transformation, and embedding in host applications.

**[Try the Online Playground](https://flatide.github.io/propertee2-rust/)**

## Features

- **Concise syntax**: Pascal/Lua-style `if-then-end`, `loop-do-end` block structure
- **Dynamic property access**: `.$key`, `.$(expr)` syntax for runtime key evaluation
- **First-class data structures**: Object literals `{}`, array literals `[]`
- **1-based indexing**: First array element is `.1`
- **Unified loop**: `loop` keyword covers condition, iteration, and infinite loops
- **User-defined functions**: `function` keyword for reusable logic
- **Cooperative multithreading**: `multi` blocks for deterministic, race-free concurrency (overlapping I/O waits) with thread purity
- **Comments**: Single-line (`//`) and block (`/* */`) comments
- **No null to check for**: the empty object `{}` is the "no value", and `null` is that empty object written the way JSON writes it — a script treats the two alike, and JSON round-trips unchanged
- **External function integration**: `registerExternal()` with Result pattern for host I/O
- **Function-only imports**: `import util.file as file` with private module globals and explicit
  `file::function(...)` calls; a module can import other modules
- **Host environment restrictions**: Hide keywords and block functions for sandboxed execution

## Quick Example

```propertee
// Variables and assignment
name = "ProperTee"
version = 1.2

// Objects and arrays (1-based indexing)
config = {
    "debug": true,
    "ports": [8080, 8443, 3000],
    "api-key": "secret123"
}

// Array access (1-based)
firstPort = config.ports.1    // 8080
secondPort = config.ports.2   // 8443

// Dynamic property access
key = "debug"
isDebug = config.$key          // same as config.debug

// Conditionals
if isDebug then
    PRINT("Debug mode enabled")
else
    PRINT("Production mode")
end

// Loops (value iteration)
PRINT("Available ports:")
loop port in config.ports do
    PRINT("  Port:", port)
end

// Loops (key-value iteration, 1-based index)
loop idx, port in config.ports do
    PRINT("  Index:", idx, "Port:", port)
end

// Functions
function greet(name) do
    greeting = "Hello, " + name + "!"
    return greeting
end

message = greet("ProperTee")
PRINT(message)

// Concurrent execution (cooperative — waits overlap, output order is deterministic)
function worker(id) do
    PRINT("Worker " + id + " running")
    return 42
end

multi result do
    thread resultA: worker("A")
    thread resultB: worker("B")
monitor 500
    PRINT("waiting...")
end

PRINT("Results:", result.resultA.value, result.resultB.value)
```

## Documentation

- [Language Specification (Official)](grammar/LANGUAGE.md)
- [Language Specification (Korean)](LANGUAGE.ko.md)
- [Grammar File (ANTLR4)](grammar/ProperTee.g4)
- [Changelog](grammar/LANGUAGE.md#changelog)

## Implementations

| Implementation | Repository | Runtime | Status |
|---|---|---|---|
| **Java** | [propertee2-java](https://github.com/flatide/propertee2-java) | Java 25 (virtual-thread cooperative runtime) | **Active — reference implementation**; consumed by [TeeBox](https://github.com/flatide/TeeBox) |
| **JavaScript** | [propertee-js](https://github.com/flatide/propertee-js) | Node.js / browser (ES modules, generator-based concurrency) | Active — powers the [JavaScript playground](https://flatide.github.io/propertee-js/) |
| **Rust** | [propertee2-rust](https://github.com/flatide/propertee2-rust) | Rust (single native binary `propertee2`; async single-baton executor; `wasm32` build for browsers) | Active — port of propertee2-java 0.52.1 (spec v0.40.0); passes the 185-fixture suite natively and as wasm; powers the [online playground](https://flatide.github.io/propertee2-rust/) |
| **Java (legacy)** | [propertee-java](https://github.com/flatide/propertee-java) | Java 7+ (Stepper pattern, legacy system embedding) | Maintenance — tracks the spec (1.6.0 = spec v0.13.0); no runtime features. `v1.0.0` tag = pre-sync baseline (spec v0.6.0) |

All implementations share the same ANTLR4 grammar (`grammar/ProperTee.g4`); the Rust implementation parses with a hand-written parser that replays the generated parser's ATN, so its trees and syntax errors match ANTLR's. **propertee2-java (0.10.0), propertee-js, and propertee-java (1.6.0) implement spec v0.13.0** (the `v1.0.0` tag remains the pre-sync spec v0.6.0 baseline for legacy embedders). Conformance is fixture-based — `.tee` scripts with byte-exact `.expected` outputs. The reference Java runtime passes a 108-fixture suite (propertee-java runs the same 108); the JavaScript runtime passes a 104-fixture variant (host-dependent fixtures such as SHELL and file I/O are Java-only; in JS those functions are stubs per the spec's runtime-availability rule). propertee2-rust (0.3.0) implements spec v0.38.0 and passes the same 175-fixture suite as propertee2-java 0.50.0, natively and as wasm32.

## Online Playground

**[https://flatide.github.io/propertee2-rust/](https://flatide.github.io/propertee2-rust/)**

An interactive web page where you can run ProperTee code directly in the browser. It runs the Rust runtime ([propertee2-rust](https://github.com/flatide/propertee2-rust)) compiled to WebAssembly, which matches the reference Java runtime on the conformance fixtures byte for byte. The JavaScript runtime's playground stays at [https://flatide.github.io/propertee-js/](https://flatide.github.io/propertee-js/).

### Features

- JSON properties input
- Script editor with execution
- Real-time parsing and results
- Example code (basics, property access, control flow, dynamic access)

### Embedding in a Web Page

To integrate ProperTee into your own web page, refer to the sample on GitHub:

```html
<!-- Load ProperTee bundle -->
<script src="propertee-bundle.js"></script>

<script>
// Prepare properties and script
const properties = { user: { name: "Test", score: 100 } };
const scriptText = `
PRINT("Hello,", user.name)
user.score = user.score + 10
PRINT("New score:", user.score)
`;

// Parse
const chars = new antlr4.InputStream(scriptText);
const lexer = new ProperTeeLexer(chars);
const tokens = new antlr4.CommonTokenStream(lexer);
const parser = new ProperTeeParser(tokens);
const tree = parser.root();

// Execute with scheduler
const visitor = new ProperTeeCustomVisitor(properties, {}, {
    stdout: (...args) => console.log(...args),
    stderr: (...args) => console.error(...args)
});
const scheduler = new Scheduler(visitor);
const mainGenerator = visitor.visitRoot(tree);
const result = await scheduler.run(mainGenerator);
</script>
```

Full embedding example: [scratch.html](https://github.com/flatide/propertee-js/blob/main/docs/dist/scratch.html)

### Restricting Language Features

Hide keywords and block functions to create sandboxed environments:

```javascript
// JavaScript
visitor.setHiddenKeywords(["multi", "loop"]);
visitor.setIgnoredFunctions(["SHELL", "SLEEP"]);
```

```java
// Java
Set<String> hidden = new HashSet<String>();
hidden.add("multi");
hidden.add("loop");
interpreter.setHiddenKeywords(hidden);

Set<String> ignored = new HashSet<String>();
ignored.add("SHELL");
interpreter.setIgnoredFunctions(ignored);
```

Keywords that can be hidden: `if`, `loop`, `function`, `multi`, `thread`, `debug`. Both built-in and external functions can be blocked. Using a hidden keyword or blocked function produces a runtime error: `'X' is not available in this environment`.

### Running Locally

```bash
cd docs
python3 -m http.server 8000
# Open http://localhost:8000 in browser
```

## Implementation

ProperTee is implemented using [ANTLR4](https://www.antlr.org/).

- **Grammar file**: [`grammar/ProperTee.g4`](grammar/ProperTee.g4)
- **JavaScript bundle**: [propertee-bundle.js](https://github.com/flatide/propertee-js/blob/main/docs/dist/propertee-bundle.js)
- **Embedding sample**: [scratch.html](https://github.com/flatide/propertee-js/blob/main/docs/dist/scratch.html)

ANTLR4 generates the lexer and parser; a custom visitor pattern implements the interpreter.

## License

BSD 3-Clause License. See [LICENSE](LICENSE).
