If you haven't already read through the [Architecture overview](https://github.com/hpchud/vccjs/wiki/Architecture-overview) and the [Fat Container](https://github.com/hpchud/vccjs/wiki/Fat-Container) pages, it is recommended to do so.

Containers built using the VCC framework use the [init8js](https://github.com/joshiggins/init8js) daemon (also referred to as _service manager_) as their entrypoint. This is to facilitate the activation of services, in the correct dependency order, required to support a parallel application. In general, a service is simply a daemon (long running background process) or a one shot script.

The VCC distinguishes between two different types of services:

### local services

These services are started by the _service manager_ local to each container. For each service, a _target_ is registered with the _service manager_ in order to start the service. A service may have one or more dependencies, whose targets must be met before this service may start.

### cluster services

Each container within a VCC is required to provide a _cluster service_. This may represent a role or task, and be fulfilled by activation of one or more _local services_. It can be advertised to other containers within the system, and other containers can include a dependency on an _advertised cluster service_ when launching it's own _local services_.

A single image may also contain definitions for more than one _cluster service_, but each container instance started from such an image can only fulfil a single _cluster service_ at a time.

## Typical flow

This example shows the init process of the [vcc-torque](https://github.com/hpchud/vcc-torque) container. It provides two _cluster services_ within the same image:

- `headnode` - this represents the "head node" of the cluster
- `workernode` - this represents the "worker node" of the cluster, and is dependent on a `headnode` container being available

![flow chart diagram showing boot process of a vcc](https://raw.githubusercontent.com/hpchud/vccjs/master/assets/init.png)

When launching a container for the `headnode` _cluster service_, there are no other _cluster service_ dependencies, so the `wait4deps` service does not block and returns immediately. It then proceeds to launch only the targets associated with the `headnode` _cluster service_.

Once these targets are ready, the `registerservice` _local service_ is responsible for advertising that the _cluster service_ for `headnode` is now ready.

At the same time, a second container launched for the `workernode` _cluster service_ will block on `wait4deps` until the first container has advertised that the `headnode` _cluster service_  is ready. It will then continue to launch the targets associated with the `workernode`.

In both instances, the `clusterwatcher` daemon monitors the state of the VCC once the initial configuration is complete, in order to re-evaluate the context - such as if the container providing the `headnode` _cluster service_ changes - and perform the appropriate configuration without having to destroy the entire system and start again.

This configuration is performed by the way of _hooks_. See the page on [Hooks](https://github.com/hpchud/vccjs/wiki/Hooks) to find out when they run and how to write them.

## Service configuration

See the page [Configuring service targets](https://github.com/hpchud/vccjs/wiki/Configuring-service-targets) to learn how to configure the services within a VCC.