**If you want to run VCC containers on a single machine, just install the latest version of Docker for your platform.**

If you need to run multi-host VCC environments, or set up a cluster using VCC on Mac or Windows, then continue reading!


***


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

In this example we will use the `hpchud/vcc-torque` container image, which is a Torque/PBS cluster.

# Install Docker Toolbox

Check your installation of Docker Toolbox by running the Docker Quick Start Terminal.

```
docker ps
```

# Change the VM settings

Create a new VM for this node.

```
docker-machine create node1
```

Each node should have a VM with a different name. Do not use the `default` VM that is created by the Quick Start tool.

Now stop the VM so that we can change it's configuration

```
docker-machine stop node1
```

Find VirtualBox in your Applications folder (or Start Menu) and open the settings for the new VM.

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

# Start the VM

Back in the console, start the VM again and check Docker is still working.

```
docker-machine start node1
```
```
eval $(docker-machine env node1)
```
```
docker ps
```

# Set the IP address for the VM

Once the VM has started up, we can set an IP address for the bridged adapter. First, we must decide on an IP addressing scheme.

I will use `192.168.0.xxx` where `xxx` starts at `10` and increments for each new cluster node. The netmask will be `255.255.255.0` (or a `/24` prefix) because only the last octet will change.

If you are not sure which IP address range to use, this scheme will probably be okay for you too. Check what your current IP address is on your network. If it begins with `192.168.0` then you should use something different for the cluster subnet. Change the third octet to something other than `0` or `1`, for example you might use `192.168.125.xxx`.

> If you are not using your own private network, check with the network admin to make sure you choose IP addresses that will not clash with addresses already in use on the network.

Enter the VM's shell

```
docker-machine ssh node1
```
Create the script to set the IP address on boot up of the VM
```
echo "ip addr add 192.168.0.10/24 dev eth2" | sudo tee /var/lib/boot2docker/bootsync.sh
```
```
sudo chmod a+x /var/lib/boot2docker/bootsync.sh
```
Exit the VM's shell
```
exit
```
Restart the VM
```
docker-machine restart node1
```
Once the VM has restarted, check that the address is now set:
```
docker-machine ssh node1 ip addr show dev eth2
```

# Repeat for other nodes

Repeat the configuration so far for each node.

1. [Install Docker Toolbox](https://github.com/hpchud/vccjs/wiki/Running-VCC-container-under-Docker-Toolbox-on-Mac-or-Windows#install-docker-toolbox)
2. [Change the VM settings](https://github.com/hpchud/vccjs/wiki/Running-VCC-container-under-Docker-Toolbox-on-Mac-or-Windows#change-the-vm-settings)
3. [Start the VM](https://github.com/hpchud/vccjs/wiki/Running-VCC-container-under-Docker-Toolbox-on-Mac-or-Windows#start-the-vm)
4. [Set the IP address for the VM](https://github.com/hpchud/vccjs/wiki/Running-VCC-container-under-Docker-Toolbox-on-Mac-or-Windows#set-the-ip-address-for-the-vm) 

Remember to increment your IP address and VM name each time. Check connectivity between nodes using the `ping` command.

# Start the discovery service

The hardest part is now over. On your first node (or whichever node you wish to be the head node), start the discovery service.

We need to tell the discovery service which IP address to use.

```
docker run -d --net=host --name discovery hpchud/vcc-discovery \
    --listen-client-urls http://192.168.0.10:2379,http://192.168.0.10:4001 \
    --advertise-client-urls http://192.168.0.10:2379,http://192.168.0.10:4001
```
Substitute `192.168.0.10` with the correct IP for your environment.

You can check that the discovery service is running with the command

```
docker logs discovery
```

The final line in the log should read along the lines of `ready to serve client requests`.

# Start the head node container

Now we are ready to start the head node container. If we check the help for the image

```
docker run -it --rm hpchud/vcc-torque --help
```
you can see there is an option to manually set the advertised IP address.

Usually VCC will figure out which is the primary network to use, but in our VM we now have 3 interfaces and need to ensure that the correct one is selected every time.

So lets go ahead and use this option to start the head node:

```
docker run -d --net=host --name headnode --privileged hpchud/vcc-torque \
    --cluster=test \
    --storage-host=192.168.0.10 \
    --storage-port=2379 \
    --service=headnode \
    --force-address=192.168.0.10
````

# Enter the head node container

Enter the head node shell using the command
```
docker exec -it headnode /bin/bash
```
At this point, if we issue `pbsnodes` command it should report along the lines that `the node list is empty`. We are ready to start the workernode containers.

# Start worker node containers
On each of the other nodes, start the workernode containers.
The `storage-host` option should point back to the node running discovery. We also need to set the `force-address` option, inserting the IP address of the associated node each time.

For example:
```
docker run -d --net=host --name worker1 --privileged hpchud/vcc-torque \
    --cluster=test \
    --storage-host=192.168.0.10 \
    --storage-port=2379 \
    --service=workernode \
    --force-address=192.168.0.11
```

# Check worker nodes are registered on the head node

Back on the head node, keep checking the `pbsnodes` command to make sure that all your nodes appear as expected.

Keep in mind that with this method, it is not possible to run a worker node on the same machine as the head node.