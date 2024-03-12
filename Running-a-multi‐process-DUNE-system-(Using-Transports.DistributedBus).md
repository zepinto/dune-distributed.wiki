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

Then, on another shell you can start a DUNE simulator and check that they connect with each other:
```
./dune -c lauv-simulator-1 -p Simulation
```

![image](https://github.com/zepinto/dune-distributed/assets/1562009/b843e479-1fbd-45db-bb9b-5b01c2537626)

# Know caveats
1. Be aware that if your task relies on the existence of task (entities) that run remotely on another process, these won't always be available as the server and client DUNE instances will not start (and stop) exactly at the same time. Whenever another DUNE process joins in or disconnects, the local Daemon will load the remote entities and call the **onEntityResolution()** method of all tasks.

2. All DUNE instances have a local Daemon task. This is the task in charge of loading configurations and also mapping local and remote entities. This also means that, when extending DUNE, there will be as many Daemons as running DUNE processes.

3. In the case a remote task has the same name as local task, the remote name will be changed to "Remote &lt;original-name&gt;". E.g. the remote **Daemon** will be called **Remote Daemon**. But notice that on the remote instance, the names will be swapped.
