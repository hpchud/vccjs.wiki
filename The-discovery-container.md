The discovery container is an image built from the [hpchud/vcc-discovery](https://github.com/hpchud/vcc-discovery) repository.

It is basically just an [etcd](https://github.com/coreos/etcd) server. This provides a key-value store where each container that is part of a VCC can share state with other containers also part of the same VCC.

The discovery service is specified using the `--storage-host` and `--storage-port` parameters when launching a container.

> At the moment, only support for an etcd discovery service is implemented. Use the `hpchud/vcc-discovery` image.

## Key/value pairs created in the discovery service

### `/cluster`

When launching a VCC container, a _cluster name_ must be specified. This is used as a simple mechanism to namespace the different VCCs that may be sharing the same discovery service.

A directory is created in the key-value store under `/cluster`, with this name.

### `/cluster/*/hosts`

Each container will register it's IP address under the `/cluster/*/hosts` directory, with the key being the hostname and the value being the IP of the container.

### `/cluster/*/services`

Each container providing a _cluster service_ will register it once it is ready under the `/cluster/*/services` directory, with the key being the name of the _cluster service_, and the value being the hostname of the container providing the service.

## High availability discovery

The `hpchud/vcc-discovery` deploys a single instance of the discovery service. For now, if you need high availability, you must set up an etcd cluster on your own.

Don't worry, this is easy! See the documentation for [Running etcd under Docker](https://coreos.com/etcd/docs/latest/v2/docker_guide.html).