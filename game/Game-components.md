Game components are smaller elements of a larger game.
They can be used to isolate specific systems or features that are part of a game into their own unit.

## The goal of game components
Game components aim to improve developer experience in areas such as development speed, managing complexity, and maintainability.
It does so by allowing games to be split up into separate 'components'.
Components allow the developer to work on parts of a game without ever having to touch the central game class itself.
This way features can be developed in almost full isolation from other systems, only having to interact with other systems when there is a real need to do so.

## How game components are designed
Because they are intended to be smaller parts of a larger game, game components are designed to mimic the setup of the `Game` class.
Various methods that are defined in the `Game` class, are also present in the `GameComponent` class.
These methods that are copied from `Game` are also executed during `Game`'s respective methods.

Methods such as `start()` and `end()` are implemented in `GameComponent` with an empty body.
```java
public class GameComponent {

    // Called via the Game's start method.
    public void start() {
        // Can be overridden if needed.
    }

    // Called via the Game's end method.
    public void end() {
        // Can be overridden if needed.
    }
}
```
This allows game components to override these methods if the component needs to do something in such a method.
Logic belonging to the component's domain can therefore be implemented at the desired point in the game's cycle without having to deal with the noise of other domains.
```java
public class ExampleGame extends Game {

    // Overriding the game's start and end methods is not actuall possible.
    // This is just a hypothetical to show how code could get messy if it is not split up.
    @Override
    public void start() {
        for (var player : playerManager.getAllPLayers()) {
            // Set player roles...

            // Teleport player...
        }

        enemySpawner.startSpawning();

        // And so on...
    }
}
```
All these different topics would all be collected into the same place.
The central game class now has to manage all these things that could function on their own perfectly fine.
That's where game components come in.

By splitting these different systems up into their own components, systems can be contained within their own unit, without having to share a room with unrelated logic.
```java
public class RoleComponent extends GameComponent {

    @Override
    public void start() {
        for (var player : playerManager.getAllPlayers()) {
            // Set player roles...
        }
    }
}
```
```java
public class LocationComponent extends GameComponent {

    @Override
    public void start() {
        for (var player : playerManager.getAllPlayers()) {
            // Teleport player...
        }
    }
}
```
```java
public class EnemyComponent extends GameComponent {

    @Override
    public void start() {
        // Start spawning enemies...
    }
}
```
And so on...