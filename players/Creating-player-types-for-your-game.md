In your game you might need to tie certain bits of information to your players.
If we take a look at the Tag game example, we need to know the role of the player, as well as the vulnerability state.
To give all of the tag players this information, A [custom class](https://github.com/mndg1/game-framework/blob/main/examples/TagExample/src/main/java/me/kap/gfw/tagexample/player/TagPlayer.java) was made which extends from the base `GamePlayer` class.

# What is a GamePlayer?
The `GamePlayer` class is very simple class which means to serve as the base type of players within in the context of the framework.
On its own it only contains a field for Bukkit's `Player` type to access the related player's information that the Bukkit offers.

# Creating custom player types
If, like in the tag example, your player's need to contain more information or logic, you can extend the `GamePlayer` class.
```java
public class TagPlayer extends GamePlayer {
    // Tag players can be either a tagger or a runner, or have no role assigned yet.
    // The role tells us which role the player is.
    private Role role;

    // This field can be used to decide whether the player can be tagged or not.
    private boolean invulnerable;

    // The GamePlayer superclass has a constructor which takes a Player as an argument.
    public TagPlayer(Player bukkitPlayer) {
        super(bukkitPlayer);
    }

    // Getters and setters...
}
```
In [Player management](https://github.com/mndg1/game-framework/wiki/Player-management) you will learn how to use the `PlayerManager` to contain players for your game.
There is, however, one thing that you need to know already.
In order for the `PlayerManager` to create instances of your custom player type, you need to define how these players should be created.
This is done by defining a factory method, defined by the `PlayerFactory` interface.
```java
// This class implements a factory method to create instances of the TagPlayer type
public class TagPlayerFactory implements PlayerFactory<TagPlayer> {

    @Override
    public TagPlayer createPlayer(Player player) {
        var tagPlayer = new TagPlayer(player);

        // Using this factory method, we can set the desired state for new player instances.
        tagPlayer.setRole(Role.UNASSIGNED);
        tagPlayer.setInvulnerable(false);

        return tagPlayer;
    }
}
```
As shown in this example, the factory method is used to create custom player instances, and can be used to set the desired state for these new instances.