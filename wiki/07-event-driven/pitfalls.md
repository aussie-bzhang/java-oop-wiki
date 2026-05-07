# Event-Driven Programming — Student Pitfalls

---

## Pitfall 1: Forgetting to Register the Listener

```java
JButton btn = new JButton("Submit");
MyListener listener = new MyListener();
// Missing: btn.addActionListener(listener);
```

The button exists and is visible, but clicking it does nothing. Always verify `addXxxListener()` is called.

---

## Pitfall 2: Long-Running Code Inside actionPerformed

```java
public void actionPerformed(ActionEvent e) {
    // This freezes the UI for 5 seconds!
    Thread.sleep(5000);
    loadData();
}
```

`actionPerformed` runs on the Event Dispatch Thread. Any long task blocks the entire GUI.  
**Fix**: Use a `SwingWorker` for background tasks:
```java
new SwingWorker<Void, Void>() {
    protected Void doInBackground() { loadData(); return null; }
    protected void done() { updateUI(); }
}.execute();
```

---

## Pitfall 3: Modifying GUI Components From a Non-EDT Thread

```java
new Thread(() -> {
    label.setText("Done!");  // Wrong — not on EDT
}).start();

// Fix:
new Thread(() -> {
    SwingUtilities.invokeLater(() -> label.setText("Done!"));
}).start();
```

---

## Pitfall 4: Anonymous Class Cannot Access Non-Final Local Variables

```java
public void setup() {
    int count = 0;
    btn.addActionListener(new ActionListener() {
        public void actionPerformed(ActionEvent e) {
            count++;  // Compile error! count must be effectively final
        }
    });
}
```

**Fix**: Use an instance field instead of a local variable.

---

## Pitfall 5: Implementing WindowListener Directly (Too Many Methods)

```java
// Wrong approach — must implement all 7 methods
class MyWindowListener implements WindowListener {
    public void windowOpened(WindowEvent e) {}
    public void windowClosing(WindowEvent e) { System.exit(0); }
    public void windowClosed(WindowEvent e) {}
    public void windowIconified(WindowEvent e) {}
    public void windowDeiconified(WindowEvent e) {}
    public void windowActivated(WindowEvent e) {}
    public void windowDeactivated(WindowEvent e) {}
}

// Better — use adapter, override only what you need
frame.addWindowListener(new WindowAdapter() {
    public void windowClosing(WindowEvent e) { System.exit(0); }
});
```

---

## Pitfall 6: Timer Not Stopped When Window Closes

```java
Timer timer = new Timer(100, e -> repaint());
timer.start();
// Window closes but timer keeps running — memory/resource leak
```

**Fix**: Stop the timer in a `windowClosing` listener or when the component is removed.
