# Objects and Classes — Student Pitfalls

---

## Pitfall 1: Filename Does Not Match Class Name

**Error**: `public class SolutionA` in a file called `question1.java`  
**Effect**: Compilation error on any standard Java setup  
**Rule**: `public class Foo` → file must be named `Foo.java` (case-sensitive)

---

## Pitfall 2: Multiple Unrelated Classes in One File

**What students do**: Put three assignment questions into one file for convenience.  
**Effect**: Compilation confusion, structure problems, deductions.  
**Fix**: One `public` class per file, one file per logical unit.

---

## Pitfall 3: Making Helper Classes `static` Incorrectly

**Example seen in student work**:
```java
// Wrong — StatisticsCalculator is a meaningful class, not a utility
public static class StatisticsCalculator { ... }
```
**When `static` nested class is appropriate**: When the nested class doesn't need access to the outer class's instance members.  
**When regular (non-static) class is appropriate**: Almost always for top-level design classes.

---

## Pitfall 4: Default Constructor Disappears After Adding Custom Constructor

```java
class Point {
    public Point(int x, int y) { ... }  // custom constructor defined
}

Point p = new Point();  // CompileError! No default constructor anymore
```
**Fix**: Explicitly define the no-arg constructor if you need it.

---

## Pitfall 5: Constructors vs Methods

| | Constructor | Method |
|---|---|---|
| Name | Same as class | Any name |
| Return type | None (not even void) | Has return type |
| Called | With `new` | On an object/class |

Common confusion: writing `public void Circle(double r)` — this is a method named `Circle`, NOT a constructor.

---

## Pitfall 6: Public Fields (Missing Encapsulation)

```java
public class Book {
    public String title;   // Bad — anyone can modify directly
    public double price;
}
```
**Always use `private` fields with getters/setters.** This allows validation, future refactoring, and is required by assignment rubrics.
