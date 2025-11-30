
Wrapper classes in Java are **object representations of primitive data types**.

They "wrap" a primitive value inside an object so it can be used where objects are required.

There are 8 wrapper classes in Java (one for each primitive):
1. Byte
2. Short
3. Integer
4. Long
5. Float
6. Double
7. Boolean
8. Character

> [!INFO]
> All wrapper classes are located in `java.lang` package.
### Why Wrapper classes?

1. **Collections only accept objects**: You cannot put `int` into an `ArrayList`, so it becomes `Integer`.
2. **Autoboxing / Unboxing**
	- Java automatically converts:
	    - `int → Integer` (autoboxing)    
	    - `Integer → int` (unboxing)
3. **Utility methods**: Each wrapper class contains helpful functionality.

> [!example]
> ```java
>Integer.parseInt("123")
>Character.isDigit('9')
>```

4. **Nullability**: Primitive types cannot be null, but wrapper types can.