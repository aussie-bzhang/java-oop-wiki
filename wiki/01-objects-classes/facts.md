---
title: Objects and Classes
tags: [oop, class, object, constructor, encapsulation, static, instance]
layer: wiki
source_lectures: [lecture11, lecture12, lecture13, lecture19]
related:
  - "[[wiki/03-inheritance-polymorphism/facts|Inheritance & Polymorphism]]"
  - "[[wiki/01-objects-classes/pitfalls|Pitfalls]]"
  - "[[common-mistakes/README|Common Mistakes]]"
---

# Objects and Classes — Facts

**Source lectures**: lecture11 (Week 5), lecture12 (Week 5), lecture13 (Week 6), lecture19 (Week 10)

---

## 1. Class vs Object

> "A class is a general description of the properties and behaviors of some group of entities."
> "An object is a specific member of a class."

- A **class** is a source code blueprint (template) for objects — it specifies behaviors and properties
- An **object** is a specific instance of that class, created with `new`
- The class does not exist physically; an object is a physical entity in memory

```java
// Class declaration
public class BankAccount {
    private int balance;
    private int accountNumber;
    private String accountName;

    public BankAccount(int num, String name) {
        accountNum = num;
        accountName = name;
        balance = 0;
    }

    public void credit(int amount)  { balance = balance + amount; }
    public void debit(int amount)   { balance = balance - amount; }
    public int  getBalance()        { return balance; }
}
```

---

## 2. Creating Objects (Instantiation)

```java
// Two-step process
BankAccount savings;                         // declares reference variable
savings = new BankAccount(1001, "Alice");    // allocates memory, calls constructor

// Shorthand (one step)
BankAccount cheque = new BankAccount(1002, "Bob");
```

- `new` reads the class definition, allocates memory, calls the constructor
- The variable (`savings`) holds a **reference** (memory address) to the object — not the object itself
- Two references can point to the same object: `BankAccount x = savings;`

---

## 3. Instance Variables

- Declared in the class body (not inside any method)
- Each object gets its own copy: `savings.balance` and `cheque.balance` are independent
- Default values if not initialised: `int`/`byte`/`short`/`char` → 0; `float`/`double` → 0.0; `boolean` → false; objects → null

```java
public class BankAccount {
    private int balance;          // instance variable — one per object
    private String accountName;   // instance variable
    public static double interestRate = 0.04; // class variable — one for all
}
```

---

## 4. Encapsulation

> "Any changes to the object's state (its variables) should be made by that object's methods. We should make it difficult, if not impossible, for a client to access an object's variables directly."

Implementation:
1. Declare all instance variables `private`
2. Provide `public` accessor (getter) and mutator (setter) methods
3. Validate inside setters before assigning

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) {
        if (age > 0) { this.age = age; }  // validation in setter
    }
}
```

> "Public variables violate the spirit of encapsulation because they allow the client to reach in and modify the object's internal values directly." — lecture19

---

## 5. Access Modifiers

| Modifier | Same class | Same package | Subclass | Anywhere |
|---|---|---|---|---|
| `private`   | ✓ | ✗ | ✗ | ✗ |
| *(default)* | ✓ | ✓ | ✗ | ✗ |
| `protected` | ✓ | ✓ | ✓ | ✗ |
| `public`    | ✓ | ✓ | ✓ | ✓ |

```java
package s.t;
public class A {
   private int pv;   // only accessible within A
   int d;            // package-private: accessible in same package
   public int pb;    // accessible everywhere
}

package s.u;
public class C {
   A a = new A();
   a.pv = 0;  // ERROR — private
   a.d  = 0;  // ERROR — different package
   a.pb = 0;  // OK — public
}
```

---

## 6. Constructors

- Same name as class, **no return type** (not even `void`)
- Called automatically when `new` is used
- If no constructor is defined, Java provides a default no-arg constructor automatically
- Once you write any constructor, the default constructor disappears — define it explicitly if still needed

```java
public class Cube {
    double length, breadth, height;

    Cube() {                                        // no-arg constructor
        length = breadth = height = 10.0;
    }

    Cube(double l, double b, double h) {            // parameterised constructor
        length = l; breadth = b; height = h;
    }

    public double getVolume() { return length * breadth * height; }
}
```

**Constructor overloading**: multiple constructors with different parameter lists — JVM selects by argument types.

---

## 7. The `this` Reference

Two uses:

```java
// Use 1: disambiguate field vs parameter with same name
public Account(String name, long acctNumber, double balance) {
    this.name       = name;         // this.name = field, name = parameter
    this.acctNumber = acctNumber;
    this.balance    = balance;
}

// Use 2: call another constructor in same class (must be first statement)
public Point() {
    this(0, 0);   // calls Point(int x, int y)
}
```

---

## 8. Static vs Instance Members

```java
public class Counter {
    private static int count = 0;   // ONE copy shared by all objects
    private int id;                  // each object has its own copy

    public Counter() {
        count++;
        this.id = count;
    }

    public static int getCount() { return count; }  // class method: no object needed
    public int getId()           { return id; }      // instance method: needs object
}

// Usage:
Counter.getCount();   // static — via class name
Counter c = new Counter();
c.getId();            // instance — via object reference
```

> "Static methods cannot refer to the non-static data members of the class because values for those only exist for instances." — lecture12

---

## 9. Primitive vs Object (Reference) Variables

```java
int x = 10;
int y = x;      // copy of VALUE — changing y does not affect x

int[] c = {10, 20, 30};
int[] d = c;    // copy of REFERENCE — c and d point to the same array
d[1] = 50;      // also changes c[1]!
```

Objects are always **passed by reference** in Java. The reference is passed by value — the method gets a copy of the address, which points to the original object.

---

## 10. The `toString()` Method

Override `toString()` so objects print usefully:

```java
public class MyPoint {
    private final int x, y;

    public MyPoint(int x, int y) { this.x = x; this.y = y; }

    @Override
    public String toString() { return "X=" + x + " Y=" + y; }
}

MyPoint mp = new MyPoint(37, 47);
System.out.println(mp);   // calls toString() automatically → "X=37 Y=47"
```
