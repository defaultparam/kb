
- An array is a fixed-size collection of elements of the same data type.
- Elements are stored sequentially, although actual memory layout is JVM-dependent.
- All arrays are created at runtime.
### Declaration

```java
int[] array;
int array[];
```
### Initialization with literals

```java
int[] numbers = {1, 2, 3, 4};

int a = 1, b = 2, c = 3, d = 4;
int[] numbers2 = {a, b, c, d};
```
### Initialization using `new`

```java
int n = 6;
int[] numbers = new int[n];
int[] numbers2 = new int[] {1, 2, 3};
```

> [!info] Size Constraint
> Maximum array size is limited by `Integer.MAX_VALUE`, but real limits are slightly smaller due to JVM overhead.

---
## **Defaults and Mutability**

- Primitive arrays initialize with default values (0, false, `\u0000`, etc.).
- Reference-type arrays initialize with `null`.
- Arrays are mutable; elements can be reassigned.

---
## **Using Utility Methods**

> [!info] `Arrays` utility class
> There is a default utility class in `java.util` that holds various methods for manipulating arrays (such as sorting and searching).

```java
char[] characters = new char[10];

Arrays.fill(characters, 0, 5, 'A');
Arrays.fill(characters, 5, 10, 'B');

System.out.println(Arrays.toString(characters));
// Output: [A, A, A, A, A, B, B, B, B, B]
```
