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

Find VirtualBox in your Applications folder (or Start Menu) and open the settings for the `default` VM.

## Set the amount of memory to dedicate to the cluster node

Under `System > Motherboard` you can configure how much memory to give to this node.

## Set the number of CPU cores

Under `System > Processor` you can configure how many cores to give to this node.

### How much should I give?

The OS is pretty good at keeping track of things, so if this node will be dedicated to the cluster you can allocate all the resources you have got.

Some people suggest to leave 1 processor core for the host OS. It's up to you.

I like to configure 2GB of RAM per processor core.

## Add the bridged network interface

Under `Network > Adapter 3` tick the box to enable the Network Adapter.

Select `Attached to: Bridged Adapter`. In the `Name` dropdown, select the interface you will be using for cluster communication.

Under `Advanced`, set the model to `Intel PRO/1000 MT Desktop` to match the other adapters. Also don't forget to tick the `Cable Connected` tick box.
