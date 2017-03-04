<a name="Wait4Deps"></a>

## Wait4Deps
**Kind**: global class  

* [Wait4Deps](#Wait4Deps)
    * [new Wait4Deps(config)](#new_Wait4Deps_new)
    * [.readDependencies()](#Wait4Deps+readDependencies) ⇒ <code>Promise</code>
    * [.getServiceFromKV(service)](#Wait4Deps+getServiceFromKV) ⇒ <code>Promise</code>
    * [.waitForDependencies()](#Wait4Deps+waitForDependencies) ⇒ <code>Promise</code>
    * [.runHook(service, host)](#Wait4Deps+runHook) ⇒ <code>Promise</code>
    * [.runServiceHooks()](#Wait4Deps+runServiceHooks) ⇒ <code>Promise</code>
    * [.writeConfig(address)](#Wait4Deps+writeConfig) ⇒ <code>Promise</code>
    * [.main()](#Wait4Deps+main)

<a name="new_Wait4Deps_new"></a>

### new Wait4Deps(config)
Wait for cluster service dependencies


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | A configuration object (usually loaded from vccutil.GetConfig) |

<a name="Wait4Deps+readDependencies"></a>

### wait4Deps.readDependencies() ⇒ <code>Promise</code>
Read the dependencies.yml file and process cluster service dependencies and local service providers

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  
<a name="Wait4Deps+getServiceFromKV"></a>

### wait4Deps.getServiceFromKV(service) ⇒ <code>Promise</code>
Get a cluster service provider from the discovery KV store

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  

| Param | Type | Description |
| --- | --- | --- |
| service | <code>String</code> | cluster service name |

<a name="Wait4Deps+waitForDependencies"></a>

### wait4Deps.waitForDependencies() ⇒ <code>Promise</code>
Wait for the providers of dependent cluster services to become ready

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  
<a name="Wait4Deps+runHook"></a>

### wait4Deps.runHook(service, host) ⇒ <code>Promise</code>
Utility function to run a service hook with error handling and output logging

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  

| Param | Type | Description |
| --- | --- | --- |
| service | <code>String</code> | cluster service name |
| host | <code>String</code> | hostname of the provider for this cluster service |

<a name="Wait4Deps+runServiceHooks"></a>

### wait4Deps.runServiceHooks() ⇒ <code>Promise</code>
Dispatch calls to runHook() in parallel, resolve once all hooks are finished

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  
<a name="Wait4Deps+writeConfig"></a>

### wait4Deps.writeConfig(address) ⇒ <code>Promise</code>
Write a new version of the system config file (loaded by subsequent modules)

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>String</code> | The determined IP address |

<a name="Wait4Deps+main"></a>

### wait4Deps.main()
The main function to call if we are loaded as a daemon

**Kind**: instance method of <code>[Wait4Deps](#Wait4Deps)</code>  
