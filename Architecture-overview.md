This diagram shows the high level model that is implemented in the VCC.

![architecture overview diagram](https://raw.githubusercontent.com/hpchud/vccjs/master/assets/arch.png)

_Joshua Higgins, Violeta Holmes, Colin Venters; Autonomous Discovery and Management in Virtual Container Clusters. Comput J 2017; 60 (2): 240-252. doi: 10.1093/comjnl/bxw102_

The service to be encapsulated is represented as containers that represent **a unit of scale**.

The example we will refer to, a batch scheduling cluster, is scaled by adding or subtracting _worker nodes_. In this model, the first container is the _head node_ and subsequent containers become _worker nodes_.

Optionally, a _Software Defined Network_ can be established to define the boundary of the parallel system. This can be used to do cool stuff like spanning a single logical cluster across multiple physical resources. In the diagram we show [Weave Net](https://github.com/weaveworks/weave) which works well to establish virtual networks to connect between different container runtimes and even real networks.

One of the main design considerations of the VCC is to include the discovery and contextual configuration _within the system of containers itself_, rather than rely on an external service such as Kubernetes, Docker Swarm, etc, to provide this. This promotes a high level of portability for environments created using VCC between different kinds of host systems.

That's not to say that the VCC containers themselves cannot be orchestrated by another service... in fact, this is encouraged and is one of the powerful aspects of the design - only a minimal amount of information is required to deploy the containers (just resource requirements).

The [Fat Container](https://github.com/hpchud/vccjs/wiki/Fat-Container) page covers in detail the services that facilitate this within the VCC framework.