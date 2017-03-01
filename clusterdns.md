## Description

`clusterdns` implements a simple DNS server backed using data from the discovery key-value service. It is also responsible for registering a container's hostname and IP with the discovery service.

It listens on port 53.

## registerName()

This function dispatches a timeout to register the container on the discovery service with a refresh TTL of 60s.

The hostname and IP is read from the `/etc/init.yml` file. 

## prependResolv()

Prepend `nameserver 127.0.0.1` to the system wide `/etc/resolv.conf`.

## completeQuery()

Send the response to the client.

## getFromCache()

> Not implemented.

Use a local cache to lookup this request.

## getFromKV()

Use the discovery key-value store to lookup this request.

## handleQuery()

Service a DNS query. Calls `getFrom*` functions in parallel, will use the first to reply to call `completeQuery`.

The possible lookup options are

- hostname as supplied by client
- hostname prepended with `vnode_`
- query string is a service name, not a hostname, in which case lookup the IP of the container providing the named service