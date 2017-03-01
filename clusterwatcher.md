## Description

`clusterwatcher` continually monitors the state of containers within a VCC, either using a polling or change event notification method.

Usually, the polling method is the most efficient as for large cluster sizes a constant stream of change notifications can be generated, causing the cluster to never settle.

When containers are added or removed from the VCC, the _cluster hooks_ will be executed in order to perform any contextual (re-)configuration required.

## writeHosts()

## runHook()

## runClusterHooks()

## watchCluster()