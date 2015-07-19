## Lifecyle
### Connect

Connecting is just the normal WebSocket connection protocol. By default, the server listens on TCP port 8887.

### Send Config

After the connection is established, the server expects to receive one, and only one, message, which contains a JSON object called the config.  See the config details below.

### Read Data

After the config is accepted, all the client does is receive data, which will be sent based on the ```batchSize``` and ```maxSecs``` config values. The response object is also described below.

## Config Details

The config must be a valid JSON object, and must conform to the specification in the table below. Once a valid config is accepted by the server on a connection, it cannot be change. Any further configs sent will be ignored.

|key|type|required|default|semantics|
|---|----|--------|-------|---------|
|ip|string|true||Multicast UDP IP adddress to listen on for LWES events.|
|port|int|true||TCP port to listen on for LWES events.|
|batchSize|int|false|100|The number of LWES events to send in each response.|
|maxSecs|int|false|60|Max number of seconds to wait before sending a response.|
|requests|JSON object|true||LWES event names and attributes to return.|
|filters|JSON object|false|[]|Filters which each event must match.|

#### Request Object








