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

## `services-*.yml`