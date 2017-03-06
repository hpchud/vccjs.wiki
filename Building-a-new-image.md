> If you want to base your container on CentOS, use our Docker image `hpchud/vcc-base-centos` and skip to step 3.

## 1. Install Node.js inside your container environment

VCC is written in Javascript and requires the Node.js runtime.

## 2. Clone the `vccjs` and `init8js` repositories

Clone both repositories and `npm install` the dependencies

## 3. Customise the `/etc/init.yml` file

An example [`init.yml`](https://github.com/hpchud/vccjs/blob/master/init.yml) is provided in this repository. It should contain details about the author of the image and the default _cluster service_ that this image will provide.

## 4. Copy the reference `services.yml` file

This file defines common targets that must be loaded for any _cluster service_. See [Configuring service targets](https://github.com/hpchud/vccjs/wiki/Configuring-service-targets).

## 5. Create the `dependencies.yml` file

This file defines the available _cluster services_, which _local services_ must be fulfilled to provide them, and any dependencies on _cluster services_ from other containers. See [Configuring service targets](https://github.com/hpchud/vccjs/wiki/Configuring-service-targets).

## 5. Customise your own `services-*.yml` file(s)

This file defines targets specific to a particular _cluster service_ that must be loaded once other _cluster service_ dependencies are satisfied. See [Configuring service targets](https://github.com/hpchud/vccjs/wiki/Configuring-service-targets).

## 6. Create the hooks

The hooks are shell scripts that must be run whenever containers are added or removed from the cluster, or when the provider of a particular service within the cluster changes. See the page on [Hooks](https://github.com/hpchud/vccjs/wiki/Hooks). You will need to think about how your application or middleware that will run inside the container is configured, what configuration options must be changed, and build scripts in order to automate that process based on the different events.

## 7. Set your container's entrypoint

Finally, your container must run the `init8js` daemon as PID 1.