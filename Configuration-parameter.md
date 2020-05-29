### Logging 
* **PrintVerbose**: Print verbose messages.

### Netflow
* **Path**: Path from where to load the routing entries inserted at startup. 

### Connections
* **VacuumInterval**: Minimal amount of time between two vacuum processes.
* **MaxTimeUntouched**: Maximal amount of time a connection can stay untouched before it is closed.

### Kernel Side
* **NumberOfEgressInterfaces**: Number of the egress virtual interfaces.
* **EgressNamespace**: The name of the egress namespace.
* **IngressNamespace**: The name of the ingress namespace.
* **IngressIP**: The IP of the ingress virtual interface.

### Kernel Endpoint
* **SizeIngressBuffer**: Size (shila packets) of the ingress buffer.
* **SizeEngressBuffer**: Size (shila packets) of the egress buffer.
* **SizeRawIngressBuffer**: Size (bytes) of the raw ingress buffer.
* **SizeRawIngressStorage**: Size (bytes) of the storage holding raw ingress data.
* **ReadSizeRawIngress**: Minimal number of bytes read from the raw ingress channel at once.
* **WaitingTimeUntilEscalation**: Time to wait until a kernel endpoint escalates after a connection to a tun device has been lost.

### Network Side
* **WaitingTimeTrafficConnEstablishment**: Minimal waiting time before a connection establishment with the traffic server endpoint is attempted.
* **ContactingServerPort**: Default port on which shila is listening for incoming contacting connections.

### Network Endpoint
* **SizeIngressBuffer**: Size (shila packets) of the ingress buffer.
* **SizeEgressBuffer**: Size (shila packets) of the egress buffer.
* **SizeRawIngressBuffer**: Size (bytes) of the raw ingress buffer.
* **SizeRawIngressStorage**: Size (bytes) of the storage holding raw ingress data.
* **ReadSizeRawIngress**: Minimal number of bytes read from the raw ingress channel at once.
* **WaitingTimeUntilConnectionRetry**: Time to wait until a client endpoint tries to reconnect after a established connection has failed.
* **SizeHoldingArea**: Initial size (shila packets) of the holding area.

### Working Side
* **NumberOfWorkerPerChannel**: Number of worker per packet channel.