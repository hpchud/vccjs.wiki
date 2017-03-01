> If you want to base your container on CentOS, use our Docker image `hpchud/vcc-base-centos` and skip to step 3.

## 1. Install Node.js inside your container environment

VCC is written in Javascript and requires the Node.js runtime.

## 2. Clone the `vccjs` and `init8js` repositories

Clone both repositories and `npm install` the dependencies

## 3. Customise the `/etc/init.yml` file

An example [`init.yml`](https://github.com/hpchud/vccjs/blob/master/init.yml) is provided in this repository. It should contain details about the author of the image and the default _cluster service_ that this image will provide.

## 4. Copy the reference `services.yml` file

## 5. Create the `dependencies.yml` file

## 5. Customise your own `services-*.yml` file(s)

## 6. Create the hooks

## 7. Set your container's entrypoint