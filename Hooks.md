_Hooks_ are shell scripts that are executed in order to deal with certain events that happen during the lifetime of a VCC deployment.

> Gotcha!
> Hooks are executed by _clusterwatcher_ by specifying the path to the file as the first argument to /bin/sh.
> Make sure that the file is really an `sh` script if you are writing your own hooks.

There are two different types of hooks:

## service hooks

_Service hooks_ are executed in each container when the provider of a [_cluster service_](https://github.com/hpchud/vccjs/wiki/Service-activation) changes.

When the hook is executed, the first argument to the script contains the name of the container providing the related _cluster service_.

For example, in [vcc-torque](https://github.com/hpchud/vcc-torque) each `workernode` container depends on a `headnode` _cluster service_. A _service hook_ for the `headnode` service includes the directive

```
echo $1 > /var/spool/torque/server_name
```

to set the server name for the Torque/PBS mom client (from [hooks/headnode.sh](https://github.com/hpchud/vcc-torque/blob/master/hooks/headnode.sh))

**A _service hook_ is executed whenever the provider of a _cluster service_ changes**

## cluster hooks

A VCC can be comprised of one or more linked containers, running either on the same or different host machines.

**_Cluster hooks_ are executed whenever containers are added or removed from a running VCC.**

These can be used to configure services that need to know about the layout of the containers, such as job managers or schedulers. In the [vcc-torque](https://github.com/hpchud/vcc-torque), there is a _cluster hook_ to regenerate the Torque/PBS server's list of nodes when worker node containers are added or removed ([hooks/pbsnodes.sh](https://github.com/hpchud/vcc-torque/blob/master/hooks/pbsnodes.sh)).