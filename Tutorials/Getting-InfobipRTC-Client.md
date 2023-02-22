The [`InfobipRTC`](./InfobipRTC) client is an interface which allows you to connect to the Infobip platform, make calls to other users and receive calls.
It is the starting point of using the SDK. 
This is why we expose a static interface method which you can use to create and access
an instance of the InfobipRTC client. You can use it as follows:

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
```
