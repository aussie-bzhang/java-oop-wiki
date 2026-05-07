---
title: Inheritance and Polymorphism
tags: [oop, inheritance, extends, super, override, polymorphism, dynamic-binding]
layer: wiki
source_lectures: [lecture20, lecture23]
related:
  - "[[wiki/01-objects-classes/facts|Objects & Classes]]"
  - "[[wiki/05-abstract-interfaces/facts|Abstract Classes & Interfaces]]"
  - "[[wiki/03-inheritance-polymorphism/pitfalls|Pitfalls]]"
  - "[[common-mistakes/README|Common Mistakes]]"
---

# Inheritance and Polymorphism — Facts

**Source lectures**: lecture20 (Week 11), lecture23 (Week 14)

---

## 1. What is Inheritance?

> "Inheritance: a key feature of OOP that offers the ability of a class to inherit an existing class and increase its capabilities. It allows for the implicit definition of variables or methods for a class through an existing class."

```java
class Person {
    String name;
    public Person(String name) { this.name = name; }
    public void message() { System.out.println("This is person class"); }
}

class Student extends Person {
    int studentId;
    public Student(String name, int id) {
        super(name);          // calls Person constructor
        this.studentId = id;
    }
    @Override
    public void message() { System.out.println("This is student class"); }
}
```

- `extends` declares an IS-A relationship
- A class can have **only one** direct parent (single inheritance)
- A parent class can have multiple child classes

---

## 2. The `super` Keyword — Three Uses

```java
// Use 1: refer to parent class instance variable (when same name exists in child)
class Dog extends Animal {
    String color = "black";
    void printColor() {
        System.out.println(color);        // Dog's color
        System.out.println(super.color);  // Animal's color
    }
}

// Use 2: call parent class method
class FastCar extends Car {
    void displayMsg() {
        System.out.println("In child class FastCar");
        super.displayMsg();   // calls Car.displayMsg()
    }
}

// Use 3: call parent class constructor (must be FIRST statement)
class Dog extends Animal {
    int fleas;
    public Dog(String name, int fleas) {
        super(name);          // Animal constructor must come first
        this.fleas = fleas;
    }
}
```

> "If the first line is neither this() nor super(), the compiler automatically inserts a call to the parameterless superclass constructor." — lecture20

---

## 3. Constructor Chaining

When `super()` is not explicit, Java inserts it automatically. This causes a compile error if the parent has no no-arg constructor:

```java
class Parent {
    int _x;
    Parent(int x) { _x = x; }   // no default constructor!
}

class Child extends Parent {
    int _y;
    Child(int y) {
        // compiler inserts super() here — but Parent() doesn't exist!
        _y = y;
    }  // COMPILE ERROR
}
```

**Two solutions**:
1. Explicitly call `super(someValue)` in the child constructor
2. Add a no-arg constructor to the parent

**Execution order**:
1. Call parent constructor (`super()`)
2. Initialise fields of current class
3. Execute body of current constructor

---

## 4. Method Overriding

> "A child class can override the definition of an inherited method in favor of its own. The type of the object executing the method determines which version is invoked."

Rules for valid override:
- Same method name and parameter list (signature)
- Same or covariant (narrower) return type
- Same or weaker access modifier (cannot make more restrictive)
- Cannot add new checked exceptions

```java
class SuperClass {
    void methodA() { System.out.println("In SuperClass"); }
}

class SubClass extends SuperClass {
    @Override
    void methodA() { System.out.println("In SubClass — Overriding!"); }  // override

    void methodA(int i) { System.out.println("In SubClass — Overloading!"); }  // overload
}
```

**Cannot override**:
- `private` methods
- `static` methods
- `final` methods
- Methods in `final` classes

Access overridden method via `super.methodA()` when needed.

---

## 5. Overloading vs Overriding

| | Overloading | Overriding |
|---|---|---|
| Location | Same class | Parent + child class |
| Signature | **Different** (parameter types/count) | **Same** |
| Return type | Can differ | Same or covariant |
| Purpose | Same operation, different data types | Redefine parent behaviour for subtype |

---

## 6. Polymorphism

> "Polymorphism occurs when the compile-time type and the runtime type are not consistent with each other."

Three conditions for polymorphism:
1. Inheritance (or interface implementation)
2. Method overriding
3. Parent class reference pointing to child class object

```java
// compile-time type = Person, runtime type = Student
Person p = new Student();
p.message();   // calls Student.message() — determined at RUNTIME (dynamic binding)
```

**Dynamic binding** (runtime polymorphism): JVM looks up the actual object type at runtime and calls the correct overridden method.

**Static binding** (compile-time polymorphism): method overloading — resolved at compile time.

---

## 7. Polymorphism Through Inheritance

```java
class Animal { public void sound() { System.out.println("..."); } }
class Dog extends Animal { public void sound() { System.out.println("汪汪汪"); } }
class Cat extends Animal { public void sound() { System.out.println("喵喵喵"); } }

Animal animal1 = new Dog();
Animal animal2 = new Cat();
animal1.sound();   // → 汪汪汪  (Dog's version)
animal2.sound();   // → 喵喵喵  (Cat's version)
```

---

## 8. Polymorphism Through Interfaces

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

> "A variable of an interface type can also reference an instance of its implementing class. This is another manifestation of polymorphism." — lecture23

---

## 9. Advantages of Polymorphism

> "Applications do not need to write separate code for each derived class, as they can be processed through the abstract base class. This technique, known as 'handling the variability with invariance,' greatly improves code reusability." — lecture23

---

## 10. Controlling Inheritance — `protected`

- `protected` members are inherited into child classes
- Accessible within the class, same package, AND in subclasses
- Private members of parent are **not inherited** — child can only access them through public/protected parent methods

```java
// Private members not directly accessible in subclass:
class Child extends Parent {
    void doSomething() {
        // parent.privateField = 5;  // ERROR
        parent.publicMethod();       // OK — calls parent method that accesses private field
    }
}
```
