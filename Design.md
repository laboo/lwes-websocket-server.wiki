# High Level

The server sits in between two other open source projects, the [lwes-java](https://github.com/lwes/lwes-java) for listening on the network for the LWES events and [Java-WebSocket](https://github.com/TooTallNate/Java-WebSocket) for standing up a WebSocket server.

# Details

The design of the server optimizes performance by:

* Creating only one listener per channel, regardless of number of clients requesting events on that channel.
* Processing events on a per client configuration (not per client) basis. So if multiple instances of the same client specify the same configuration, each event is only processed once for the entire set of clients.

The client configurations are stored in an immutable map. As each client comes and goes the map get copied, updated, and (atomically) swapped in as the new map.

