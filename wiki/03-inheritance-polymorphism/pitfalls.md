# Inheritance and Polymorphism — Student Pitfalls

---

## Pitfall 1: IS-A vs HAS-A Confusion

**Classic example from student work**:
```java
// Wrong — a Pool is NOT a type of Cube
class Pool extends Cube { }

// Wrong — a swimming pool has dimensions, not an identity as a cube
class SwimmingPool extends RectangularPrism {
    // capacity formula requires knowing 1 m³ = 1000 litres
}
```

**Correct approach**:
```java
class SwimmingPool {
    private double length;
    private double width;
    private double depth;

    public double calculateVolume() {
        return length * width * depth;
    }

    /** Returns capacity in litres (1 cubic metre = 1000 litres). */
    public double calculateCapacityLitres() {
        return calculateVolume() * 1000;
    }
}
```

**Rule**: Ask "Is a Pool fundamentally a type of Cube?" — No. A Pool *has* dimensions; it doesn't *inherit* cube behaviour.

---

## Pitfall 2: Forgetting `super()` in Subclass Constructor

```java
public class FictionBook extends Book {
    private String genre;

    public FictionBook(String isbn, String title, String author, String genre) {
        // Missing: super(isbn, title, author);
        this.genre = genre;  // fields from Book are not initialised!
    }
}
```

**Rule**: If the superclass has no no-arg constructor, the subclass constructor **must** explicitly call `super(...)` as its first statement.

---

## Pitfall 3: Missing `@Override` Annotation

```java
public class Dog extends Animal {
    public String Sound() {  // Typo: capital S — this is a NEW method, not an override!
        return "Woof";
    }
}
```

**Fix**: Use `@Override`. If the method signature doesn't match the parent, the compiler catches it:
```java
@Override  // compiler error if Sound() doesn't match Animal.sound()
public String sound() {
    return "Woof";
}
```

---

## Pitfall 4: Calling Subclass-Specific Methods Through Parent Reference

```java
Animal a = new Dog("Rex");
a.fetch();  // compile error — Animal doesn't have fetch()
```

**Fix**: Use `instanceof` and cast:
```java
if (a instanceof Dog) {
    ((Dog) a).fetch();
}
```

Or design so that `fetch()` belongs to the `Animal` interface if it applies broadly.

---

## Pitfall 5: Overriding `toString()` or `equals()` Incorrectly

```java
// Wrong signature — not actually overriding equals!
public boolean equals(String other) { ... }

// Correct:
@Override
public boolean equals(Object obj) {
    if (!(obj instanceof Book)) return false;
    Book other = (Book) obj;
    return this.isbn.equals(other.isbn);
}
```

---

## Pitfall 6: Using Array Instead of ArrayList for Polymorphic Collection

```java
Book[] books = new Book[100]; // fixed size, messy null handling
```

**Prefer**:
```java
List<Book> books = new ArrayList<>();  // dynamic, polymorphic, iterable
```
