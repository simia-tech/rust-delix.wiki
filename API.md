# API

The list of services that a delix node is providing can be changed at runtime. This can be done with calls to HTTP/JSON API of the corresponding node.

## Configuration

To make the delix node open the API, the relay module needs a certain configuration.

    [[relay]]
    type = "http"
    address = "localhost:4200"
    api = { address = "localhost:4300" }

The key `address` specifies the relay port for requests to the delix network, while the key `api.address` determines the port for the API. 