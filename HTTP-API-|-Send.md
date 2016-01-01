## Overview

This page describes the HTTP API used to send a message to a logical service via the Delix overlay network.  

### API Version

All request examples below are prefixed with an API version: `/api/v1/`

`http://localhost:8703/` is used to refer to the HTTP interface of the local Delix server.

## Request / Reply

Send a message to a req/rep service.  This message will be delivered synchronously to a single process that has registered to fulfill requests for the given service name.

* All req/rep send requests must be HTTP POSTs
* The `X-Delix-Service` header specifies the logical service to route to
* HTTP headers on the request will be forwarded to the service.
* If no service providers are registered for the given service name, a 404 will be returned.
* If a service is found, the raw HTTP status, headers, and response will be returned back to the caller verbatim.

*Example*

```
curl -X POST \
     -H 'X-Delix-Service: ContactService'  \
     -d '{ "op": "create", "contact": { "name": "bob", "email": "bob@example.com" } }' \
     http://localhost:8703/api/v1/send/reqrep
```