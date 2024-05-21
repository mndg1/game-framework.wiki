The `EventTimer` is a class which can be utilized to schedule code to execute at a given point during the game's lifetime.

# Adding an event timer to your game
You can use the timer functionality by adding a `TimerComponent` to your game's components.
```java
// Since the timer uses a BukkitRunnable to execute the events,
// You need to pass a reference to your plugin class.
var timerComponent = new TimerComponent(plugin);

game.getComponentManager().addComponent(timerComponent);
```
It is also possible to create a `TimerComponent` with an already existing `EventTimer`.
```java
var timerComponent = new TimerComponent(plugin, eventTimer);

game.getComponentManager().addComponent(timerComponent);
```

# Scheduling events
Once you have a reference to your game's `EventTimer`, you can schedule events.
To get a reference using the `TimerComponent`, you can use the component's `getEventTimer()` method
```java
var timer = timerComponent.getEventTimer();
```

## Schedule events that execute once
Code that should be executed as an event is passed to the timer as a `Runnable`.
This means you can use anonymous functions to create your event...
```java
// The timer uses the Duration type to calculate when the event should be executed.
var delay = Duration.ofSeconds(5);

timer.scheduleEvent(delay, () -> {
    // Write your scheduled code in here.
    doSomething();
    doSomethingElse();
});
```
...or, of course, by passing a method reference.
```java
timer.scheduleEvent(Duration.ofSeconds(5), ExampleClass::doSomething);
```
These events will be executed after the given duration.

## Scheduling recurring events
To make an event repeat itself you can pass another `Duration` argument to indicate the interval at which the event should execute.
```java
// The first time execution delay is still applicable.
// The event will first execute after five seconds of in game time have passed.
var delay = Duration.ofSeconds(5);

// After the event first executed, as specified by the 'delay' argument,
// it will repeat itself indefinetly at the given execution interval.
var executionInterval = Duration.ofSeconds(30);

timer.scheduleEvent(delay, ExampleClass::doSomething, executionInterval);
```
Events that have been scheduled using an interval, will reschedule themselves after executing using the specified interval as both the `delay` and `interval` arguments.
This means that after the initial delay has passed, the event will continue to execute at the specified interval.