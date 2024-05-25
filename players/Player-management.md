For your game to contain players, you can use the `PlayerManager` class.
This class is intended to be used as a container for `GamePlayer` instances, or its extended types.

# Adding a PlayerManager to your game
You can add a `PlayerManager<T>` to your game implementation, simply by adding it as a field in the game class.

You can either make the `PlayerManager` work with the default `GamePlayer`...
```java
public class ExampleGame extends Game {
    private PlayerManager<GamePlayer> playerManager;

    public ExampleGame() {
        // Creating an instance of the PlayerManager requires you to pass an instance of a PlayerFactory
        // so that the PlayerManager knows how to create instances of the player type.
        //
        // The framework already provides a factory for the default GamePlayer type.
        playerManager = new PlayerManager<>(new GamePlayerFactory());
    }

    // Code omitted.
}
```
...or with your custom player types.
```java
public class ExampleGame extends Game {
    private PlayerManager<ExamplePlayer> playerManager = new PlayerManager<>(new ExamplePlayerFactory());

    // Code omitted.
}
```
As you can see in the custom player type example, the `PlayerManager` is created using an instance of a factory class created for the `ExamplePlayer` type.
This is a required part of creating functional custom player types, as documented in [Creating player types for your game](https://github.com/mndg1/game-framework/wiki/Creating-player-types-for-your-game).

# Player add- and remove events
The `PlayerManager` allows you to add callback functions to the player add- and remove event.
This allows you to easily extend these events with additional logic.
In this example these events are simple logged.
```java
playerManager.addPlayerAddCallback(addedPlayer -> {
    var playerName = addedPlayer.getBukkitPlayer.getName();
    logger.info(playerName + " was added to the game.");
})

playerManager.addPlayerRemoveCallback(removedPlayer -> {
    var playerName = removedPlayer.getBukkitPlayer.getName();
    logger.info(playerName + " was removed from the game.");
})
```
While this example is stupidly simple, you can use these callbacks for many different things.