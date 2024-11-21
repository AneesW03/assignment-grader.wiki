## Design Patterns:
### Strategy Pattern:
The Strategy pattern was selected as appropriate for designing the file extraction aspect of the project. This was chosen because this pattern will allow for different extraction algorithms to be used depending on file types. An interface ExtractorStrategy defines the default behavior, an extract method, that each concrete strategy will implement. Currently, only one concrete strategy ZipExtractorStrategy that contains a method to handle ZIP files is defined. A context class ExtractorContext allows for dynamically changing which concrete strategy is used at runtime and allows for using the specific extract method for that concrete class.

<img width="475" alt="image" src="https://github.com/user-attachments/assets/518824f8-18be-47ae-9e5f-fcb4a99e2b55">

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

<img width="565" alt="image" src="https://github.com/user-attachments/assets/e7c7aedc-18c6-4055-86ca-871ca91f04b2">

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
The template pattern was used because it allows for defining the general structure of an algorithm but allowing subclasses to redefine certain steps without changing the structure of the algorithm. This was particularly suitable because for all Java classes being evaluated, a specific structure was needed, which was to evaluate attributes, constructors and methods. Thus, this was the general structure created by the abstract template EvaluatorTemplate and individual subclasses modified the implementations for evaluating attributes, constructors and methods.
<img width="786" alt="image" src="https://github.com/user-attachments/assets/9a787458-7e96-45dd-8877-b0a9ec032930">

```java
public abstract class EvaluatorTemplate {
    protected Class<?> clazz;
    protected EvaluationResult result;
    
    // Default Algorithm for evaluating all Java files
    public final EvaluationResult evaluate() {
        result = new EvaluationResult();
        result.setClassName(clazz.getSimpleName());
        evaluateAttributes();
        evaluateConstructors();
        evaluateMethods();
        return result;
    }

    public void setClass(Class<?> clazz) {
        this.clazz = clazz;
    }

    protected void evaluateAttributes() {
        // Do nothing
    }

    protected void evaluateConstructors() {
        // Do nothing
    }
    
    // Required to implement
    protected abstract void evaluateMethods();
}

public class ChatBotEvaluator extends EvaluatorTemplate {
    @Override
    protected void evaluateAttributes() {
        // Specific Implementation
    }

    @Override
    protected void evaluateConstructors() {
        // Specific Implementation
    }
 
    @Override
    protected void evaluateMethods() {
        // Specific Implementation
    }
}

public class ChatBotPlatformEvaluator extends EvaluatorTemplate {
    @Override 
    protected void evaluateAttributes() {
        // Specific Implementation
    }

    @Override
    protected void evaluateConstructors() {
        // Specific Implementation
    }

    @Override
    protected void evaluateMethods() {
        // Specific Implementation
    }
}
```

***

## Conformance to SOLID Principles
### Single Responsibility Principle
Each class in the project demonstrates a single responsibility:
* ExtractorStrategy defines a general format for file extraction.
* ZipExtractorStrategy implements extraction logic for ZIP files.
* ExtractorContext allows for the switching of extraction strategy at runtime.
* EvaluatorTemplate provides a general structure for evaluating submissions.
* Extending classes each modify the implementation of methods defined in the EvaluatorTemplate structure. (ChatBotEvaluator, ChatBotPlatformEvaluator)
* JavaFileCompiler focuses only on the compilation of Java files.
* CustomClassLoader implements logic for dynamically loading classes for evaluation.
* CompilationFacade simplifies compiling and loading into a single interface.

### Open/Closed Principle
The design used in the system allows it to be open for extension but closed for modification:
* Strategy Pattern used for file extraction allows for the implementation of support for new file types without modifying the existing classes.
* Template Pattern used for evaluations allow for the creation of new evaluators that follow a specific modular format for future assignment specification changes.

### Liskov Substitution Principle
Subclasses can be substituted for their base classes without any unexpected behavior:
* Specific implementations of the ExtractorStrategy, like the ZipExtractorStrategy works as expected in the context class ExtractorContext without any special handling.

### Interface Segregation Principle
The implementing and extending classes of any interfaces and abstract classes are not forced to implement any methods they don't use:
* In the EvaluatorTemplate, evaluating attributes and constructors are optional because some classes may have none of these, but they must implement a method evaluator because classes are expected to have methods.
* For the ExtractorStrategy interface, each implementation only implements a method for extracting a file, because at a very minimum they must do that.

### Dependency Inversion Principle
The system depends on abstractions rather than concrete implementations:
* Setting the ExtractorContext relies on the ExtractorStrategy interface instead of its specific implementations like ZipExtractorStrategy

Overall the project promotes flexibility in design allowing for creation of new functionality without modifying existing classes as well as modularity and maintainability.


***

## Class Diagram
![Main](https://github.com/user-attachments/assets/20a88418-4d05-4d57-8fd6-6e1a3353a860)
