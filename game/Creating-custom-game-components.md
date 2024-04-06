A game componenct can be created by creating a class which `extends` `GameComponent`.
```java
import me.kap.gfw.game.GameComponent;

public class ExampleComponent extends GameComponent {

}
```

## Hooking into the game's start and end methods
The `GameComponent` class defines the methods `start()` and `end()`.
When the `start()` or `end()` method of the associated game is called, the game will also attempt to call these methods for each of its registered components.
This means that you can implement any logic that needs to be executed when the component enters the respective state.
```java
public class ExampleComponent extends GameComponent {
    private final Logger logger;

    public ExampleComponent(Logger logger) {
        this.logger = logger;
    }

    @Override
    public void start() {
        logger.info("Entering start state!");
    }

    @Override
    public void end() {
        logger.info("Entering end state!")
    }
}
```