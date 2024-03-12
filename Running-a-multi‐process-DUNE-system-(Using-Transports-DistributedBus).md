# What is DUNE Distributed?
DUNE typically runs as a multi-threaded, single process program. This allows it to be very efficient (no inter-process communications) but, on the other hand, it cannot span multiple CPUs and, if one thread crashes, the entire program crashes.

DUNE Distributed is a transport that allows transparent connection between multiple DUNE instances. Each DUNE runs its own shared memory bus for local message exchanging but, each generated message is also sent across to the other DUNE instances connected over TCP/IP. The entity ids are deconflicted by the remote daemons and this allows tasks to exchange methods transparently.

# Usage example
By default, all AUVs (including lauv-simulator-1) will include a **DistributedBus/Server** task. This allows for other DUNE instances to extend a running vehicle by adding a **DistributedBus/Client** task.

The simplest example is the provided **dune-extension.ini** configuration which includes only that task and nothing else:

```
[Transports.DistributedBus/Client]
Entity Label                         = Distributed Bus Client
Enabled                              = Always
Local Port                           = 0
Remote Address                       = 127.0.0.1
Remote Port                          = 6060
Debug Level                          = Debug
```

As seen above, the DUNE extension will try to connect to a local running instance of DUNE (127.0.0.1:6060).
You can try running that configuration with the following command:
```
./dune -c dune-distributed
```

# Know caveats
