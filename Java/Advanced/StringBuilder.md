#todo #refactor

- `StringBuilder` creates **mutable** string objects.
- It is available in `java.lang`; no import is required.
- Use `.toString()` to convert a `StringBuilder` back to a `String`.

---
## **Key Methods**

- `int length()` — returns number of characters.
- `char charAt(int index)` — returns character at the given index.
- `void setCharAt(int index, char ch)` — sets a character at the given index.
- `StringBuilder deleteCharAt(int index)` — removes the character at the position.
- `StringBuilder append(String str)` — appends a string.
- `StringBuilder insert(int offset, String str)` — inserts a string at the given position.
- `StringBuilder replace(int start, int end, String str)` — replaces characters in range.
- `StringBuilder delete(int start, int end)` — deletes characters in range.
- `StringBuilder reverse()` — reverses the sequence.

---
## **Length vs Capacity**

- `length()` = number of characters stored.
- `capacity()` = total internal buffer space available before reallocation.