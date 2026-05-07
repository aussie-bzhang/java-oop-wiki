# Abstract Classes and Interfaces — Student Pitfalls

---

## Pitfall 1: Required Abstract Class Replaced With Regular Class

**Assignment says**: "Use an abstract class for User."  
**Student does**: `public class User { ... }` (concrete, instantiable)

**How markers detect this**: They look for `abstract` in the class declaration.  
**Impact**: Significant marks lost for OOP design criterion.  
**Fix**: `public abstract class User { ... }` and add at least one abstract method.

---

## Pitfall 2: Interface Defined but Variables Declared Using Concrete Type

```java
// Interface Borrowable is defined, but...
FictionBook book = new FictionBook("1984");  // loses polymorphism!

// Should be:
Borrowable book = new FictionBook("1984");  // now polymorphic
```

And in service methods:
```java
// Anti-pattern:
public void processReturn(FictionBook book) { ... }

// Better:
public void processReturn(Borrowable item) { ... }  // works for any Borrowable
```

---

## Pitfall 3: Substituting Interface for Abstract Class

**Context**: Assignment requires both an abstract class AND an interface.  
**Student does**: Uses only interfaces, no abstract class.

**Rule**: If the assignment says "use an abstract class", you need `abstract class`. Interfaces alone do not satisfy this requirement.

---

## Pitfall 4: Not Implementing All Interface Methods

```java
public class Textbook extends Book implements Borrowable {
    // Student forgets to implement returnItem()
}
// Result: compile error "Textbook is not abstract and does not override abstract method"
```

**Fix**: Use IDE's "Implement Interface Methods" feature, or ensure all interface methods have a body in the implementing class.

---

## Pitfall 5: Using String for Status/Priority (Should Be Enum)

```java
// Anti-pattern:
private String status = "IN_PROGRESS";
if (status.equals("COMPLETED")) { ... }   // typo-prone, no IDE help

// Better:
private TaskStatus status = TaskStatus.IN_PROGRESS;
if (status == TaskStatus.COMPLETED) { ... }  // compile-time safe
```

**Why enum is strongly preferred**: Type safety at compile time, no typos, better switch support, easier refactoring.

---

## Pitfall 6: Abstract Class With No Abstract Methods

```java
public abstract class Vehicle {
    private String brand;
    // No abstract methods!
}
```

While technically valid Java, this defeats the purpose. An abstract class should define at least one abstract method that subclasses must implement, otherwise a regular class would serve as well.

---

## Pitfall 7: Interface With Too Many Methods (Fat Interface)

```java
public interface UserOperations {
    void register(); void login(); void logout();
    void borrowBook(); void returnBook(); void searchBook();
    void adminAddBook(); void adminRemoveBook(); void viewReports();
}
```

**Problem**: Every class implementing this must implement ALL methods, even irrelevant ones.  
**Fix**: Split into smaller, focused interfaces (Interface Segregation Principle):
- `Authenticatable` — `login()`, `logout()`
- `Borrowable` — `borrowBook()`, `returnBook()`
- `Manageable` — `addBook()`, `removeBook()`
