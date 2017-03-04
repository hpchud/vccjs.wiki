<a name="ClusterDNS"></a>

## ClusterDNS
**Kind**: global class  

* [ClusterDNS](#ClusterDNS)
    * [new ClusterDNS(config)](#new_ClusterDNS_new)
    * [.registerName()](#ClusterDNS+registerName) ⇒ <code>Promise</code>
    * [.prependResolv()](#ClusterDNS+prependResolv) ⇒ <code>Promise</code>
    * [.completeQuery(raddress, qname, res)](#ClusterDNS+completeQuery)
    * [.getFromCache(qname)](#ClusterDNS+getFromCache) ⇒ <code>Promise</code>
    * [.getFromKV(type, qname)](#ClusterDNS+getFromKV) ⇒ <code>Promise</code>
    * [.handleQuery(req, res)](#ClusterDNS+handleQuery)
    * [.handleError(err)](#ClusterDNS+handleError)
    * [.listen(port)](#ClusterDNS+listen)

<a name="new_ClusterDNS_new"></a>

### new ClusterDNS(config)
The ClusterDNS server


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | A configuration object (usually loaded from vccutil.GetConfig) |

<a name="ClusterDNS+registerName"></a>

### clusterDNS.registerName() ⇒ <code>Promise</code>
Dispatch a timeout to register our hostname in the discovery KV store every 60s

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  
<a name="ClusterDNS+prependResolv"></a>

### clusterDNS.prependResolv() ⇒ <code>Promise</code>
Prepend nameserver 127.0.0.1 to the /etc/resolv.conf file

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  
<a name="ClusterDNS+completeQuery"></a>

### clusterDNS.completeQuery(raddress, qname, res)
Complete a DNS query

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  

| Param | Type | Description |
| --- | --- | --- |
| raddress | <code>String</code> | The address we looked up |
| qname | <code>String</code> | The name from the question |
| res | <code>Object</code> | The response object |

<a name="ClusterDNS+getFromCache"></a>

### clusterDNS.getFromCache(qname) ⇒ <code>Promise</code>
Lookup a record from the local cache - Not implemented

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  

| Param | Type | Description |
| --- | --- | --- |
| qname | <code>String</code> | The name from the question |

<a name="ClusterDNS+getFromKV"></a>

### clusterDNS.getFromKV(type, qname) ⇒ <code>Promise</code>
Lookup a record from the discovery KV store

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>String</code> | Either "host" or "service" indicating if the name to lookup is a hostname or service name |
| qname | <code>String</code> | The name from the question |

<a name="ClusterDNS+handleQuery"></a>

### clusterDNS.handleQuery(req, res)
Handle a query from the server

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The request object |
| res | <code>Object</code> | The response object |

<a name="ClusterDNS+handleError"></a>

### clusterDNS.handleError(err)
Handle an error binding the server

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>Object</code> | The error object |

<a name="ClusterDNS+listen"></a>

### clusterDNS.listen(port)
Start the server listening

**Kind**: instance method of <code>[ClusterDNS](#ClusterDNS)</code>  

| Param | Type | Description |
| --- | --- | --- |
| port | <code>Number</code> | The port to listen on |

