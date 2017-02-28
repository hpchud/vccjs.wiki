Typically, a container-based application may contain a single program as it's entrypoint.

In this case, when the container is launched, no system initialisation takes place as would a VM. Therefore, the desired program is run as PID 1 within the container's namespace.

This is desirable when containerising a single application, as that container can be executed and used in the same way _as if it was the application itself_.

However, the purpose of the VCC framework is to support parallel applications that may require a complex set of dependent services to be available to support the execution.

It would be unreasonable, from a portability and reproducibility aspect, to require the host system to provide these services.

This is usually referred to as a "fat" container, because it provides some system functions in addition to the application that is being containerised.

---

A container built using the VCC framework contains

- An init daemon for [service activation](https://github.com/hpchud/vccjs/wiki/Service-activation)
- Several daemons to perform discovery and contextual configuration
- Services and middleware required to support the target application
- The target application itself