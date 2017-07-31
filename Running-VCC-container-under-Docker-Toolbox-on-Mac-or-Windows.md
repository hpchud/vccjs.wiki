It's actually a bit of a faff because on platforms other than Linux, it's really 
hard to bridge a container directly to the host's network interface - this is 
because the containers are running inside a VM, and the hypervisor 
is doing NAT to forward ports between the real host and the VM hosting the containers.

This is true for both the new Docker for [Mac|Windows] versions and the older
Docker Toolbox, but we will use Docker Toolbox because it is based on VirtualBox
and it is easy to change the settings of the VM (and it is the same across the
different platforms).

Basically, to work around the problem, we will add another network interface to 
the VM that is bridged to the network we want to use for cluster communication.

It is suggested to have a dedicated network card to use for the cluster
communication. For example, you could have your WiFi connection to the internet
and use the wired connections to a small switch just for the cluster.

If you only have 1 network interface it will still work, and we will just borrow
the network and create our own private subnet on it.

> The only problem with this is that the cluster network will share a broadcast
> domain with whatever other network you are connected to. This is probably fine
> for the lab, but for a production deployment it means anyone with access to
> one network will be able to spoof their way onto the other, which is usually
> a bad thing. Check with your friendly network admin.

# Install Docker Toolbox

Make sure you have started it once and check Docker is running.

```
docker ps
```

# Change the VM settings

Now stop the VM so that we can change it's configuration

```
docker-machine stop default
```

