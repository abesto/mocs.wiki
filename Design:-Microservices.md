It does _not_, strictly speaking, make sense to design a game like this
using microservices. I'm doing it anyway because I want a K8s playground.

```
                                         +----------------+
                                         |Dedicated client|
                                         +--------+-------+
                                                  |
     +-------------+  +---------------+  +--------+-------+
     |HTML frontend|  |Telnet frontend|  |SSH/SSL frontend|
     +-------------+  +---------------+  +----------------+
                   \         |         /
                     \       |       /
   +--+  +----+        +-----------+   +------+
   |DB|--|Auth|--------|Controller |---|Parser|
   +--+  +----+        +-----------+   +------+
                             |       /
+----------------+     +-----------+    +------------------+
|ECMA5 DSL engine|-----|Game engine|----|Lua/... DSL engine|
+----------------+     +-----------+    +------------------+
                             |
                       +-----------+
                       |Game world |
                       |persistence|
                       +-----------+
```

## Flow: login

* **player** connects to the **telnet frontend**
* The **telnet frontend** asks for a username and password (assume registration happened before)
* **player** supplies a username and password
* **telnet frontend** sends a message to **controller**: `POST /v1/login` with data `{"username": "abesto", "password": "correcthorsebatterystaple"}`
* **controller** calls **auth** to verify the credentials with an identical call.
* **auth** verifies the credentials using its own private database. If the credentials are not correct, it returns a `401`. In our case the credentials check out, so it returns a `200` with a session token: `{"session": "42"}`
* **controller** associates the session token with the user and frontend, and returns the session token to the frontend
* **telnet frontend** associates the session token with the TCP connection

## Flow: move north

* **player** logs in (see above)
* **player** sends `north` to the **telnet frontend**
* **telnet frontend** sends the message to the controller, along with the session token: `POST /v1/command` with data `{"command": "north", "session": "42"}`
* **controller** verifies the session exists. If it doesn't, it signals an error that the frontend propagates to the user as a request to log in again.
* **controller** calls **parser** to parse the message: `POST /v1/parse` with data `{"command": "north"}`
* **parser** parses the message, and returns the possible interpretations, a single one in this case: `[{"verb": "go", "args": ["north"]}]`
* **controller** calls the **game engine**: `POST /v1/action` with data `{"user": "abesto", "intention": [{"verb": "go", "args": ["north"]}]}`
* **game engine** ACKs the message with a `201`, and injects an appropriate event into its event loop.
* During that processing the **game engine** most likely need to run soft code. Behaviors (containers for soft code) are registered with some ID to the **DSL engines**, so the call is something like: `POST /v1/execute` with data `{"behavior": 21, "args": [...]}`. These calls are synchronous to provide transactional properties to behaviors.
* During the execution of the behavior the **DSL engine** will most likely come across commands that need to modify the game world. In these cases the **DSL engine** will call back into the **game engine** on APIs specially exposed for the DSL engines. These are essentially sync RPC calls. It might be best to expose game objects through a proper REST API: `POST /v1/entity/12/component/3/property/location` with data `{"value": ${id of entity representing location "north of white house"}}`.
* Some of that soft code will involve sending messages to the player. This can either be implemented by having the DSL engine call the **controller** directly, or through the **game engine**.
* At some point the **controller** receives a message saying it should send some text to the player: `POST /v1/message` with data `{"user": "abesto", "message": "You are now north of the white house."}`.
* The **controller** looks up all the (session,frontend) pairs currently associated with the user, and forwards the message to all of them: `POST /v1/message` with data `{"session": "42", "message": "You are now north of the white house."}`.
* The **Telnet frontend** looks up the TCP connection by the session token, and forwards the message: `You are now north of the white house.`

## Flow: define a verb

* The user logs in
* The user sends the command `create new verb "go :word:"`
* Like above, the message goes through the controller, parser, and finally ends up in the game engine
* The **game engine** calls the **parser** to tell it about the new verb: `POST /v1/verbs` with data `{"pattern": "go :word:"}`
* If the call succeeds, the **game engine** stores the new verb via the **game world persistence** layer so that when restarting the server, the defined verb patterns can be loaded (and passed to the **parser** on startup). Note that the defined verbs are part of the game world, since they're defined by players at runtime.