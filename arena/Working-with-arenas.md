# Getting a reference to the game's arena
```java
// Getting a reference to the ArenaComponent from the game.
var arenaComponent = game.getComponentManager().getComponent<ArenaComponent>(ArenaComponent.class);

// The ArenaComponent has a method for retrieving its contained Arena.
var arena = arenaComponent.getArena();
```

# Adding locations to the arena
Adding locations will require you to know two pieces of information;
* a name for the location, which can be whatever you like;
* and a `Location` in the Minecraft world.
Using this information you can take either approach to adding a location to the arena:
```java
// Simply passing the information directly.
// Note: locationInWorld is a Location instance from the Bukkit library.
arena.setLocation(locationName, locationInWorld);
```
```java
// Or creating the ArenaLocation yourself, and passing that along.
// Note: locationInWorld is a Location instance from the Bukkit library.
var arenaLocation = new ArenaLocation(locationName, locationInWorld);
arena.setLocation(arenaLocation);
```
If a location with the specified name already exists in the arena, the existing location will be overwritten with the newly specified location.
```java
var fooLocation = new org.Bukkit.Location(world, 1.0, 1.0, 1.0);

// The "example" location is now at the coordinates 1.0, 1.0, 1.0
arena.setLocation("example" fooLocation);

var barLocation = new org.Bukkit.Location(world, 2.0, 2.0, 2.0);

// The "example" location is now updated to be at the coordinates 2.0, 2.0, 2.0
arena.setLocation("example", barLocation);
```

# Retrieving locations from the arena
```java
// Specific locations can be retrieved using their location name.
// In this case we are retrieving the location by the name "lobby".
var arenaLocation = arena.getLocation("lobby");
```
```java
// You can also retrieve a set of all the contained locations.
var allLocations = arena.getAllLocations();
```

# Removing locations from the arena
```java
// Locations can be removed via their name.
// In this example we are deleting the location by the name "lobby".
arena.removeLocation("lobby");
```