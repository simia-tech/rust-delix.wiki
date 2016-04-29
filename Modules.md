# Modules

A delix node consist of a couple of abstract modules. Each module can be implemented in multiple ways in order to fulfill different demands.

- **Discovery** is the module that handles the network bootstrapping. It should find other delix nodes in the network and provide their connection details. In the simplest implementation, it provides just an item from a static list of IP addresses. Other implementations could use UDP multicast, address probing, etcd or other technologies to find other nodes.

- **Transport** should do all the message delivery between the delix nodes. It receives bootstrapped addresses from the discovery module and manages the connections to other delix nodes. It should also detect node failures and provide an up-to-date list of current connections. In the simplest implementation, it creates a direct connection to each other node. This should be a valid solution for most use cases. Other implementations could use Pastry, SkipNet or other peer to peer technologies.

- **Relay** should be the interface to local micro-services. In the simplest implementation, it opens a port for HTTP requests, translates them to messages in the delix network and the receiving node performs than a back-translated request against the micro-service. Another option would be to implement a native protocol and the fitting client library.

- **Metric** should provide metrics about the node that can be used for monitoring and debugging. The simplest implementation would be a simple web page with the list of connections (provided by the transport module) on it.

While a node runs a single implementation of the discovery and transport module, multiple versions of the relay and metric module could run in parallel.