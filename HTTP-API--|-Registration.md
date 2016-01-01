## Overview

This page describes the HTTP API that service processes may use to register and deregister
themselves from the Delix system.  Once a service has registered it will receive
client requests until it deregisters.

### Request 

### HTTP Status Codes

* 200 - Request handled successfully
* 400 - Bad request. Response JSON will contain details.

### Serialization

All POST/PUT request bodies, and all response bodies will be JSON serialized unless specified otherwise.

### API Version

All request examples below are prefixed with an API version: `/api/v1/`

### How messages are relayed

Once a service registers with Delix it will receive messages via HTTP POST on the address, port, and path specified in the registration.  

* The POST body will be the message body sent by the client.
* The `X-Delix-Service` header will contain the logical service name related to this request

Service implementations should return a normal HTTP response.  The response headers and body will be returned
to the caller verbatim.

## Request / Reply

Allows a client to register or deregister a request / reply HTTP service with Delix.  Requests from other clients to the logical service name on the registration will be routed to the HTTP endpoint specified in the registration (potentially load balanced across other registered clients providing the same logical service).

### Register

*Example*

```
POST /api/v1/reg/reqrep
{
  "service": "MyService",
  "addr": "127.0.0.1",
  "port": 3920,
  "path": "/myapi/"
}

200 OK
{
  "regId": "1b43b537-f50c-4a4f-88e5-2a37f86af9c7"
}
```

*POST JSON object keys*

|     Key    |  Required  |  Purpose   |
| ---------- | ---------- | ---------- |
| service    | Yes        | Logical service name to register |
| addr       | Yes        | IP address of HTTP endpoint providing the service |
| port       | Yes        | Port of HTTP endpoint |
| path       | No         | Path of HTTP endpoint (default: /) |

*Response JSON object keys*

|     Key    |  Purpose   |
| ---------- | ---------- |
| regId      | UUID of registration. Used to deregister later. |


### Deregister

Deregisters a service previously registered.  UUID of registration should be passed on the URL.

This operation is idempotent.  If the given UUID is not found, a 200 status is still returned.
A 400 status will be returned if no UUID is provided on the request URL.

*Example*

```
DELETE /api/v1/reg/reqrep/1b43b537-f50c-4a4f-88e5-2a37f86af9c7

200 OK
{
  "regId": "1b43b537-f50c-4a4f-88e5-2a37f86af9c7"
}
```
