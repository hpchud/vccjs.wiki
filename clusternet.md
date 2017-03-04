<a name="ClusterNet"></a>

## ClusterNet
**Kind**: global class  

* [ClusterNet](#ClusterNet)
    * [new ClusterNet(config)](#new_ClusterNet_new)
    * [.getInterfaces()](#ClusterNet+getInterfaces)
    * [.filterInterface(interface)](#ClusterNet+filterInterface) ⇒ <code>Boolean</code>
    * [.parseInterfacesList()](#ClusterNet+parseInterfacesList) ⇒ <code>Array</code>
    * [.hasSavedAddress()](#ClusterNet+hasSavedAddress) ⇒ <code>String</code> &#124; <code>Boolean</code>
    * [.hasWeaveInterface()](#ClusterNet+hasWeaveInterface) ⇒ <code>String</code> &#124; <code>Boolean</code>
    * [.hasActiveInterface()](#ClusterNet+hasActiveInterface) ⇒ <code>String</code> &#124; <code>Boolean</code>
    * [.hasAvailableInterface()](#ClusterNet+hasAvailableInterface) ⇒ <code>String</code> &#124; <code>Boolean</code>
    * [.getAddress()](#ClusterNet+getAddress) ⇒ <code>String</code> &#124; <code>Boolean</code>
    * [.writeConfig(address)](#ClusterNet+writeConfig) ⇒ <code>Promise</code>
    * [.main()](#ClusterNet+main)

<a name="new_ClusterNet_new"></a>

### new ClusterNet(config)
Represents a VCC container's network configuration


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | A configuration object (usually loaded from vccutil.GetConfig) |

<a name="ClusterNet+getInterfaces"></a>

### clusterNet.getInterfaces()
Get a list of network interfaces, and the active interface if available.

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
<a name="ClusterNet+filterInterface"></a>

### clusterNet.filterInterface(interface) ⇒ <code>Boolean</code>
See if we should filter an interface or not

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  

| Param | Type | Description |
| --- | --- | --- |
| interface | <code>Object</code> | An interface object |

<a name="ClusterNet+parseInterfacesList"></a>

### clusterNet.parseInterfacesList() ⇒ <code>Array</code>
Parse the list of interfaces

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
**Returns**: <code>Array</code> - [names to ips, ips to names]  
<a name="ClusterNet+hasSavedAddress"></a>

### clusterNet.hasSavedAddress() ⇒ <code>String</code> &#124; <code>Boolean</code>
See if we have a saved IP address

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
**Returns**: <code>String</code> &#124; <code>Boolean</code> - the IP address, or false if not  
<a name="ClusterNet+hasWeaveInterface"></a>

### clusterNet.hasWeaveInterface() ⇒ <code>String</code> &#124; <code>Boolean</code>
See if we have an IP address on a Weave interface

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
**Returns**: <code>String</code> &#124; <code>Boolean</code> - the IP address, or false if not  
<a name="ClusterNet+hasActiveInterface"></a>

### clusterNet.hasActiveInterface() ⇒ <code>String</code> &#124; <code>Boolean</code>
See if there is an active network interface on the system

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
**Returns**: <code>String</code> &#124; <code>Boolean</code> - the IP address, or false if not  
<a name="ClusterNet+hasAvailableInterface"></a>

### clusterNet.hasAvailableInterface() ⇒ <code>String</code> &#124; <code>Boolean</code>
See if there is any network interface on the system

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
**Returns**: <code>String</code> &#124; <code>Boolean</code> - the IP address, or false if not  
<a name="ClusterNet+getAddress"></a>

### clusterNet.getAddress() ⇒ <code>String</code> &#124; <code>Boolean</code>
Call each has* function in the best order to determine IP address

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
**Returns**: <code>String</code> &#124; <code>Boolean</code> - the IP address, or false if not  
<a name="ClusterNet+writeConfig"></a>

### clusterNet.writeConfig(address) ⇒ <code>Promise</code>
Write a new version of the system config file (loaded by subsequent modules)

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>String</code> | The determined IP address |

<a name="ClusterNet+main"></a>

### clusterNet.main()
The main function to call if we are loaded as a daemon

**Kind**: instance method of <code>[ClusterNet](#ClusterNet)</code>  
