# GUI Basics — Student Pitfalls

---

## Pitfall 1: setVisible(true) Called Before Components Are Added

```java
frame.setVisible(true);       // Wrong — shown before content added
frame.add(panel);             // panel may not appear
```

**Fix**: always call `setVisible(true)` last, after all components are added and layout is done.

---

## Pitfall 2: Forgetting EXIT_ON_CLOSE

```java
JFrame frame = new JFrame("App");
// Missing: frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
```

Without this, clicking the X button hides the window but the Java process keeps running.

---

## Pitfall 3: Building GUI Outside Event Dispatch Thread

Swing is not thread-safe. GUI construction must happen on the EDT:
```java
// Wrong:
public static void main(String[] args) {
    new MyFrame().setVisible(true);
}

// Correct:
public static void main(String[] args) {
    SwingUtilities.invokeLater(() -> new MyFrame().setVisible(true));
}
```

---

## Pitfall 4: JLabel Background Not Showing

```java
JLabel label = new JLabel("Hello");
label.setBackground(Color.YELLOW);
// Background still not visible!
```

**Fix**: JLabel is transparent by default. You must call `label.setOpaque(true)` first.

---

## Pitfall 5: Using null Layout (Absolute Positioning)

```java
frame.setLayout(null);
button.setBounds(50, 100, 100, 30);  // hardcoded pixel position
```

This breaks when the window is resized or run on a different screen resolution. Use a proper layout manager instead.

---

## Pitfall 6: frame.pack() vs frame.setSize()

- `frame.pack()` — sizes the frame to fit its contents (preferred)
- `frame.setSize(w, h)` — fixed size regardless of contents

Use `pack()` when you want the window sized to its components. Use `setSize()` when you need a specific fixed size.
