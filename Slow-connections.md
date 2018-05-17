If you have a slow connection you might need to increase the timeout values.

### On the server:  
In the `ConnectionSettings.xml` edit the node:

```XML
<!--Connection timeout in ms. If no heartbeats are received after this interval, the client is disconnected.-->
<ConnectionMsTimeout>30000</ConnectionMsTimeout>
```

And increase it to 60000 (60 seconds) for example

### On the client:

- Get yourself a **DEBUG** version from the [github release page](../releases/latest).
- Open KSP.
- In the KSP menu, Go to the LMP settings.
- In the **Advanced network fields** menu, increase the value or set it to infinite