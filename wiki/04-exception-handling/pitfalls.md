# Exception Handling — Student Pitfalls

---

## Pitfall 1: Define Exception, Never Use It (Most Common)

**What students do**:
```java
// Exception class correctly defined
public class UserAlreadyExistsException extends Exception { ... }

// But in the registration method:
public void register(String username) {
    if (users.containsKey(username)) {
        System.out.println("User exists!");  // should throw!
        return;
    }
}
```

**Why this loses marks**: The assignment specifically tests exception handling. Printing and returning is not the same as throwing.

**Fix**: Always follow the three-step rule — define, throw, catch:
```java
public void register(String username) throws UserAlreadyExistsException {
    if (users.containsKey(username)) {
        throw new UserAlreadyExistsException("User " + username + " already exists.");
    }
}

// In the UI layer:
try {
    system.register(username);
} catch (UserAlreadyExistsException e) {
    System.out.println("Registration failed: " + e.getMessage());
}
```

---

## Pitfall 2: Empty Catch Block

```java
try {
    int n = Integer.parseInt(input);
} catch (NumberFormatException e) {
    // nothing here — silent failure
}
```

**Problem**: Program continues silently with wrong state.  
**Fix**: Always provide user feedback or re-throw:
```java
catch (NumberFormatException e) {
    System.out.println("Please enter a valid number.");
}
```

---

## Pitfall 3: Catching `Exception` Too Broadly

```java
try {
    // 10 lines of code
} catch (Exception e) {
    System.out.println("Error.");  // no useful info
}
```

**Fix**: Catch the most specific exception type you can; provide meaningful messages.

---

## Pitfall 4: Catching Then Ignoring the Cause

```java
catch (BookNotAvailableException e) {
    System.out.println("Cannot borrow.");  // message from e never shown
}
```

**Fix**: Include `e.getMessage()` in the output to show the exception's message to the user.

---

## Pitfall 5: `finally` Block Misuse

```java
finally {
    return result;  // Bad! Suppresses exceptions
}
```

`return` in `finally` swallows any exception from the `try` block. Use `finally` only for cleanup (close, release resources).

---

## Pitfall 6: Catching Before Handling Flow

A common student pattern that loses input validation:
```java
Scanner sc = new Scanner(System.in);
int choice = sc.nextInt();  // crashes if user types "abc"
```

**Fix**: Use `sc.nextLine()` and parse manually, or check `sc.hasNextInt()` first:
```java
if (sc.hasNextInt()) {
    int choice = sc.nextInt();
} else {
    System.out.println("Invalid input.");
    sc.next(); // consume the bad token
}
```
