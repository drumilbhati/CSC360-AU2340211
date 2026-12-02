# Reflection — 27 October 2026

## Topics covered

- Purpose of Javadoc comments and public API contracts
- Formatting multi-paragraph Javadoc HTML with `<p>` tags
- Role and signature of the Java `Main` entry class
- Isolating automated tests in `src/test`
- Dynamic plugin discovery using `java.util.ServiceLoader` (SPI)

---

## 1. Why is Javadoc needed, and how does `<p>` structure it?

In Java, standard inline comments (`//` and `/* */`) explain internal implementation steps to someone reading the source file. **Javadoc** (`/** ... */`) serves a different audience: it defines the formal, public API contract for callers, teammates, and documentation tools.

### Separating contract from implementation

- **Caller-focused specification:** Users of a class or method only need to know *what* inputs are valid, *what* value is returned, and *which* errors can occur—not how internal loops or formulas work.
- **Generated HTML reference:** Running `javadoc` or `mvn javadoc:javadoc` extracts doc comments into searchable HTML pages (under `target/site/apidocs/` in Maven), allowing API docs to be distributed without sharing source implementation details.
- **Live IDE assistance:** IDEs such as IntelliJ IDEA, Eclipse, and VS Code parse Javadoc directly to display hover popups, parameter hints, and deprecation warnings while writing code.

#### Common block and inline contract tags

- **`@param`:** Describes each parameter's meaning, accepted range, and whether `null` is allowed.
- **`@return`:** Clarifies the return value, units, or special sentinel/empty states.
- **`@throws` / `@exception`:** Lists exceptions that may be thrown and the exact conditions that trigger them.
- **`@see` / `{@link ...}`:** Cross-references related classes, methods, or external specifications.
- **`@deprecated`:** Flags outdated APIs and points developers to the preferred replacement.

### Structuring Javadoc HTML with `<p>`

The Javadoc processor converts `/** ... */` comments into **HTML**. Because HTML collapses consecutive whitespace and ignores plain line breaks (`\n`), hitting Enter in source code does not create a visual paragraph break in generated pages or IDE tooltips.

Javadoc relies on two structural conventions:
1. **Summary sentence:** The first sentence (up to the first period) appears in class and package summary tables. It should be concise and should not be wrapped in `<p>`.
2. **Body paragraphs:** Subsequent explanatory paragraphs use `<p>` tags to insert clear vertical spacing.

```java
// Line breaks alone merge into one continuous block in rendered HTML:
/**
 * Resizes a viewport region.
 * Clamps dimensions to positive values.
 * Preserves aspect ratio when requested.
 */

// Using <p> produces distinct paragraphs in HTML and IDE popups:
/**
 * Scales a width and height pair to fit within a maximum bounding box.
 *
 * <p>If either input dimension is zero or negative, scaling cannot proceed
 * and an exception is raised before computing the output ratio.</p>
 *
 * <p>Rounding is applied toward the nearest integer pixel coordinate.</p>
 *
 * @param width source width in pixels; must be positive
 * @param height source height in pixels; must be positive
 * @param maxExtent maximum allowed width or height in pixels; must be positive
 * @return scaled {@link Dimension} preserving the original aspect ratio
 * @throws IllegalArgumentException if any dimension is less than or equal to zero
 */
public Dimension scaleToFit(int width, int height, int maxExtent) {
    if (width <= 0 || height <= 0 || maxExtent <= 0) {
        throw new IllegalArgumentException("Dimensions must be strictly positive.");
    }
    double scale = Math.min((double) maxExtent / width, (double) maxExtent / height);
    return new Dimension(
        (int) Math.round(width * scale),
        (int) Math.round(height * scale)
    );
}
```

#### Useful HTML tags inside Javadoc

| Tag | Role in rendered output | Example |
|---|---|---|
| `<p>` | Separates descriptive paragraphs | `<p>Thread-safe after initialization.</p>` |
| `<ul>` / `<li>` | Creates bulleted lists | `<ul><li>Non-negative inputs only</li></ul>` |
| `{@code ...}` | Renders inline monospace text safely | `{@code x < 0}` |
| `{@link ...}` | Inserts a clickable API cross-reference | `{@link java.awt.Dimension}` |
| `<strong>` / `<em>` | Adds bold or italic emphasis | `<strong>Note:</strong> Mutates buffer.` |

---

## 2. Why does a Java application need a `Main` class?

An executable Java program needs a deterministic starting point where the Java Virtual Machine (JVM) begins execution. That entry point is provided by a designated **Main class** containing the standard `main` method:

```java
public static void main(String[] args)
```

### Meaning of each part of the signature

- **`public`:** Grants visibility to the JVM runtime, which launches the method from outside the application's package.
- **`static`:** Lets the JVM invoke `main` directly on the class without instantiating an object first, since no application instances exist at startup.
- **`void`:** Returns no value to the JVM; non-zero OS exit statuses are reported explicitly through `System.exit(int)` if needed.
- **`String[] args`:** Captures command-line arguments passed when invoking `java` (for example, `java App --size 300`).

### Keeping `Main` as a lightweight bootstrapper

Rather than holding core business logic, geometry math, or UI rendering code, a well-structured `Main` class acts strictly as a coordinator:
1. **Parse and validate startup inputs:** Inspect CLI flags, show help text when requested, and validate basic configuration.
2. **Initialize runtime dependencies:** Set up logging, configuration objects, or required services.
3. **Transfer control to the application layer:**
   - **Swing:** Schedule window creation on the Event Dispatch Thread via `SwingUtilities.invokeLater(...)`.
   - **JavaFX:** Launch the toolkit via `Application.launch(args)`.
   - **Web / Backend frameworks:** Bootstrap the container (e.g., `SpringApplication.run(...)`).
   - **CLI tools:** Dispatch commands to dedicated controller or service classes.

```java
package com.example.graphics;

import javax.swing.SwingUtilities;

public class AppLauncher {

    public static void main(String[] args) {
        if (args.length > 0 && ("-h".equals(args[0]) || "--help".equals(args[0]))) {
            printUsage();
            return;
        }

        int canvasWidth = (args.length > 0) ? parsePositiveInt(args[0]) : 640;

        SwingUtilities.invokeLater(() -> {
            CanvasWindow window = new CanvasWindow(canvasWidth);
            window.setVisible(true);
        });
    }

    private static int parsePositiveInt(String raw) {
        int value = Integer.parseInt(raw);
        if (value <= 0) {
            throw new IllegalArgumentException("Canvas width must be positive.");
        }
        return value;
    }

    private static void printUsage() {
        System.out.println("Usage: java com.example.graphics.AppLauncher [canvasWidth]");
    }
}
```

---

## 3. Why do Java projects isolate tests in `src/test`?

Standard build tools such as Maven and Gradle separate production assets from automated verification code at the directory level:

```text
project-root/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/         # Compiled and shipped in the final JAR/WAR
    │   └── resources/    # Runtime configuration, FXML, CSS, and assets
    └── test/
        ├── java/         # Automated unit and integration tests (excluded from JAR)
        └── resources/    # Mock fixtures and test-only properties
```

### Key engineering benefits

- **Clean production packaging:** When Maven runs `mvn package`, only `src/main/` is bundled into the output artifact. Test classes and `<scope>test</scope>` libraries (such as JUnit or Mockito) stay completely out of release JARs, avoiding bloat and unintended runtime dependencies.
- **No classpath or fixture contamination:** Test configurations, dummy credentials, and sample input files stored in `src/test/resources/` cannot accidentally override production resources in packaged builds.
- **Automated build gate:** Running `mvn test` discovers and executes test suites automatically. Any failing assertion halts the build lifecycle before a broken package can be produced or deployed.
- **Regression safety and living specs:** Automated tests verify invariants across code refactors and serve as executable, compiler-checked documentation of valid inputs and edge cases.

### Example JUnit 5 test in `src/test/java`

```java
package com.example.graphics;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class PixelGridTest {

    @Test
    @DisplayName("Creates pixel grid when width and height are positive")
    void createsValidGrid() {
        PixelGrid grid = new PixelGrid(800, 600);
        assertEquals(800 * 600, grid.pixelCount());
    }

    @Test
    @DisplayName("Rejects non-positive grid dimensions")
    void rejectsInvalidDimensions() {
        assertThrows(IllegalArgumentException.class, () -> new PixelGrid(0, 600));
    }
}
```

---

## 4. How does `ServiceLoader` enable plugin discovery in Java?

`java.util.ServiceLoader` is Java's built-in implementation of the **Service Provider Interface (SPI)** pattern. It supports **Inversion of Control (IoC)** and loose coupling by allowing an application to depend only on an abstract interface while discovering and loading concrete implementations dynamically at runtime.

```text
┌─────────────────────────────────────────────────────────────┐
│                      Application Code                       │
│           Depends ONLY on ImageExporter interface           │
└──────────────────────────────┬──────────────────────────────┘
                               │ ServiceLoader.load(ImageExporter.class)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   java.util.ServiceLoader                   │
│    Scans META-INF/services/ or module-info.java providers   │
└──────────────┬───────────────────────────────┬──────────────┘
               ▼                               ▼
┌─────────────────────────────┐ ┌─────────────────────────────┐
│        PngExporter          │ │        SvgExporter          │
│ (Discovered implementation) │ │ (Discovered implementation) │
└─────────────────────────────┘ └─────────────────────────────┘
```

### The four parts of Java SPI

1. **Service interface:** A public interface or abstract class defining the capability contract.
2. **Service provider:** A concrete implementation class that exposes a `public` no-argument constructor so `ServiceLoader` can instantiate it reflectively.
3. **Provider registration:**
   - **Classpath approach:** A plain text file at `src/main/resources/META-INF/services/<fully.qualified.InterfaceName>` listing each implementation's fully qualified class name.
   - **Java 9+ Module (JPMS) approach:** `uses <Interface>;` in the consumer's `module-info.java` and `provides <Interface> with <Implementation>;` in the provider's `module-info.java`.
4. **Runtime lookup:** Calling `ServiceLoader.load(Interface.class)` locates registered providers and instantiates them lazily as the caller iterates over the loader.

### Step-by-step SPI example

#### 1. Define the service interface

```java
package com.example.export;

public interface ImageExporter {
    String formatName();
    void export(String outputPath);
}
```

#### 2. Implement concrete providers

```java
package com.example.export.impl;

import com.example.export.ImageExporter;

public class PngExporter implements ImageExporter {
    @Override
    public String formatName() {
        return "PNG";
    }

    @Override
    public void export(String outputPath) {
        System.out.println("Writing raster pixels to " + outputPath);
    }
}
```

```java
package com.example.export.impl;

import com.example.export.ImageExporter;

public class SvgExporter implements ImageExporter {
    @Override
    public String formatName() {
        return "SVG";
    }

    @Override
    public void export(String outputPath) {
        System.out.println("Writing vector paths to " + outputPath);
    }
}
```

#### 3. Register providers in `META-INF/services`

Create `src/main/resources/META-INF/services/com.example.export.ImageExporter`:

```text
com.example.export.impl.PngExporter
com.example.export.impl.SvgExporter
```

#### 4. Discover and run providers dynamically

```java
package com.example.export;

import java.util.ServiceLoader;

public class ExportRunner {
    public static void main(String[] args) {
        ServiceLoader<ImageExporter> exporters = ServiceLoader.load(ImageExporter.class);

        for (ImageExporter exporter : exporters) {
            System.out.println("Loaded exporter: " + exporter.formatName());
            exporter.export("output." + exporter.formatName().toLowerCase());
        }
    }
}
```

### Real-world SPI usage and comparison

- **JDBC drivers (`java.sql.Driver`):** `DriverManager` automatically discovers database drivers placed on the classpath using `ServiceLoader`, removing the need for manual `Class.forName(...)` registration.
- **Logging bindings and Image I/O:** Facades such as SLF4J and Java's `javax.imageio.spi` discover logging backends and image codec plugins dynamically.
- **Extensible plugin architectures:** New formats or handlers can be added simply by dropping an extra JAR onto the classpath without editing or recompiling core application code (**Open-Closed Principle**).

| Aspect | Direct `new` instantiation | Factory pattern | `ServiceLoader` (SPI) |
|---|---|---|---|
| **Compile-time coupling** | Tightly coupled to concrete classes | Coupled to factory registry | Coupled only to service interface |
| **Adding new implementations** | Requires editing caller code | Requires updating factory logic | Add JAR/module with registration metadata |
| **Registration location** | Hardcoded in Java source | Factory conditional or config map | `META-INF/services/` or `module-info.java` |
| **Instantiation timing** | Eager at call site | Controlled by factory implementation | Lazy during iteration over loader |

---

## Key takeaways

| Topic | Core mechanism / structure | Primary purpose |
|---|---|---|
| **Javadoc** | `/** ... */` with `@param`, `@return`, `@throws` | Documents public API contracts for HTML docs and IDE tooltips |
| **`<p>` tag in Javadoc** | Explicit HTML paragraph delimiter | Prevents HTML whitespace collapsing from merging separate paragraphs |
| **`Main` class** | `public static void main(String[] args)` | Provides a clean JVM startup entry point that delegates to app/UI layers |
| **`src/test` isolation** | Separate test source and resource roots | Keeps test code and mocks out of production JARs while gating builds |
| **`ServiceLoader` (SPI)** | Interface + `META-INF/services/` or JPMS + lazy loader | Discovers and loads pluggable implementations without compile-time coupling |
