**THESE ARE THE TECHNICAL DETAILS ON HOW CLAW WORKS!** It is expected that you have some web knowledge to understand.

___

**_ASSIGNMENT TRACKER (beta)_**

_Registration Workflow:_

This event occurs every time the Assignment Tracker page is visited in order to authorize the socket connection for pulling and editing user data.

\- Client side connects to server WebSocket through Socket.io.

\- Client sends the `INIT` payload to the server along with the email and hashed password of the user.

\- Server verifies credentials, and on success adds the Socket ID to a server-side list that verifies the connection for the tasks the associated account is allowed to commit.

\- Server sends a callback to the client verifying that initialization has succeeded. The connection is now verified to make data requests without reauthorization.

_Payload Workflow:_

This is how most of the commands work through Assignment Tracker which allows for real time collaboration.

Client to Server Request:

Client sends payload and relative parameters to server -> Server verifies connection authentication status -> Server carries out payload -> Server returns callback to client -> Client completes operation

_These docs are incomplete and will be finished at a later time._