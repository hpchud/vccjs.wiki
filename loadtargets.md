<a name="module_loadtargets"></a>

## loadtargets
Load targets init8js module.


* [loadtargets](#module_loadtargets)
    * [.servicePath](#module_loadtargets.servicePath) : <code>String</code>
    * [.LoadTargets(service, config, targets, f_register_services)](#module_loadtargets.LoadTargets) ⇒ <code>Promise</code>

<a name="module_loadtargets.servicePath"></a>

### loadtargets.servicePath : <code>String</code>
The path to search for the services-*.yml file

**Kind**: static property of <code>[loadtargets](#module_loadtargets)</code>  
<a name="module_loadtargets.LoadTargets"></a>

### loadtargets.LoadTargets(service, config, targets, f_register_services) ⇒ <code>Promise</code>
Load the targets from the services-*.yml file into the service manager

**Kind**: static method of <code>[loadtargets](#module_loadtargets)</code>  

| Param | Type | Description |
| --- | --- | --- |
| service | <code>Object</code> | The service object (provided by service manager) |
| config | <code>Object</code> | The configuration object (provided by service manager) |
| targets | <code>Object</code> | The targets object (provided by service manager) |
| f_register_services | <code>function</code> | The function exposed by the service manager to register targets |

