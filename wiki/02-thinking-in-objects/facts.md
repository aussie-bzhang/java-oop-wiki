---
title: Thinking in Objects — OOP Design
tags: [oop, uml, class-diagram, composition, association, design, program-design]
layer: wiki
source_lectures: [lecture15, lecture22]
related:
  - "[[wiki/01-objects-classes/facts|Objects & Classes]]"
  - "[[wiki/03-inheritance-polymorphism/facts|Inheritance & Polymorphism]]"
  - "[[wiki/02-thinking-in-objects/pitfalls|Pitfalls]]"
---

# Thinking in Objects — OOP Design Facts

**Source lectures**: lecture15 (Week 8), lecture22 (Week 14)

---

## 1. Program Design Process

> "The user story is to a good software product as the screenplay is to a good film." — lecture15

Steps:
1. Requirements analysis (user stories)
2. Program design (class diagrams, system behaviour)
3. Coding
4. Testing
5. Maintenance

A **user story** describes software functionality from the user's perspective:
- Nouns in the story → objects/classes to create
- Verbs in the story → methods (behaviours) the objects perform

---

## 2. UML Class Diagram

A class in UML has three sections:

```
+----------------------------------+
| Book                             |  ← Class name
|----------------------------------|
| - id: int                        |  ← Attributes (- = private)
| - title: String                  |  ← (+ = public, # = protected)
| - author: String                 |
|----------------------------------|
| + borrow(reader: Reader): void   |  ← Methods
| + returnBook(): void             |
+----------------------------------+
```

UML access modifiers:
- `+` public
- `-` private
- `#` protected

---

## 3. Four Class Relationships

### Dependency (虚线带箭头 / dashed arrow)
One class uses another temporarily (method parameter or local variable). Short-term, no persistent reference stored.

```
EmailService ..> User
// EmailService uses User.getEmail() in one method, but doesn't store User
```

### Association (实线 / solid line)
Two classes have a lasting connection — one stores a reference to the other. Often with multiplicity (`1..*`, `*`).

```
Professor --- Student  (1..* on both sides)
// professor.getStudents(), student.getProfessors()
```

### Aggregation (空心菱形 / open diamond)
Whole-part relationship where the part can exist independently.

```
Library ◇--- Book   (Library HAS-A list of Books; Book can exist without Library)
```

### Inheritance (实线带三角 / solid arrow to parent)
IS-A relationship. Subclass inherits all parent attributes and methods.

```
Dog --|> Animal
本科课程 --|> 课程
```

---

## 4. Composition vs Inheritance (IS-A vs HAS-A)

| Relationship | Keyword | Example |
|---|---|---|
| IS-A (inheritance) | `extends` | `FictionBook` IS-A `Book` |
| HAS-A (composition) | field | `Library` HAS-A list of `Book`s |

> Classic mistake observed in student work: modelling a swimming pool as a subclass of Cube.  
> A Pool is NOT a Cube — it HAS dimensions (length, width, depth).

```java
// WRONG
class Pool extends Cube { ... }

// CORRECT
class Pool {
    private double length, width, depth;

    public double calculateVolume() { return length * width * depth; }

    /** 1 cubic metre = 1000 litres */
    public double calculateCapacityLitres() { return calculateVolume() * 1000; }
}
```

---

## 5. Information Hiding and Modularity

> "Modularity: the important software engineering principle of decomposing a system into modules with clear dependencies."

> "A class should clearly define the services it provides (public methods) and hide internal details (attributes and some methods)."

Three types of object interaction:
- **Giving information** (returning a value)
- **Asking for information** (query)
- **Requesting action** (command)

One object (the **client**) calls methods on another (the **server**). While running, every object may act as both.

---

## 6. Association and Dependency (lecture22)

**Association**: direct reference between classes, often long-term.

```java
class Professor {
    private List<Student> students;   // professor holds reference to students
}
```

**Dependency**: temporary use of another class, often method-based and short-term.

```java
class EmailService {
    public void sendNotification(User user) {
        String email = user.getEmail();   // uses User only in this method
        // EmailService does NOT store user as a field
    }
}
```

Key difference: does the class **store** a reference to the other class? If yes → Association. If only used in one method → Dependency.

---

## 7. Object Interaction Diagrams (lecture15)

Three types of diagrams to show object interaction:

**Message-passing diagram**: shows which objects send messages to which — focus is on communication paths and direction.

**Sequence diagram**: shows interactions in time order (vertical = time, horizontal arrows = messages).

```
Student ->> CourseService : selectCourse(courseID)
CourseService ->> Database : queryCourse(courseID)
Database -->> CourseService : courseList
CourseService -->> Student : result
```

**Communication diagram**: shows object interaction structure with numbered messages.
