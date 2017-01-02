
As stated before, this library is based on events and *event-drive programming*. The following events are available in `networking.utils.NetworkEvent`:

| Event | Server | Client |
| ----- | -------------------- | -------------------- |
| INIT_SUCCESS | Server successfully binded to the given ip and port. | Client connected to the server successfully. |
| INIT_FAILURE | Server could not bind the given ip and port. | Client could not connect to the server. |
| CONNECTED | New client connected. | Client connected to the server (after INIT_SUCCESS). |
| DISCONNECTED | Client disconnected (due to an error or voluntarily). | Disconnected from the server (due to an error), which means that the socket is closed (asynchronously). May be fired after `CLOSED` event. |
| CLOSED | Session closed (called on `session.stop()` or `Network.destroySession(session)`). | Disconnected from the server (voluntarily) by closing the session (called on `session.stop()` or `Network.destroySession(session)`). |
| MESSAGE_RECEIVED | Message recieved from a client. | Message recieved from the server. |
| MESSAGE_SENT | Message sent to a client. | Message sent to the server. |
| MESSAGE_SENT_FAILED | An error occurred while sending a message to a specific client. | An error occurred while sending a message to the server. |
| MESSAGE_BROADCAST | Send message to all clients. | - |
| MESSAGE_BROADCAST_FAILED | Something went wrong while sending a broadcast message. | - |
| SERVER_FULL | A client tried to connect to the server, which is full. | The client tried to connect to a full server. |
