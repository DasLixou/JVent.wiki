A Listener is just a Wrapper around a Consumer that provides utils for event managing.

## Creating a Listener
For creating a Listener, just `import cc.lixou.jvent.Listener;` and create a new Instance with the **Event Class** and the **Consumer** _(can be lambda)_.

Example:
```java
Listener listener = new Listener(ExampleEvent.class, exampleEvent -> {
    // Here you can do everything possible with your ExampleEvent
});
```

## Subscribing a Listener
Now you just need to subscribe the listener.

```java
listener.subscribe();
```

This will subscribe the Listener to the event with the Default Priority of `EventPriority.NORMAL` _(= 3)_

When setting a custom order in which the listener should get called, just pass the Priority in the subscribe function.
```java
// Provided Priorities:
listener.subscribe(EventPriority.HIGHEST);
// Custom Enum:
listener.subscribe(MyPriority.COOL);
// or with Integers:
listener.subscribe(2);
```
**NOTE:** The Listener Priorities starts at 0 (first) and then goes up to maximum of Integer. So `0` will get called before `2`.
This also applies to enums _(first enum element goes first)_.

## Unsubscribing an Listener
When unsubscribing a Listener, just call
```java
listener.unsubscribe();
```

## Autosubscribtion
When you are annoied of subscribing every listener per hand, then there is a simple solution: **Autosubscribtion**
```java
Listener listener = // You can also remove the part with the Variable Declaration
    new Listener(ExampleEvent.class, exampleEvent -> {
        // do your stuff here
    }, true) // When true, it will subscribe automaticly, so you can also pass a comparison in there.
```

Example for Autosubscribtion with custom Event Priorities:
```java
new Listener(ExampleEvent.class, exampleEvent -> {}, true, EventPriority.LOW);
// or
new Listener(ExampleEvent.class, exampleEvent -> {}, true, 4);
```