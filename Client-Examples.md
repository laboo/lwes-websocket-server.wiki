#### 

|Object|Description|Notes|
|---|---|---|
| ```{ "batchSize": 1, "requests": {"",[]}}``` | Send all events, with all attributes, as they arrive.| <sup>[0](#reqkey)</sup> <sup>[1](#reqkey)</sup> <sup>[2](#reqvalue)</sup>  <sup>[3](#defmaxsecs)</sup>|
| ```{"requests": {"Ad",[count]}}``` | Send all Ad events, but include only the count attribute.|  <sup>[0](#reqkey)</sup> <sup>[3](#defmaxsecs)</sup> <sup>[4](#defbatch)</sup>|


<a name="reqkey">0</a>: 'ip' and 'port' are required but left out for brevity.<br/>
<a name="reqkey">1</a>: Empty string as a request key signifies all event names.<br/>
<a name="reqkey">2</a>: Empty array as a request value signifies all event attributes.<br/>
<a name="defmaxsecs">3</a>: ```maxSecs``` defaults to ```5```.<br/>
<a name="defbatch">4</a>: ```batchSize``` defaults to ```5```.<br/>
