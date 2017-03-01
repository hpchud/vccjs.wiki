## Description

`clusterwatcher` continually monitors the state of containers within a VCC, either using a polling or change event notification method.

Usually, the polling method is the most efficient as for large cluster sizes a constant stream of change notifications can be generated, causing the cluster to never settle.

When containers are added or removed from the VCC, the _cluster hooks_ will be executed in order to perform any contextual (re-)configuration required.

## writeHosts()

Create a `/etc/hosts.vcc` file in the same format as `/etc/hosts` based on the discovered containers within the VCC.

## runHook()

A utility function to run a _service hook_ with basic error handling and output logging.

## runClusterHooks()

Dispatch calls to runHook in parallel for each hook that we need to run, return once all hooks are finished.

## watchCluster()

The main loop to poll the discovery key-value store.

The default poll interval is `5000ms`, and the cluster must not change for `10000ms` to be considered settled. 

When the cluster is settled, `runClusterHooks` will be called.

Once the hooks are complete, a timeout will be dispatched to call `watchCluster` at the next poll interval.

> The change notification method is not included in the `v1.0` release.