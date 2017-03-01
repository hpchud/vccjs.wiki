## Description

`loadtargets` is a native `init8js` module.

## module.exports.LoadTargets()

For the currently active _cluster service_ (specified when launching the container with `--service=` option, or default in `/etc/init.yml`), load in the corresponding `services-*.yml` file and register the targets with the _service manager_.