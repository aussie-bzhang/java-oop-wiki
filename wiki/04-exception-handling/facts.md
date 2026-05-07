---
title: Exception Handling
tags: [oop, exception, try, catch, finally, throws, throw, checked, unchecked]
layer: wiki
source_lectures: [lecture18]
related:
  - "[[wiki/04-exception-handling/pitfalls|Pitfalls]]"
  - "[[common-mistakes/README|Common Mistakes]]"
---

# Exception Handling — Facts

**Source lectures**: lecture18 (Week 10)

---

## 1. What Are Exceptions?

> "Exceptions in Java are events that occur during the execution of a program that disrupt the normal flow of code execution. They represent exceptional conditions or errors that can happen at runtime."

Common causes:
- Programming errors (e.g. dividing by zero, null pointer)
- Invalid user input
- Resource problems (file not found, network timeout)

---

## 2. Exception Hierarchy

```
Throwable
├── Error              (JVM-level problems — do NOT catch)
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception
    ├── RuntimeException      ← UNCHECKED (no compile-time requirement)
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── ArithmeticException         (e.g. divide by zero)
    │   ├── ClassCastException
    │   └── IllegalArgumentException
    └── IOException           ← CHECKED (must declare or catch)
        └── FileNotFoundException
```

**Checked exceptions**: compiler requires you to handle them (try-catch or `throws` declaration).  
**Unchecked exceptions**: extend `RuntimeException` — no forced handling, often indicate programming bugs.

---

## 3. The Five Keywords

`try` — `catch` — `throw` — `throws` — `finally`

```java
try {
    // Code that might throw an exception
    int d = 0;
    int a = 42 / d;              // throws ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("Division by zero: " + e.getMessage());
} catch (Exception e) {
    System.out.println("Other error: " + e.getMessage());
} finally {
    // Always runs — use for cleanup (close files, connections, etc.)
    System.out.println("This always executes");
}
```

> "Once an exception is thrown, program control transfers out of the try block into the catch block. Execution never returns to the try block from a catch." — lecture18

---

## 4. Multiple catch Clauses

- Each catch handles a different exception type
- Inspected **in order** — put more specific types first
- After one catch executes, others are bypassed

```java
try {
    int a = args.length;
    int b = 42 / a;         // possible ArithmeticException
    int c[] = {1};
    c[42] = 9;              // possible ArrayIndexOutOfBoundsException
} catch (ArithmeticException e) {
    System.out.println("Arithmetic: " + e);
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array: " + e);
}
```

---

## 5. The `throw` Statement

Manually throw an exception:

```java
static void aMethod() {
    try {
        throw new NullPointerException("demo");
    } catch (NullPointerException e) {
        System.out.println("Caught inside aMethod.");
        throw e;   // rethrow to caller
    }
}
```

> "The flow of execution stops immediately after the throw statement; any subsequent statements are not executed." — lecture18

---

## 6. The `throws` Clause

Declares that a method may throw a checked exception — caller must handle it:

```java
static void throwOne() throws IllegalAccessException {
    System.out.println("Inside throwOne.");
    throw new IllegalAccessException("demo");
}

public static void main(String args[]) {
    try {
        throwOne();
    } catch (IllegalAccessException e) {
        System.out.println("Caught: " + e.getMessage());
    }
}
```

---

## 7. The `finally` Block

Always executes whether or not an exception occurred. Used for guaranteed cleanup.

```java
static void methodB() {
    try {
        System.out.println("inside methodB");
        return;           // finally still runs before the method actually returns
    } finally {
        System.out.println("methodB's finally");
    }
}
```

---

## 8. Custom Exception Classes

```java
// Define
class MyException extends Exception {
    private int detail;

    MyException(int a) {
        detail = a;
    }

    public String toString() {
        return "MyException[" + detail + "]";
    }
}

// Use
static void compute(int a) throws MyException {
    System.out.println("Called compute(" + a + ")");
    if (a > 10)
        throw new MyException(a);
    System.out.println("Normal exit");
}

public static void main(String args[]) {
    try {
        compute(1);
        compute(20);   // throws
    } catch (MyException e) {
        System.out.println("Caught: " + e);
    }
}
```

---

## 9. Chained Exceptions

Link one exception to another to preserve cause information:

```java
try {
    loadFile(path);
} catch (IOException e) {
    throw new DataLoadException("Failed to load " + path, e);  // chained
}
```

Two Throwable constructors support chaining:
- `Throwable(Throwable causeExc)`
- `Throwable(String msg, Throwable causeExc)`

---

## 10. Nested try Statements

```java
try {
    int a = args.length;
    int b = 42 / a;
    try {                    // nested try
        if (a == 1)
            a = a / (a - a);              // divide by zero
        if (a == 2) {
            int c[] = {1};
            c[4] = 9;                     // array out of bounds
        }
    } catch (ArrayIndexOutOfBoundsException e) {
        System.out.println("Array index out-of-bounds: " + e);
    }
} catch (ArithmeticException e) {
    System.out.println("Divide by 0: " + e);
}
```
