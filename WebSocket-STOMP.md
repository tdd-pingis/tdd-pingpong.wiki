WIP
With WebSocket and STOMP we can send and receive messages throughout the application. Currently we use it to send TMC test results from a Spring controller to a javascript function that is running in a user's browser as they wait in the feedback view.  
In `WebSocketSecurityConfig.java` we set `"/topic"` as the root address for all WebSocket messaging. All messages are sent and received at addresses like `"/topic/results"`. We also set `"/websocket"` as an endpoint to which STOMP (Simple Text-Oriented Messaging Protocol) clients can connect to. These clients can send and receive messages, but we can also do so from anywhere inside the application as follows:
```
@Autowired
private SimpMessagingTemplate template;

public void exampleMethod() {
    this.template.convertAndSend("/topic/results", submission);
}
```
In `results.js` `connectStomp` contains all the revelant functions. We first register the STOMP client at `"/websocket"`and then connect to it. On success, we subscribe to `"/topic/results"` and we set a function, `showResults`, to be called whenever a message is received.