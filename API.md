# API

The list of services that a delix node is providing can be changed at runtime. This can be done with calls to HTTP/JSON API of the corresponding node.

## Configuration

To make the delix node open the API, the relay module needs a certain configuration.

    [[relay]]
    type = "http"
    address = "localhost:4200"
    api = { address = "localhost:4300" }

The key `address` specifies the relay port for requests to the delix network, while the key `api.address` determines the port for the API.

## Operations

### Create/Update a service

    PUT /services/:name
    { "address": "example.org:80" }

Creates a service and registers it to the network with `:name`. Requests to the service will be routed to `example.org:80`. If a service with that name already exists, it will be replaced by the new one. On success, status code `201` is responded.

### Delete a service

    DELETE /services/:name

Removes and deregisters a service from the network. On success, status code `200` is responded.