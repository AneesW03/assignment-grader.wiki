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
