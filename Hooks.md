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