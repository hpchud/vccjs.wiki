<a name="ClusterWatcher"></a>

## ClusterWatcher
**Kind**: global class  

* [ClusterWatcher](#ClusterWatcher)
    * [new ClusterWatcher(config)](#new_ClusterWatcher_new)
    * [.writeHosts(hosts)](#ClusterWatcher+writeHosts) ⇒ <code>Promise</code>
    * [.runHook(script)](#ClusterWatcher+runHook) ⇒ <code>Promise</code>
    * [.runClusterHooks()](#ClusterWatcher+runClusterHooks) ⇒ <code>Promise</code>
    * [.watchCluster()](#ClusterWatcher+watchCluster)

<a name="new_ClusterWatcher_new"></a>

### new ClusterWatcher(config)
The ClusterWatcher


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | A configuration object (usually loaded from vccutil.GetConfig) |

<a name="ClusterWatcher+writeHosts"></a>

### clusterWatcher.writeHosts(hosts) ⇒ <code>Promise</code>
Write the list of hosts to /etc/hosts.vcc in the same format as /etc/hosts

**Kind**: instance method of <code>[ClusterWatcher](#ClusterWatcher)</code>  

| Param | Type | Description |
| --- | --- | --- |
| hosts | <code>Object</code> | An object consisting of host/IP key/value pairs |

<a name="ClusterWatcher+runHook"></a>

### clusterWatcher.runHook(script) ⇒ <code>Promise</code>
Utility function to run a cluster hook with error handling and output logging

**Kind**: instance method of <code>[ClusterWatcher](#ClusterWatcher)</code>  

| Param | Type | Description |
| --- | --- | --- |
| script | <code>String</code> | The path to the shell script to run |

<a name="ClusterWatcher+runClusterHooks"></a>

### clusterWatcher.runClusterHooks() ⇒ <code>Promise</code>
Dispatch calls to runHook() in parallel, resolve once all hooks are finished

**Kind**: instance method of <code>[ClusterWatcher](#ClusterWatcher)</code>  
<a name="ClusterWatcher+watchCluster"></a>

### clusterWatcher.watchCluster()
The main loop to watch the discovery KV store for changes

**Kind**: instance method of <code>[ClusterWatcher](#ClusterWatcher)</code>  
