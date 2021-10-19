Here is a class that moves the mouse in infinity mode:

```java

import java.awt.*;
import java.security.SecureRandom;

public class Scratch {
    public static void main(String[] args) throws AWTException, InterruptedException {
        Robot robot;
        long everyMilliSeconds;
        int threadPriority;
        int x;
        int y;
        
        robot = new Robot();
        x = 400;
        y = 400;
        threadPriority = Thread.MAX_PRIORITY;
        everyMilliSeconds = 200000;
        
        if (threadPriority >= 1 && threadPriority <= 10)
        {
            Thread.currentThread().setPriority(threadPriority);
        }
        else
        {
            Thread.currentThread().setPriority(Thread.MIN_PRIORITY);
        }
        
        SecureRandom secureRandom = new SecureRandom();
        while (true)
        {
            robot.mouseMove(secureRandom.nextInt(x), secureRandom.nextInt(y));
            Thread.sleep(everyMilliSeconds);
        }
    }
}
```
As the class name betrays you can use this code as a scratch.