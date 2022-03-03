An Event is a class which holds all Data that goes through all subscribed Listeners.

For creating an Event class, you just need to extend your class from `JVent` (from `import cc.lixou.jvent.JVent;`)

## Examples
### Simple Event Class:
```java
import cc.lixou.jvent.JVent;

public class ExampleEvent extends JVent {

    private String myString;

    public ExampleEvent(String myString) {
        this.myString = myString;
    }

    public String getMyString() { return myString; }
    public void setMyString(String s) { this.myString = s; }

}
```
### When using [Lombok](https://projectlombok.org/), it can get even more simplified:
```java
import cc.lixou.jvent.JVent;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.Setter;

@AllArgsConstructor
@Getter
@Setter
public class ExampleEvent extends JVent {

    private String myString;

}
```