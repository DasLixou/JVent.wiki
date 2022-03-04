## Calling an Event
Calling an Event is very easy and can be done with only one line of code.

```java
JVent.getHandler(ExampleEvent.class).call(new ExampleEvent("This is my String to the Listeners"));
// or simpler:
JVent.call(new ExampleEvent("This is my String to the Listeners"));
```

## Calling an Event with a result
But when the listeners change the result _(here as a example the string)_, you can just get the result of the call:

```java
ExampleEvent result = JVent.getHandler(ExampleEvent.class).call(new ExampleEvent("This is my String to the Listeners"));
// or simpler:
ExampleEvent result = JVent.call(new ExampleEvent("This is my String to the Listeners"));
```