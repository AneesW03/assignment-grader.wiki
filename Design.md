## Design Patterns:
### Strategy Pattern:
The Strategy pattern was selected as appropriate for designing the file extraction aspect of the project. This was chosen because this pattern will allow for different extraction algorithms to be used depending on file types. An interface ExtractorStrategy defines the default behavior, an extract method, that each concrete strategy will implement. Currently, only one concrete strategy ZipExtractorStrategy that contains a method to handle ZIP files is defined. A context class ExtractorContext allows for dynamically changing which concrete strategy is used at runtime and allows for using the specific extract method for that concrete class.

```java
// Strategy Interface
public interface ExtractorStrategy {
    void extract(String filePath, File destination) throws IOException;
}

// Concrete Strategy
public class ZipExtractorStrategy implements ExtractorStrategy {
    @Override
    public void extract(String filePath, File destination) throws IOException {
        // Implementation for extracting ZIP files
    }
}

// Context Class
public class ExtractorContext {
    private ExtractorStrategy strategy;

    public void setExtractionStrategy(ExtractorStrategy strategy) {
        this.strategy = strategy;
    }

    public void extractSubmission(String filePath) throws IOException {
        File destinationDirectory = new File("target/unzipped");
        strategy.extract(filePath, destinationDirectory);
    }
} 
```


***

### Facade Pattern:
The Facade pattern was used to provide a simplified interface for compiling and loading Java classes. These were implemented via a JavaFileCompiler class and a CustomClassLoader class. Since these operations were regularly performed together, a facade pattern provides a simplified interface for compiling and loading classes and allows the client to be decoupled from the implementations of the underlying classes.
```java
// Subclass
public class JavaFileCompiler {
    private Path sourceDir;
    private Path outputDir;

    public JavaFileCompiler(Path sourceDir, Path outputDir) {
        this.sourceDir = sourceDir;
        this.outputDir = outputDir;
    }

    public boolean compileJavaFiles() {
        // Specific Implementation
    }

    private List<File> findJavaFiles(Path directory) {
        // Specific Implementation
    }
}

// Subclass
public class CustomClassLoader {
    private String classPath;

    public CustomClassLoader(String classPath) {
        this.classPath = classPath;
    }
    
    public Class<?> loadClass(String className) throws Exception {
        // Specific Implementation
    }
}

// Facade
public class CompilationFacade {
    private JavaFileCompiler compiler;
    private CustomClassLoader classLoader;
    private boolean success;
    
    public CompilationFacade(Path sourceDir, Path outputDir) {
        this.compiler = new JavaFileCompiler(sourceDir, outputDir);
        this.classLoader = new CustomClassLoader(outputDir.toString());
        this.success = false;
    }

    public Optional<Class<?>> compileAndLoadClass(String className) {
        // Compile Class
        // Load Class
    }

    public boolean isSuccessful() {
        return this.success;
    }
}
```


***

### Template Pattern:

