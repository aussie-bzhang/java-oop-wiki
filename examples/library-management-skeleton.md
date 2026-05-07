# Example: Library Management System

This is a structural skeleton illustrating best-practice patterns from high-scoring student submissions.  
It demonstrates: abstract class, interface, inheritance, polymorphism, custom exceptions, package structure.

---

## Package Structure

```
com/example/library/
├── exception/
│   ├── BookNotAvailableException.java
│   ├── UserAlreadyExistsException.java
│   ├── InvalidCredentialException.java
│   └── MaxBorrowLimitExceededException.java
├── model/
│   ├── Book.java                  (abstract class)
│   ├── FictionBook.java           (extends Book, implements Borrowable)
│   ├── Textbook.java              (extends Book, implements Borrowable)
│   ├── User.java                  (abstract class)
│   ├── Reader.java                (extends User)
│   ├── Administrator.java         (extends User)
│   └── BorrowRecord.java
├── interfaces/
│   ├── Borrowable.java
│   ├── Searchable.java
│   └── Manageable.java
├── service/
│   └── Library.java
└── ui/
    └── Main.java
```

---

## Key Class Skeletons

### Book.java (abstract class)

```java
package com.example.library.model;

/**
 * Abstract base class for all library items.
 * Subclasses must define how to display item information.
 */
public abstract class Book {
    private String isbn;
    private String title;
    private String author;

    public Book(String isbn, String title, String author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
    }

    /** Displays full item information (must be implemented by subclass). */
    public abstract void displayInfo();

    // Getters
    public String getIsbn()   { return isbn; }
    public String getTitle()  { return title; }
    public String getAuthor() { return author; }
}
```

---

### Borrowable.java (interface)

```java
package com.example.library.interfaces;

/**
 * Defines behaviour for items that can be borrowed and returned.
 */
public interface Borrowable {
    boolean isAvailable();
    void borrow(String userId);
    void returnItem();

    default String getAvailabilityStatus() {
        return isAvailable() ? "Available" : "Borrowed";
    }
}
```

---

### FictionBook.java (concrete class)

```java
package com.example.library.model;

import com.example.library.interfaces.Borrowable;
import com.example.library.interfaces.Searchable;

/**
 * Represents a fiction book. Can be borrowed and searched by title/author.
 */
public class FictionBook extends Book implements Borrowable, Searchable {
    private boolean borrowed = false;
    private String borrowedBy = null;

    public FictionBook(String isbn, String title, String author) {
        super(isbn, title, author);
    }

    @Override
    public void displayInfo() {
        System.out.println("[Fiction] " + getTitle() + " by " + getAuthor()
                           + " — " + getAvailabilityStatus());
    }

    @Override public boolean isAvailable() { return !borrowed; }

    @Override
    public void borrow(String userId) {
        this.borrowed = true;
        this.borrowedBy = userId;
    }

    @Override
    public void returnItem() {
        this.borrowed = false;
        this.borrowedBy = null;
    }

    @Override
    public boolean matchesQuery(String query) {
        String q = query.toLowerCase();
        return getTitle().toLowerCase().contains(q)
               || getAuthor().toLowerCase().contains(q)
               || getIsbn().contains(q);
    }
}
```

---

### BookNotAvailableException.java

```java
package com.example.library.exception;

/**
 * Thrown when a user attempts to borrow a book that is not available.
 */
public class BookNotAvailableException extends Exception {
    public BookNotAvailableException(String message) {
        super(message);
    }
}
```

---

### Library.java (service class)

```java
package com.example.library.service;

import com.example.library.exception.*;
import com.example.library.interfaces.Borrowable;
import com.example.library.model.*;
import java.util.*;

/**
 * Core library service: manages books and borrow operations.
 */
public class Library {
    private Map<String, Book> bookCatalog = new HashMap<>();
    private Map<String, User> users = new HashMap<>();

    public void addBook(Book book) {
        bookCatalog.put(book.getIsbn(), book);
    }

    /**
     * Borrows a book for a given user.
     * @throws BookNotAvailableException if the book is already borrowed
     * @throws InvalidCredentialException if the user does not exist
     */
    public void borrowBook(String isbn, String userId)
            throws BookNotAvailableException, InvalidCredentialException {
        Book book = bookCatalog.get(isbn);
        if (book == null) throw new InvalidCredentialException("Book not found: " + isbn);
        if (!(book instanceof Borrowable)) throw new BookNotAvailableException("Not borrowable.");

        Borrowable borrowable = (Borrowable) book;
        if (!borrowable.isAvailable()) {
            throw new BookNotAvailableException("Book '" + book.getTitle() + "' is currently borrowed.");
        }
        borrowable.borrow(userId);
    }
}
```

---

## Design Principles Demonstrated

1. **Abstract class `Book`**: defines shared state (isbn, title, author) and enforces `displayInfo()`
2. **Interface `Borrowable`**: a cross-cutting CAN-DO behaviour not tied to the class hierarchy
3. **Polymorphism in service**: `Library` stores `Map<String, Book>` — works with any Book subtype
4. **Custom exceptions**: thrown and caught, not just defined
5. **Package separation**: model, exception, service, ui have distinct responsibilities
