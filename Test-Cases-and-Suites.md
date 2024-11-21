## Testing Methodology
The process for evaluating student submissions was designed to be modular and extensible. Testing a submission includes:
* Checking if the submission compiles.
* Evaluating Attributes for access modifier, type, initialization where applicable and naming convention.
* Evaluating Constructors for naming convention, access modifier and functionality behavior, like checking for attribute initialization.
* Evaluating Methods for naming convention, access modifier, return types.
* Checking if the solution runs by capturing output of invoked main method and checking it for key predefined output.

For each criteria above, specific information was saved containing a score for each individual test along with feedback.

### Evaluate Attribute Test Format
This test format contains the field being loaded based on the name of the field as a string. It is then checked for its type and access modifier. Depending on the result of the condition, the result containing score and feedback is saved.
```java
try {
    Field fieldName = clazz.getDeclaredField(<Attribute_Name_Placeholder>);
    if (fieldName.getType() == <Variable_Type_Placeholder>.class && Modifier.is<Private/Public/Protected>(fieldName.getModifiers())) {
        result.addTestResults(<Specific Score: Int>, "<fieldName>: Correct attribute name and access modifier type.");
    } else {
        result.addTestResults(<Specific Score: Int>, "<fieldName>: Incorrect attribute name or access modifier type.");
    }
} catch (NoSuchFieldException e) {
    System.err.println("fieldName: Error - " + e.getMessage());
}
```

### Evaluate Constructor Test Format
This test format contains the constructor being loaded with a method called getDeclaredConstructor. For overloaded constructors, parameters are accepted by this method. An instance of this constructor is created and the expected behavior of this constuctor is verified by checking the specific fields that the constructor changes when called. Depending on the outcome, the result containing score and feedback is saved.

```java
try {
    Constructor<?> defaultConstructor = clazz.getDeclaredConstructor();
    Object defaultInstance = defaultConstructor.newInstance();
    fieldName = clazz.getDeclaredField("<Field_Name_Placeholder>");
    fieldName.setAccessible(true);
    String defaultName = (String) fieldName.get(defaultInstance);
    if ("<Expected_String>".equals(defaultName)) {
        result.addTestResults(<Specific_Score: Int>, "<constructorName> Correct default object created.");
    } else {
        result.addTestResults(<Specific_Score: Int>, "<constructorName> Incorrect default object created.");
    }
} catch (NoSuchMethodException | NoSuchFieldException | InstantiationException | IllegalAccessException | InvocationTargetException e) {
    System.err.println("<constructorName> Error - " + e.getMessage());
}
```

### Evaluate Method Test Format
This test format contains the method being loaded by the method's name as a string. Its return type and access modifier is checked and the result containing score and feedback is saved. Where required, the methods are invoked and specific output is checked for.
```java
try {
    Method methodName = clazz.getMethod("<Method_Name_Placeholder>");
    if (methodName.getReturnType() == <Variable_Type_Placeholder>.class && Modifier.is<Public/Private/Protected>(methodName.getModifiers())) {
        result.addTestResults(<Specific_Score: Int>, "<methodName> Correct return type and access modifier.");
    } else {
        result.addTestResults(<Specific_Score: Int>, "<methodName> Incorrect return type or access modifier.");
    }
} catch (NoSuchMethodException e) {
    System.err.println("<methodName>(): Error - " + e.getMessage());
}
```
