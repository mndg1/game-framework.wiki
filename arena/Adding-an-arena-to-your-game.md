The framework provides an `ArenaComponent` of which you can add an instance to your game if you want to make use of the arena functionality.
Start of by creating an `ArenaComponent` instance. 
```java
// This creates a new ArenaComponent with a new Arena instance.
var arenaComponent = new ArenaComponent();
```
```java
// Alternatively you can pass an isntance of an Arena to the component.
// This will make the component work with the specified Arena instance.
var existingArena = new Arena();
var arenaCompoennt = new ArenaComponent(existingArena);
```
The component can then be added to your game's component manager.
```java
game.getComponentManager().addComponent(arenaComponent);
```

## Required locations
Your game's implementation may require locations with a certain name to be added to the `Arena`.
If, for example, your game teleports players to a location named 'lobby' when they are eliminated, you want to be sure that this location exists in the `Arena`.
You can define 'required locations' using the `ArenaComponent(Collection<String>)` and `ArenaComponent(Collection<String>, Arena)` constructors.
```java
// Adding required locations to the arena component.
var requiredLocations = List.of("lobby", "blue_spawn", "red_spawn");
var arenaComponent = new ArenaComponent(requiredLocations);
```
```java
// Adding required locations to the arena component as well as an existing arena instance.
var requiredLocations = List.of("lobby", "blue_spawn", "red_spawn");
var existingArena = new Arena();
var arenaComponent = new ArenaComponent(requiredLocations, existingArena);
```
The `ArenaComponent` has a [start condition](https://github.com/mndg1/game-framework/wiki/State-change-conditions) which ensures that an `ArenaLocation` exists for each of the required location names.