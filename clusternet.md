## Description

`clusternet.js` is responsible for updating the `/etc/init.yml` file with the current active IP address so that this information is available to subsequent services.

### filterInterface()

Filter out network interfaces such as `docker` and `dummy`.

### getAddress()

Get the active IP address. If the active IP address cannot be determined, check to see if a saved address is still valid. As a last resort, use the first available interface (sorted alphabetically).