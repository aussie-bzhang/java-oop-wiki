# Exercises — OOP Assignment Design

This folder documents the structure and recurring patterns of OOP assignments used in the course.  
Specific student work is not reproduced here. This is a design reference for assignment creation and rubric alignment.

---

## Assignment 2 — OOP Project (Core Assignment)

**Purpose**: Demonstrate mastery of the full OOP design cycle.  
**Typical weight**: 30–40% of course grade.

### Minimum Required OOP Elements

Every Assignment 2 submission must include:

| Element | Requirement | Marker check |
|---|---|---|
| Abstract class | At least 1, with at least 1 abstract method | `abstract class` keyword present |
| Interface | At least 1, implemented by ≥ 2 classes | `interface` + `implements` |
| Inheritance | At least 2-level hierarchy | `extends` with meaningful IS-A |
| Polymorphism | Base type used in collections or method params | `List<AbstractType>` |
| Custom exceptions | At least 2, thrown AND caught | `throw` + `catch` in flow |
| Input validation | All user inputs validated | `if` + throw or loop |
| Package structure | At least model/, exception/, ui/ | Directory layout |
| Documentation | UML diagram + running screenshot | In written report |

### Project Themes Used Across Years

| Year | Group | Theme | Key Classes |
|---|---|---|---|
| 2022 | All | Geometric shapes + calculator | Shape (abstract), Circle, Rectangle, Hexagon |
| 2023 | 1 | Game character system | Character, Weapon, Skill, Equipment, Task |
| 2023 | 2 | E-commerce platform | Product, User, Cart, Order, Payment |
| 2023 | 3 | Social network platform | User, Post, Comment, Message, Like |
| 2024/25 | 1 | Library management system | Book, User, BorrowRecord, Library |
| 2024/25 | 2 | Task management system | Task, User, TaskManager |

---

## Assignment 1 — Numerical Methods (Pre-OOP)

**Note**: Not in scope for this OOP wiki.  
Topics covered: Newton-Raphson iteration, Gaussian elimination.  
These appear in Weeks 1–4 and test pre-OOP programming fundamentals.

---

## Rubric Reference (2025 version)

```
Code Quality and Comments      30%
  - Naming conventions (packages, classes, methods, variables)
  - Package structure (model / exception / service / ui)
  - Comment density and quality (class-level, method-level)
  - Code readability

Program Correctness and Robustness  40%
  - All required features implemented and working
  - Input validation covers edge cases
  - Custom exceptions thrown and caught appropriately
  - Program does not crash on unexpected input

OOP Design                     20%
  - Abstract class correctly used
  - Interface correctly used (not just defined)
  - Inheritance hierarchy makes semantic sense (IS-A)
  - Polymorphism demonstrated in practice

Written Report                 20%
  - UML class diagram (required)
  - System description and design rationale
  - Running screenshots or console output
  - Reflection / problems encountered
```

---

## Common Assignment Topics Over Time

The following design patterns appear repeatedly across assignment themes. Students who master these patterns can adapt to any theme:

### Pattern 1: User + Admin Hierarchy
```
User (abstract)
├── Reader / BasicUser
└── Administrator
```

### Pattern 2: Item with Borrowable Behaviour
```
Item (abstract) implements Borrowable
├── FictionBook / WorkTask / Product
└── Textbook / UrgentTask / DigitalProduct
```

### Pattern 3: Manager / Service Class
```
Library / TaskManager / ShoppingCart
├── Manages a List<Item>
├── Manages a List<User>
└── Operations: add, remove, search, borrow/return
```

### Pattern 4: Custom Exception Set
```
[Domain]NotFoundException           extends Exception
[User]AlreadyExistsException        extends Exception
Invalid[Field]Exception             extends RuntimeException
Max[Limit]ExceededException         extends Exception
```
