# High Level

The server sits in between two other open source projects, the [lwes-java](https://github.com/lwes/lwes-java) for listening on the network for the LWES events and [Java-WebSocket](https://github.com/TooTallNate/Java-WebSocket) for standing up a WebSocket server.

[[https://cloud.githubusercontent.com/assets/424063/8767400/85f00398-2e10-11e5-9564-a02c7bafd254.png|width=500px]]

# Details

The design of the server optimizes performance by:

* Creating only one listener per channel, regardless of number of clients requesting events on that channel.
* Processing events on a per client configuration (not per client) basis. So if multiple instances of the same client specify the same configuration, each event is only processed once for the entire set of clients.

The client configurations are stored in an immutable map. As each client comes and goes the map get copied, updated, and (atomically) swapped in as the new map.

# Walkthrough

There are two main things going on in the code. The first one is simple. Each incoming request from a WebSocket client specifies a channel (IP:port) to listen on for events. One and only one Listener is created for each channel, regardless of how many requests arrive wanting to listen on that channel. All the Listener does is pass every event it sees to Listener.handleEvent(). That's it. When the number of clients for a Listener drops to zero, the Listener is dropped. This is important because listening is CPU-intensive.

The other part of the code is the handling of the event. For each event passed to Listener.handleEvent(), the ConfigMap data structure is traversed in order to find all the clients listening for that type of event. To understand how that happens, we need step back and see how the ConfigMap gets built from incoming WebSocket client requests.

