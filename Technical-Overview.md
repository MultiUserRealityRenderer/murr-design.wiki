This is a brief overview of what the current overall plans are, currently. This is only for the first draft, too! Lots of features we want eventually, like, say, scripting, won't be implemented yet.

# Components
## Server
The server, also referred to as the backend, or the game server. This process interacts with the database, implements most logic, and communicates over WebSockets. Currently trying writing in Rust.

## Portals
Separate processes that offer services over protocols other than the native WebSocket protocol. This includes both cases like the Telnet portal, which (usually) runs on the server and offers a Telnet, MU*-style, interface to be used with typical MU* clients, opening a new WebSocket connection with the server for each connection to it; and the "web" portal, which will likely be a in-browser-only app (due to browsers natively supporting WebSockets) that directly communicates with the server, without a "portal"/"proxy" process running somewhere. Likely will use TypeScript for web client, no framework picked; no language picked for telnet portal.

# WS API
This is still under consideration. Some highlights, though:
* Will mainly use JSON blobs, for ease of use and compatibility.
* Parsing of user input will be portal-side, with needed state sent to the portal by the server.
* Protocol will either be totally asynchronous, with no actual "responses" except by convention, or a very simple style, which still allows either side to send things at any time.

# User Interaction
The main form of user interaction will likely stay similar to MU* stuff, text based, including a separate command for `say` - because it's better than having the possibility of accidentally sending a command to the whole room. There's still going to be a room structure, exits with arbitrary names from each room, etc (probably an environment tree separate from the "physical structure", too, at this point). Web clients, though, for example, will be able to show a list of exits, offer directional navigation, etc.

TODO: Write more here.