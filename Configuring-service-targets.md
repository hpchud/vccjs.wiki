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
- for each _cluster service_, the _local service_ targets that must be fulfilled in order to advertise it to other containers as being ready
- for each _cluster service_, a list of dependent _cluster services_ that the _service manager_ will wait for before starting it's own _local service_ targets.

## `services.yml`

## `services-*.yml`