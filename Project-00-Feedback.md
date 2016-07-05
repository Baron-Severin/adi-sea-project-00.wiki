First of all, nice work creating multiple commits for your project. It's easy to look at your commit history and see how you approached this project. Plus, it's good that you were able to save your project at different stable points along the way so you could revert back to a specific point in time if you ever ran into trouble.

Good use of comments throughout your code.

# .setUpReferences call in while loop?
I'm not immediately should why you include a call to setUpReferences in a while loop here. It seems to me that inventory is set once and it should never need to be set again.

```
while (true) {
  applicationRunner.setUpReferences(inventoryManager, gameLogic);
  applicationRunner.collectInput(gameLogic, inventoryManager);
}

private void setUpReferences(InventoryManager inventoryManager, GameLogic gameLogic) {
  inventory = inventoryManager.inventory;
  gameLogic.inventoryManager = inventoryManager;
}
```

# .startsWith()

There's a useful String method called `startsWith` that makes this logic much easier:

```
// instead of this:
if (userInput.length() >= 3 && userInput.substring(0, 3).equals("add")) {
  ...
}

// you can write this
if (userInput.startsWith("add")) {
  ...
}
```

# isDeleteValid

Excellent job creating a method to check if a delete index is valid. You can beef up the stability of your program a bit more by calling this method inside your `deleteAtIndex` method to ensure it REALLY never deletes anything at an invalid index. It's a good habit!

Notice that I've changed the function to return a boolean true/false so your program can detect if something was actually deleted too.

```
private boolean deleteAtIndex (int index) {
  if (isDeleteValid(index)) {
    return false;
  }

  Object[] keys = inventory.keySet().toArray();
  inventory.remove(keys[index-1]);
  printThis(keys[index-1] + " removed from inventory");

  return true;
}
```

# ConsoleLogger
Excellent use of another class to abstract away this method!

# Pokemon
Excellent use of defining a Pokemon class. One nitpick I have there is you use a bunch of double-spaced code. Get ridda those extra lines!!

Consider adding a `toString` method to this object so you can print it easily! The `toString` is a method of every object in Java and any class can redefine it to make it return a useful String. Check out this example. (I've taken certain liberties with the constructor and properties of your Pokemon class)

```
public String toString() {
  String result;
  result += this.name;
  result += "(" + this.hp + "/" + this.maxHP + ")";
  return result;
}

Pokemon snorlax = new Pokemon("Snorlax", 320);
System.out.println(snorlax); // returns "Snorlax (320/320)"
```

# Serializable
Excellent use of serializable! Way to go above and beyond what the assignment asked.

# Overall
Excellent work on this Sev! Your work here shows good coding practices: constant commits, good variable names, comments, splitting complex portions of the program into different functions and classes.

You earn a 3.0/3.0 on this assignment.