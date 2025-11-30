
- A string is a sequence of characters (`char[]`) represented as an object of type `String`.    
- Strings are **immutable**.
- A string reference may be `null`.
- Strings can be created using literals or the `new` keyword.

---
## **Useful Methods in `String` Class**

- `isEmpty()`
- `length()`
- `charAt(index)`
- `toUpperCase()`
- `toLowerCase()`
- `startsWith(prefix)`
- `endsWith(suffix)`
- `contains(value)`
- `substring(begin, end)`
- `replace(old, new)`
- `trim()`
- `concat()`

> [!info] Other ways to concatenate
> 
> - Using the `+` operator (see [[+ Operator page]])
>     

- `equals()`
- `equalsIgnoreCase()`

> [!info] Other ways of comparing  
> `==` compares _references_, not contents.
> 
> > [!warning] WARNING  
> > Do not use `==` to compare string contents.

---
## **Processing Strings**

### Conversion Between Strings and Arrays

```java
char[] chars = { 'A', 'B', 'C' };
String str = String.valueOf(chars);
char[] fromStr = str.toCharArray();
```
### Splitting Strings

```java
String text = "a long text";
String[] words = text.split(" "); // {"a", "long", "text"}
```
### Iterating Characters

```java
String name = "Isaac Newton";
for (int i = 0; i < name.length(); i++) {
    System.out.print(name.charAt(i) + " ");
}
```

---
## **String Formatting**

### `System.out.printf()`

Format specifiers:
- `%d` — integer
- `%s` — string
- `%f` — floating point (`%.2f` for 2 decimals)
- `%c` — character

```java
System.out.printf("My name is %s. I was born in %d", "Param", 2001);
```
### `String.format()`

```java
int favNumber = 7;
String str = String.format("My favNumber is %d", favNumber);
```
### `String.formatted()`

```java
String x = "My name is %s. My birth year is %d".formatted("Param", 2001);
```

> [!note] StringBuilder  
> See [[StringBuilder]] for mutable string operations.

---
## **Text Blocks**

- Multi-line strings using `"""`.   

> [!example] Multi-line string
> 
> ```java
> String str = """
>     Hello, friend.
>     Nice to meet you.
>     """;
> ```
### Indentation Rules

- Java removes the **common leading indentation** from all lines.
- If the closing delimiter appears on its own line, Java adds a trailing newline.

> [!note]  
> Text blocks do not support interpolation directly. Use `String.format()` or `formatted()`.
