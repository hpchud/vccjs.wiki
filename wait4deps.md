## Description

`wait4deps` is responsible for

- reading the `dependencies.yml` file
- blocking the _service manager_ until any dependent _cluster services_ are ready
- executing the first run of the _hooks_ for any dependent _cluster services_

## readDependencies()

Read the `/etc/vcc/dependencies.yml` file and perform basic syntax checking.

## getServiceFromKV()

Get the status of a _cluster service_ from the discovery key-value service.

## waitForDependencies()

The blocking loop that waits for _cluster services_ to become ready. This is implemented as a promise/poll function, not a real blocking loop.

The default poll time is `2000ms`.

## runHook()

A utility function to run a _cluster hook_ with basic error handling and output logging.

The hostname of the container providing the related _cluster service_ will be supplied as the first argument to the hook script.

## runServiceHooks()

Dispatch calls to `runHook` in parallel for each hook that we need to run, return once all hooks are finished.