### The Code 

Full client code for [JavaScript](../blob/master/src/main/js/client.js) and [Java](../blob/master/src/main/java/com/github/laboo/lwes/client/WSClient.java).

### The Configuration

|Object|Description|Notes|
|---|---|---|
| ```{ "batchSize": 1, "requests": {"",[]}}``` | Send all events, with all attributes, as they arrive.| <sup>[0](#channel)</sup> <sup>[1](#reqkey)</sup> <sup>[2](#reqvalue)</sup>  <sup>[3](#defmaxsecs)</sup>|
| ```{ "batchSize": 10, "maxSecs": 30, "requests": {"",[]}}``` | Send all events, with all attributes, in batches of 10, or after 30 seconds expires since the last batch if there are less than 10.| <sup>[0](#channel)</sup> <sup>[1](#reqkey)</sup> <sup>[2](#reqvalue)</sup>|
| ```{"requests": {"Ad":["count"]}}``` | Send all Ad events, but include only the count attribute.|  <sup>[0](#channel)</sup> <sup>[3](#defmaxsecs)</sup> <sup>[4](#defbatch)</sup>|
| ```{"requests": {"Ad":["count"],"Search":["term","lat","lon"]}}``` | Send all Ad events, but include only the count attribute, and all Search events, but only include term, lat and lon attributes|  <sup>[0](#channel)</sup> <sup>[3](#defmaxsecs)</sup> <sup>[4](#defbatch)</sup>|
| ```{"requests": {"Ad":["count"],"":[]}}``` | Send all Ad events, but include only the count attribute, and all attributes for all other events.|  <sup>[0](#channel)</sup> <sup>[3](#defmaxsecs)</sup> <sup>[4](#defbatch)</sup>|
| ```{"requests": {"Ad":["count"]} "filters": [{"name":".*", "attribute":"sessionid", "value":"123"}]}``` | Send all Ad events with sessionid 1234, but include only the count attribute.|  <sup>[0](#channel)</sup> <sup>[3](#defmaxsecs)</sup> <sup>[4](#defbatch)</sup>|

<a name="channel">0</a>: multicast ```ip``` and ```port``` are required but left out for brevity.<br/>
<a name="reqkey">1</a>: Empty string as a request key signifies all event names.<br/>
<a name="reqvalue">2</a>: Empty array as a request value signifies all event attributes.<br/>
<a name="defmaxsecs">3</a>: ```maxSecs``` defaults to ```60```.<br/>
<a name="defbatch">4</a>: ```batchSize``` defaults to ```100```.<br/>