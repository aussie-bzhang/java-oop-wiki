---
title: Abstract Classes and Interfaces
tags: [oop, abstract, interface, implements, polymorphism, enum]
layer: wiki
source_lectures: [lecture21]
related:
  - "[[wiki/03-inheritance-polymorphism/facts|Inheritance & Polymorphism]]"
  - "[[wiki/05-abstract-interfaces/pitfalls|Pitfalls]]"
  - "[[common-mistakes/README|Common Mistakes]]"
---

# Abstract Classes and Interfaces — Facts

**Source lectures**: lecture21 (Week 13)

---

## 1. Abstraction

> "Abstraction in Java is the process of showing only the required information to the user by hiding other details. By abstraction, the user will have the information on what the object does instead of how it does it." — lecture21

In Java, abstraction is achieved using **abstract classes** and **interfaces**.

---

## 2. Abstract Classes

```java
public abstract class Shape {
    public String shapeName;

    public Shape() {}
    public Shape(String shapeName) { this.shapeName = shapeName; }

    // Abstract method — subclass MUST implement
    public abstract double getArea();

    // Non-abstract method — inherited as-is
    public void showShape() {
        System.out.println("The geometric shape is: " + shapeName);
    }
}
```

Rules:
- Cannot be instantiated: `new Shape()` → compile error
- Can have **both** abstract and non-abstract methods
- Can have constructors (called via `super()` from subclass)
- Constructors **cannot** be abstract
- Static methods **cannot** be abstract
- If a class has at least one abstract method → class must be declared `abstract`
- Subclass must implement ALL abstract methods, or must itself be `abstract`

---

## 3. Subclassing an Abstract Class

```java
public class Circle extends Shape {
    public double radius;
    public static final double PI = 3.14;

    public Circle() {}
    public Circle(String shapeName, double radius) {
        super(shapeName);        // call abstract class constructor
        this.radius = radius;
    }

    @Override
    public double getArea() {
        System.out.println("Circular area is: " + PI * radius * radius);
        return PI * radius * radius;
    }
}

public class Rectangle extends Shape {
    public double width, length;

    public Rectangle(String shapeName, double width, double length) {
        super(shapeName);
        this.width = width; this.length = length;
    }

    @Override
    public double getArea() {
        System.out.println("Rectangular area is: " + width * length);
        return width * length;
    }
}
```

> "NOTE: A subclass that does not implement an abstract method of a parent class is itself an abstract class." — lecture21

---

## 4. Interfaces

> "Interface — looks much like a class, except all of its methods must be abstract and all of its data (if any) must be static final."

```java
public interface Flyable {
    int MAX_HEIGHT = 1000;    // implicitly public static final
    void fly();               // implicitly public abstract
}

public interface Swimmable {
    int MAX_SPEED = 10;
    void swim();
}

// A class can implement MULTIPLE interfaces
class Duck implements Flyable, Swimmable {
    String name;
    public Duck(String name) { this.name = name; }

    @Override
    public void fly() {
        System.out.println(name + " can fly up to " + MAX_HEIGHT + " meters.");
    }

    @Override
    public void swim() {
        System.out.println(name + " can swim at max " + MAX_SPEED + " km/h.");
    }
}
```

> "The Java compiler adds public and abstract keywords before interface methods. It adds public, static and final before data members." — lecture21

---

## 5. Interface Polymorphism

```java
interface Animal { void makeSound(); }

class Dog implements Animal {
    public void makeSound() { System.out.println("Dog is barking"); }
}
class Cat implements Animal {
    public void makeSound() { System.out.println("Cat is meowing"); }
}

Animal dog = new Dog();
Animal cat = new Cat();
dog.makeSound();   // → Dog is barking
cat.makeSound();   // → Cat is meowing
```

Using interface-type references for polymorphism:

```java
Drawable[] shapes = new Drawable[2];
shapes[0] = new Circle();
shapes[1] = new Square();
for (Drawable s : shapes) { s.draw(); }
```

---

## 6. Abstract Class vs Interface — Comparison

| | Abstract Class | Interface |
|---|---|---|
| Instantiation | Cannot | Cannot |
| Methods | Abstract + non-abstract | All abstract (Java 7); default methods allowed (Java 8+) |
| Instance fields | Yes | No (only `public static final` constants) |
| Constructors | Yes | No |
| Inheritance | Single (`extends`) | Multiple (`implements`) |
| When to use | IS-A + shared state/code | CAN-DO behaviour across unrelated classes |

> "In Java, inheritance embodies the relationship of 'is a', while interface embodies the meaning of 'has a' aggregation." — lecture21

> "Create an abstract class when you want to provide data or methods that subclasses can inherit AND the subclasses will need to override some specific methods. Create an interface when you know what actions you want to include, but you want every user to define behavior separately." — lecture21

---

## 7. Practical Example — Area and Volume

```java
interface Area {
    double PI = 3.14;
    double area();
}

interface Volume {
    double volume();
}

class Circle implements Area {
    public double area() { /* ... */ }
}

class BOX implements Area, Volume {    // implements BOTH interfaces
    public double area()   { /* ... */ }
    public double volume() { /* ... */ }
}
```

---

## 8. Java 8 Default Methods

Allow adding implemented methods to interfaces without breaking existing code:

```java
interface Vehicle {
    void start();

    default void turnOff() {
        System.out.println("Vehicle is turning off.");
    }
}

class Car implements Vehicle {
    public void start() { System.out.println("Car started."); }
    // turnOff() inherited from interface — no need to override
}
```

---

## 9. Java 8 Static Methods in Interfaces

```java
interface MathOperations {
    static int add(int a, int b) { return a + b; }
}

// Call without creating an instance:
int sum = MathOperations.add(5, 10);
```

---

## 10. Design Principles (from lecture21)

**Single Responsibility**: each abstract class should handle only one responsibility.  
**Open-Closed**: open for extension, closed for modification — add new subclasses without changing the base.  
**Liskov Substitution**: any subclass can replace the parent class without breaking the program.  
**Dependency Inversion**: depend on abstractions, not concrete implementations.  
**Interface Segregation**: don't force classes to implement methods they don't need — split large interfaces.

> "From a development perspective: prefer interfaces, because interfaces allow multiple inheritance." — lecture21
