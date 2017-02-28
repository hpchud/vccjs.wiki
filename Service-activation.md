If you haven't already read through the [Architecture overview](https://github.com/hpchud/vccjs/wiki/Architecture-overview) and the [Fat Container](https://github.com/hpchud/vccjs/wiki/Fat-Container) pages, it is recommended to do so.

Containers built using the VCC framework use an _init_ daemon (also referred to as _service manager_) as their entrypoint. This is to facilitate the activation of services, in the correct dependency order, required to support a parallel application.

There are 2 types of services within a VCC:

### container local services

These services are started by the _service manager_ local to each container.

### cluster services

A cluster service is a service that is advertised to other containers within a VCC, provided by activation of one or more container local services.