Through game components, you can add condition to various state changes.
Before a game can advance to the next state, all components' state change conditions must be met.

## Adding state change conditions
The `GameComponent` class defines a `configure()` method which has a `GameComponentConfigurationBuilder` as a parameter.
Using this configuration builder, start and end conditions can be configured.
```java
public class ExampleComponent extends GameComponent {

    @Override
    public void configure(GameComponentConfigurationBuilder configuratioBuilder) {
        // Start conditions must be met before the game can start.
        configurationBuilder.addStartCondition(
            // The first argument is the condition.
            // The condition should return 'true' in order to pass.
            () -> playerManager.getAllPlayers().size() >= minimumPlayers,
            // Optionally you can also provide a message for when the condition is not met.
            // This message will be reflected in an exception which is thrown when the game fails to start.
            "There are not enough players to start the game.");

        // End conditions must be met before the game can end.
        configurationBuilder.addEndCondition(
            () -> bestPlayer.getName().Equals("TheKap27"));
            // When no error message is provided, the default error message will be "Unknown reason"
    }
}
```
It is also possible to use a `Supplier<String>` as an errorMessage. 
This allows you to compute the string value at the time of failure.
```java
public class ExampleComponent extends GameComponent {

    @Override
    public void configure(GameComponentConfigurationBuilder configurationBuilder) {
        configurationBuilder.addStartCondition(
            () -> playerManager.getAllPlayers().size() > minimumPlayers,
            () -> {
                var playerAmount = playerManager.getAllPlayers().size();
                return String.format("Only %d players joined the game out of %d required to start."
                    , playerAmount, minimumPlayers)
            }
        );
    }
}
```
The above example could output a message which looks like `Only 5 players joined the game out of 8 required to start.`

## Handling state change failure
The game's `start()` and `end()` methods may throw a `GameStateChangeException` when not all conditions are met.
By wrapping these methods in A `try-catch` block you can catch this exception.
The exception message contains the reasons for all of the failing conditions.
```java
try {
    game.end();
}
catch(GameStateChangeException stateChangeException) {
    logger.logInfo(stateChangeException.getMessage());
}
```