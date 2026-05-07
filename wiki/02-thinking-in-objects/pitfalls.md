# Thinking in Objects — Student Pitfalls

---

## Pitfall 1: God Class Anti-Pattern

Placing all logic in one giant class (often `Main` or `Library`):
```java
public class Library {
    // 500 lines: user management, book management,
    // borrowing logic, display logic, file I/O, validation...
}
```

**Fix**: Apply Single Responsibility — each class does one thing. Split into `Library` (data), `BorrowService` (operations), `Main` (UI).

---

## Pitfall 2: Returning Internal Mutable Collections Directly

```java
public class Library {
    private List<Book> books = new ArrayList<>();

    public List<Book> getBooks() {
        return books;  // caller can modify the internal list!
    }
}
```

**Fix**: Return an unmodifiable view or a copy:
```java
public List<Book> getBooks() {
    return Collections.unmodifiableList(books);
}
```

---

## Pitfall 3: Overusing Primitive Types for Domain Concepts

```java
private String bookStatus;   // "available", "borrowed", "reserved" — error-prone
private int userType;        // 0=reader, 1=admin — magic numbers
```

**Fix**: Model domain concepts properly:
```java
private BookStatus status;   // enum
private UserRole role;       // enum
```

---

## Pitfall 4: Shallow Object Design — Only Getters and Setters

```java
public class BorrowRecord {
    private String bookIsbn;
    private String userId;
    private LocalDate date;
    // Only getters and setters — no behaviour
}
```

Objects should encapsulate both **state** and **behaviour**. Add meaningful methods:
```java
public boolean isOverdue() {
    return LocalDate.now().isAfter(dueDate);
}

public long getDaysOverdue() {
    return isOverdue() ? ChronoUnit.DAYS.between(dueDate, LocalDate.now()) : 0;
}
```

---

## Pitfall 5: Constructors That Do Too Much

```java
public Library() {
    loadFromDatabase();     // side effects in constructor
    startBackgroundSync();
    registerShutdownHook();
}
```

Constructors should only initialise object state. Heavy operations belong in explicit `init()` or factory methods.
