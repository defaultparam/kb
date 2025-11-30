
- A variable is a placeholder for storing a value of a particular type.
```java
int age; // Declaration
age = 35; // Initialization

String language = "java";
String version = "8 or newer";
```

- Alternatively, you can also define variables as follows:
```java
String language = "java", version = "8 or newer";
```

## Type Inference

Since Java 10, you can use `var` instead of specifying type.

```java
var age = 10;
```

During compilation, compiler will automatically 