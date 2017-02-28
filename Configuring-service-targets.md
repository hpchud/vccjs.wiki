Configuring the service targets is the most important consideration when building an image using the VCC framework.

The targets define which services should run and when, the dependencies between _local services_ and the dependencies between _cluster services_. For a refresher on what kind of services exist within a VCC, see the [Service activation](https://github.com/hpchud/vccjs/wiki/Service-activation) page.

The ability to control service activation in this way is one of the key features that enables the VCC to support multi-process parallel applications, such as MPI.

There are three main files that hold this configuration in YAML format.

- `dependencies.yml`
- `services.yml`
- `services-*.yml`

Typically these files are placed in `/etc/vcc` within the container image.

## `dependencies.yml`

A `dependencies.yml` file needs to describe the following:

- which _cluster services_ can be provided by the container image
- for each _cluster service_, the _local service_ targets that must be fulfilled in order to advertise it to other containers as being ready (the `providers` list)
- for each _cluster service_, a list of dependent _cluster services_ that the _service manager_ will wait for before starting it's own _local service_ targets (the `depends` list)

An example file is shown below

```
---

headnode:
    providers:
        - pbs_server

workernode:
    depends:
        - headnode
```

Two _cluster services_ are configured, `headnode` and `workernode`. In order to provide the `headnode` _cluster service_ to another container, the `pbs_server` _local service_ target must be ready.

A container started for `workernode` will depend on the `headnode` _cluster service_, therefore, it will not start it's own _local services_ until the `pbs_server` service has been started in the container for `headnode.

> If a _cluster service_ definition in this file does not contain a `providers` list, it will not be advertised to other containers and cannot be used as a dependency for other _cluster services_.

## `services.yml`

This is the main configuration for _local service_ targets. It should contain common services that should be started regardless of the image's role or selected _cluster service_ (in the case of an image providing more than 1 _cluster service_).

At a minimum, it should contain the VCC daemons. A reference [`services.yml`](https://github.com/hpchud/vccjs/blob/master/services.yml) can be found in this repository.

## `services-*.yml`

Additional _local service_ configuration files can also be placed in `/etc/vcc` following the naming convention `services-*.yml`, where `*` is replaced with the name of a _cluster service_ defined in the `dependencies.yml`.

The appropriate service file will be processed based on which _cluster service_ the image is currently providing, and the targets contained within it processed **once any dependent _cluster services_ are ready**.

This allows a container to be created that supports more than 1 _cluster service_ within the same image, by starting different services depending on what is requested by the user.

This is where the main logic of setting up the environment in order to support the target application for a VCC should be performed. In the [vcc-torque](https://github.com/hpchud/vcc-torque) example referred to throughout this documentation, there are service files to set up the Torque/PBS server and client for a `headnode` and `workernode` _cluster service_ respectively.

## _Local service_ target definition format

The `services.yml` and `services-*.yml` files are YAML documents containing a series of _target blocks_. A _target block_ looks like

```
pbs_server:
    type: daemon
    exec: /usr/sbin/pbs_server -D
    restart_limit: -1
    requires: trqauthd
```

In this example, the service is the PBS server daemon. 

Possible `type`s are 

- daemon
- shell

A type of `daemon` will cause the service manager to write a pid file and log files to the appropriate locations, usually `/run` and `/var/log` respectively.

A type of `shell` should be used for one shot scripts. A log file will also be written to `/var/log`.

`restart_limit` instructs the service manager to attempt to restart the service the indicated number of times. A value of `-1` indicates that the service should always be restarted. This field is only valid for a `daemon` type.

Finally, and most importantly, the PBS server states that it requires the `trqauthd` service to be started before it can start. Only other _local services_ can be included on this line.

If a service block does not define any `requires` it will be triggered to start as soon as possible, usually soon after the _service manager_ has started.

### Multiple `requires`

Multiple `requires` can be specified as a comma separated list, _not in regular YML list syntax_.

### Including a shell script inline

A shell script may be included in the YAML service file itself using the following syntax

```
testscript:
    type: shell
    script : |
        echo this is a script
        # you can have multiple lines
        rm -rf /tmp/*
    requires: filesystem
```

## `clusterstart` and `clustertargets` virtual targets

The reference [`services.yml`](https://github.com/hpchud/vccjs/blob/master/services.yml) contains two targets that are not related directly to a service.

If you are using this `services.yml`, you must make sure these two targets are handled correctly.

### `clusterstart`

This target is provided by the `wait4deps` service, and is fulfilled once all _cluster service_ dependencies are ready.

In your customised `services-*.yml` files, any target that you want to delay starting until _cluster service_ dependencies are ready must depend on the `clusterstart` target.

### `clustertargets`

The `clusterwatcher` and `registertargets` services must be run once all the targets related to the _cluster service_ (in the `services-*.yml` file) are ready. Therefore, one of your targets must provide this virtual target.

```
myservice:
    type: daemon
    exec: /usr/sbin/myservice
    depends: clusterstart
    provides: clustertargets
```

For example, this _target block_ will wait for all dependent _cluster services_ to be ready, and provide the `clustertargets` target (once the `myservice` has started) to indicate that this container is now ready. The _service manager_ will proceed to launch `registertargets` to advertise the container's _cluster service_, if applicable.

Where multiple targets must be ready, one can create a "dummy" target which depends on the others as demonstrated in [vcc-torque/services-headnode.yml](https://github.com/hpchud/vcc-torque/blob/master/services-headnode.yml):

```
clustertargets:
    type: shell
    exec: "/bin/true"
    requires: pbs_server, sshd
```