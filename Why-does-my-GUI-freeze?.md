# Contents
> * [Why does my GUI freeze?](#why-does-my-gui-freeze)
> * [Diagnosing](#diagnosing)
> * [Solution](#solution)
> * [Workers](#workers)
> * [Code Demos](#code-demos)

___

# Why does my GUI freeze?

When an event happens, like a button click event, a long-running task may need to be performed
  - **Processing large data sets** - _large collections or databases_
  - **Performing operations that block** - _typically IO operations_
  - **IO operations** - _reading files or loading network data_

<ins>**If the long-running task is executed on the UI thread, your program may freeze.**</ins>

Event listener methods run on a UI Thread
  * [Event Dispatch Thread](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html) for Swing 
  * [FX Application Thread](https://docs.oracle.com/javafx/2/threads/jfxpub-threads.htm) for JavaFX 

Your events will be placed in a queue. _If you block up the queue, other events such as rendering will have to wait._

___

# Diagnosing

The following methods can determine if your code is ran on a UI thread

* **Swing:** [`SwingUtilities.isEventDispatchThread()`](https://docs.oracle.com/en/java/javase/16/docs/api/java.desktop/javax/swing/SwingUtilities.html#isEventDispatchThread())

  * returns `true` if on the Event Dispatch Thread (EDT)

```java
public void actionPerformed(ActionEvent e) {
    System.out.println(SwingUtilities.isEventDispatchThread()); // true
}
```

* **JavaFX:** [`Platform.isFxApplicationThread()`](https://openjfx.io/javadoc/16/javafx.graphics/javafx/application/Platform.html#isFxApplicationThread())

  * returns `true` if on FX Application Thread

```java
public void handle(ActionEvent event) {
    System.out.println(Platform.isFxApplicationThread()); // true
}
```

___

# Solution

### Introduce a new thread to handle the long-running task

_There are many ways to create threads. See [Thread Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/threads.html) and [High Level Concurrency Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/highlevel.html) (more specifically [Executors](https://docs.oracle.com/javase/tutorial/essential/concurrency/executors.html))_

```java
// could be Swing methods like actionPerformed
// could be JavaFX methods handle
// could be your own custom method - see Diagnosing to find out

public void yourMethod() {
    Thread thread = new Thread(() -> {
        // long-running task
    });

    thread.start();
}
```

### Make sure any UI-related code is posted back to the UI thread

If your long-running task updates the UI, make sure those updates are on the UI thread.

* Example Code

```java
public void yourMethod() {
    Thread thread = new Thread(() -> {
        for(long l = 0; l < Long.MAX_VALUE; l++)
            if(l % 31 == 0)
                // update UI to display value of l
    });

    thread.start();
}
```

* **Swing Solution**

```java
for(long l = 0; l < Long.MAX_VALUE; l++) {
    if(l % 31 == 0) {
        long displayValue = l; // variable must be effectively final
            
        SwingUtilities.invokeLater(() -> {
            // update UI to display value
        });
    }
}
```

~ `invokeLater` will put your code at the end of the queue

~ `invokeAndWait` will do the same, but will block the current thread until the queued code is executed

* **JavaFX Solution**

```java
for(long l = 0; l < Long.MAX_VALUE; l++) {
    if(l % 31 == 0) {
        long displayValue = l; // variable must be effectively final
            
        Platform.runLater(() -> {
            // update UI to display value
        });
    }
}
```

~ `runLater` will put your code at the end of the queue

~ There is no `runAndWait` - you must implement this yourself

### This still won't work for high-throughput logic!

Introducing a new thread helps, but a new problem arises: we are putting too many events into the EDT's queue

This will only work if you don't update the UI frequently

___

## Workers

If your long-running code updates the UI frequently, you should use a worker

### Swing: `SwingWorker`

```java
public void actionPerformed(ActionEvent e) {
    
    SwingWorker<Void, Long> worker = new SwingWorker() {

        protected Void doInBackground() {
            for(long l = 0; l < Long.MAX_VALUE; l++)
                if(l % 31 == 0)
                    publish(l);
            
            return null;
        }

        protected void process(List<Long> items) {
             Long latest = items.get(items.size() - 1);
             // display latest to text area
        }
    }

}
```

WARNING: If using primitives, autoboxing could cause performance overhead. Use the system which best suits your program's needs.

### JavaFX: `Worker`

* `Task`

<ins>**TODO**</ins>

* `Service`

<ins>**TODO**</ins>

___

# Code Demos

### Swing
> 
> * [swing/edt/**EventDispatchThreadBlockDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/swing/edt/EventDispatchThreadBlockDemo.java)
> * [swing/edt/**EventDispatchThreadDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/swing/edt/EventDispatchThreadBlockDemo.java)
> * [swing/worker/**SwingWorkerDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/swing/worker/SwingWorkerDemo.java)
>

### JavaFX
> 
> * [fx/appthread/**FXApplicationThreadBlockDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/fx/appthread/FXApplicationThreadBlockDemo.java)
> * [fx/appthread/**FXApplicationThreadDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/fx/appthread/FXApplicationThreadDemo.java)
> * [fx/worker/**TaskDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/fx/worker/TaskDemo.java)
> * <ins>**TODO**</ins> - Create & include code example for `ServiceDemo`