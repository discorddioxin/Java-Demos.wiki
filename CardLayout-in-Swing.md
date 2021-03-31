# Contents

> * Code Demos
> * [Documentation](#documentation)
> * [Swapping Content](#swapping-components)
> * Beware of JFrame

___

# Documentation

* [[Oracle] CardLayout JavaDoc](https://docs.oracle.com/en/java/javase/15/docs/api/java.desktop/java/awt/CardLayout.html)
* [[Oracle] How to Use CardLayout](https://docs.oracle.com/javase/tutorial/uiswing/layout/card.html)

___

# Swapping Components

### Create a "deck" panel

```java
JPanel deck = new JPanel();
```

### Create the components to be swapped between, known as "cards"

```java
JButton buttonOne = new JButton("Click 1"); // first card
JButton buttonTwo = new JButton("Click 2"); // second card
JPanel panel = new JPanel(); // third card
```

### Add cards to the deck

```java
deck.add(buttonOne, "first button");
deck.add(buttonTwo, "second button");
deck.add(panel, "panel");
```

### Add a CardLayout to the deck panel

```java
CardLayout layout = new CardLayout();
deck.setLayout(layout);
```

### Use the CardLayout to swap between cards

```java
layout.show(deck, "panel");
```