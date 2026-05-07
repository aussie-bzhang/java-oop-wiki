---
title: Common Student Mistakes
tags: [mistakes, marking, rubric]
layer: rule
source: marking records across multiple academic years
---

# Common Student Mistakes — From Marking Records

Synthesised from assignment marking records across multiple academic years (international class Java programming course). Patterns represent recurring errors; no individual student or year is identified.

---

## Top Issues by Frequency and Impact

| # | Error Pattern | Grade Impact | First observed | Still recurring |
|---|---|---|---|---|
| 1 | Insufficient code comments | −2 to −10 pts | Yes | Yes |
| 2 | Filename does not match class name | −2 to −15 pts | Yes | Less now |
| 3 | Program cannot compile (syntax errors, duplicate `main`) | 0 pts for task | Yes | Occasionally |
| 4 | IS-A vs HAS-A confusion (wrong hierarchy design) | −5 to −15 pts | Yes | Less now |
| 5 | All code in one `.java` file — no package structure | −5 to −10 pts | No | **Still common** |
| 6 | Abstract class/interface not used (replaced with regular class) | −5 to −15 pts | No | **Still common** |
| 7 | Interface declared but not used polymorphically | −5 pts | No | **Still common** |
| 8 | Exception class defined but never thrown or caught | −5 to −15 pts | No | **Still common** |
| 9 | Input validation missing — crashes on bad input | −5 to −10 pts | No | **Still common** |
| 10 | String constants instead of `enum` for status/priority | −3 to −5 pts | No | **Still common** |

---

## Category 1 — Insufficient Comments

**Evidence from marking records**: "comment太少" (−2 to −5); "代码没有任何comment" (−5 to −10); "代码缺少必要的注释"

**Expectation**:
- Class-level comment: what the class does
- Method-level comment: purpose, parameters, return value
- Inline comments for non-obvious logic

```java
/**
 * Represents a library book with borrowing state management.
 * Supports fiction and non-fiction subclasses.
 */
public abstract class Book {

    /**
     * Returns whether the book is currently available for borrowing.
     * @return true if not borrowed, false otherwise
     */
    public abstract boolean isAvailable();
}
```

---

## Category 2 — Filename/Classname Mismatch

**Evidence**: "文件名与类名不一致" — appeared frequently in early years, now less common.

**Rule**: `public class Foo` **must** be in a file named `Foo.java`. Case-sensitive.

---

## Category 3 — Program Cannot Compile

**Evidence from marking records**: "语法错误 不能编译"; "程序有语法错误（main出现在两处...）"

Common causes:
- Multiple `public` classes in one file
- Duplicate `main` methods (put two questions into one file)
- Unmatched braces from copy-paste

**Prevention**: always compile and run before submitting: `javac *.java && java Main`

---

## Category 4 — IS-A vs HAS-A Confusion

**Evidence from marking records**: "不应将水池定义为立方体" (Pool should not be a Cube); "不应将StatisticsCalculator定义为static"

The Pool/Cube error appeared directly in marking: a student modelled a swimming pool as a subclass of Cube. A Pool HAS dimensions; it IS NOT a Cube.

```java
// WRONG — seen in student work
class Pool extends Cube { }

// CORRECT
class Pool {
    private double length, width, depth;
    public double calculateVolume() { return length * width * depth; }
    /** 1 cubic metre = 1000 litres (as required by assignment) */
    public double calculateCapacityLitres() { return calculateVolume() * 1000; }
}
```

**Test**: "Is a [child] truly a type of [parent]?" If not → use composition.

---

## Category 5 — All Code in One File / No Package Structure

**Evidence from 2025 marking**: "代码集中于单文件 — 所有类集中在一个 .java 文件（模型、UI、异常）"；"包结构命名不规范（拼写错误如 libar, task-manageer）"

**Expected minimum structure for an OOP project**:

```
src/
  com/yourname/projectname/
    model/          Book.java, User.java, BorrowRecord.java
    exception/      BookNotAvailableException.java
    service/        Library.java, BorrowService.java
    ui/             Main.java
```

Top-scoring submissions in 2025 used: `exception/`, `interfacePkg/`, `model/`, `service/`, `Main.java`.

---

## Category 6 — Abstract Class/Interface Required but Not Used

**Evidence from marking records**: "没有按作业要求直接利用抽象类"; "代码没有明确的抽象类和接口的定义和使用"; "未使用接口或抽象类，所有逻辑放在实体类中"

When the assignment requires `abstract class` — markers look for the keyword. Replacing with a regular class loses the marks even if the rest of the code works.

**Common fix pattern** (3-layer design seen in top submissions):
```
User (abstract class)
├── Reader extends User
└── Administrator extends User

Book (abstract class) implements Borrowable
├── FictionBook extends Book
└── Textbook extends Book
```

---

## Category 7 — Interface Declared but Not Used Polymorphically

**Evidence**: "接口定义但未有效调用 — 定义了接口但没有在主逻辑中通过接口调用"; "应使用接口而非类名进行变量声明"

```java
// WRONG — loses polymorphism
FictionBook book = new FictionBook("1984");

// CORRECT — polymorphic via interface
Borrowable item = new FictionBook("1984");

// CORRECT — polymorphic via abstract class
Book book = new FictionBook("1984");

// CORRECT — in service/collection
List<Book> library = new ArrayList<>();  // not List<FictionBook>
```

Markers check: is the interface reference type actually used in method signatures and collections?

---

## Category 8 — Custom Exceptions Defined but Not Used

**Evidence**: "缺少对输入的验证和异常处理的逻辑"; "虽定义异常类但仅抛未捕"; "异常处理缺失或形式化"

Three-step rule — for EACH custom exception:
1. **Define** the class (extends Exception or RuntimeException)
2. **Throw** it when the condition occurs (`throw new BookNotAvailableException(...)`)
3. **Catch** it in the UI/controller layer and give user feedback

```java
// Step 2 — in service layer
public void borrowBook(String isbn) throws BookNotAvailableException {
    if (!book.isAvailable()) {
        throw new BookNotAvailableException("Book '" + isbn + "' is not available.");
    }
    book.setBorrowed(true);
}

// Step 3 — in UI layer
try {
    library.borrowBook(isbn);
    System.out.println("Borrowed successfully.");
} catch (BookNotAvailableException e) {
    System.out.println("Error: " + e.getMessage());
}
```

---

## Category 9 — Input Validation Missing

**Evidence**: "对用户名、密码、日期等无格式校验"; "代码中缺乏对用户输入的验证和错误处理"

All user input should be validated before use. Common failing cases:
- Empty username/password accepted during registration
- `nextInt()` crashes when user types text
- Negative values accepted for quantities that must be positive

```java
public void setName(String name) {
    if (name == null || name.isBlank()) {
        throw new InvalidInputException("Name cannot be empty.");
    }
    this.name = name;
}
```

---

## Category 10 — String Constants Instead of Enum

**Evidence from 2025**: "过度依赖字符串 — 状态与优先级使用字符串而非枚举"

```java
// WRONG — error-prone, no IDE help
private String status = "IN_PROGRESS";
if (status.equals("COMPLETED")) { ... }

// CORRECT — compile-time safe
public enum TaskStatus { PENDING, IN_PROGRESS, COMPLETED, CANCELLED }
private TaskStatus status = TaskStatus.IN_PROGRESS;
if (status == TaskStatus.COMPLETED) { ... }
```

---

## Positive Patterns From Top Submissions

Observed in highest-scoring work (2023–2025):

- **Package naming**: `com.studentname.projectname.model` — self-documenting
- **Custom exceptions with meaning**: `MembershipExistsException`, `ItemUnavailableException` — not generic
- **Interface trio**: `Borrowable`, `Searchable`, `Manageable` — small, focused interfaces
- **Service layer separation**: `Library` (data) + `BorrowService` (operations) + `Main` (UI)
- **PlantUML for class diagrams**: text-based, version-controllable
- **`@Override` annotation**: always used when overriding
- **Defensive setter validation**: validates before assigning
