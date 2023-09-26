The following projects are designed to push your understanding of common Go concepts and techniques. Each project requires one or more iterations that build on each other to create a complete solution. They are meant to be non-trivial exercises so feel free to pair with another student during class.

## Project 1: Build a Database-backed REST API

In this project, you'll expose a CRUD REST API to manage a location database whereby you can create, retrieve, update, and delete locations by zip code. You'll iterate through several versions of this project before arriving to the full CRUD API, however.

### Iteration 1: Load and Serve

In the first iteration of the project, you'll start by loading all locations from a text file into memory and deliver an HTTP server to support location lookup by zip code. You can find the starter text file at [https://github.com/jboursiquot/zipdb](https://github.com/jboursiquot/zipdb) in the `data` directory.

#### Acceptance Criteria
1. You have a module `github.com/your-username/zipdb` where your code lives.
2. You have a `Location` type defined that encapsulates all details of a location for you to look up by its zip code.
3. You have a `zipdb` package where the location-loading logic resides
4. You have a `cmd/zipdb` executable that, upon initialization, reads all locations from the text file into memory for lookup.
5. Your executable exposes an HTTP server on port `8080` and allows the retrieval of a locattion using a `GET localhost:8080/<zip>` request. You may use a third-party router or muxer if you wish (e.g. Chi, Gin, etc).

#### Sample Output

```bash
$ curl -s localhost:8080/90210 | jq
{
  "Country": "US",
  "Zip": "90210",
  "City": "Beverly Hills",
  "StateLong": "California",
  "State": "CA",
  "County": "Los Angeles",
  "Lat": 34.0901,
  "Long": -118.4065
}
```

> Sample solution at [https://github.com/jboursiquot/zipdb](https://github.com/jboursiquot/zipdb/tree/iteration1) under branch `iteration1`.

### Iteration 2: Seed and Serve

In this iteration, you replace the in-memory store used for lookup with a seeded SQLite database. You'll use the same text file as before but this time, you'll have a dedicated executable for seeding your database.

Equiped with a database, you'll use an ORM to faciliate querying and mapping results to Go structs. The recommended ORM is [GORM](https://gorm.io/).

#### Acceptance Criteria
1. You have a `cmd/seed` executable that reads every entry in the text file to creates `Location` records in an initialized SQLite database.
2. Use GORM to both initialize and populate your SQLite database.
3. Refactor your HTTP server to perform the `Location` lookup from the database.
4. The output of `GET localhost:8080/<zip>` should not change.

> Sample solution at [https://github.com/jboursiquot/zipdb](https://github.com/jboursiquot/zipdb/tree/iteration2) under branch `iteration2`.

### Iteration 3: Complete CRUD

The final iteration requires you to implement the remaining routes that will complete the CRUD API.

#### Acceptance Criteria
1. Your HTTP server supports the creation, retrieval, update, and deletion of locations.
2. You've separated your handler(s) from your `main` package and into your `zipdb` package, keeping your `main.go` (and other related `package main` files, if any) as simple as possible.

#### Sample Outputs

**Create Location**
```bash
$ curl -i -d @data/12345.json \ 
		-H "Content-Type: application/json" \
		-X POST http://localhost:8080/

HTTP/1.1 201 Created
Date: Tue, 26 Sep 2023 07:07:31 GMT
Content-Length: 0
```

```json
# 12345.json
{
  "Country": "US",
  "Zip": "12345",
  "City": "Fake City",
  "StateLong": "Fake State",
  "State": "FS",
  "County": "Fake County",
  "Lat": 34.0901,
  "Long": -118.4065
}
```

**Update Location**

```bash
$ curl -i -d @data/12345.json \
		-H "Content-Type: application/json" \
		-X PUT http://localhost:8080/12345

HTTP/1.1 200 OK
Date: Tue, 26 Sep 2023 07:14:44 GMT
Content-Length: 0
```

**Delete Location**

```bash

$ curl -i -X DELETE http://localhost:8080/12345

HTTP/1.1 204 No Content
Date: Tue, 26 Sep 2023 07:15:51 GMT

$ curl -i http://localhost:8080/12345

HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8
X-Content-Type-Options: nosniff
Date: Tue, 26 Sep 2023 07:16:40 GMT
Content-Length: 10
```

> Sample solution at [https://github.com/jboursiquot/zipdb](https://github.com/jboursiquot/zipdb/tree/iteration3) under branch `iteration3`.

## Project 2: Build a Load Balancer

This project will have you leverage the Standard Library's `httputil.ReverseProxy` to write a load balancer, albeit, a simple one. You can see an example of what to expect at [https://github.com/jboursiquot/loadbalancer](https://github.com/jboursiquot/loadbalancer). In the repo, there is a `cmd/example` executable that demonstrate the kinds of building blocks you'll need to think about for the four iterations of this project. Strap in!

### Iteration 1: Request Proxying

Your task is to create a type (i.e. `LoadBalancer`) that will be initialized with a number of a ports that it will proxy requests to. It will launch `n` servers (where `n` corresponds to the number of ports the LB is initialized with). Each server started will need to use the `net/http` package to initialize an HTTP server that will listen on a specified port, ready to receive traffic from the upstream LB. Again, refer to the aforementioned example for an idea of how this works.

#### Acceptance Criteria
1. You have a module `github.com/your-username/loadbalancer` where your code lives.
2. You have a `cmd/lb` executable that launches your load balancer and its servers.
3. You have a `LoadBalancer` type that you inialize with a list of ports (3, starting with 8081) and that for each port a new `Server` is initialized to listen for requests.
4. Your servers must have `/health` and `/` routes. The health endpoint can return a `200 OK` in the response header for now. The root endpoint will simply output the server's port (i.e. "Server 8081", "Server 8082", "Server 8083", etc)
5. Your `LoadBalance` itself must have its own HTTP server listening on a port (e.g. `8080`) in order to receive requests that it can then proxy to the servers it's aware of.
6. The `LoadBalancer` can use a round-robin algorithm to select the next available server each time it receives a request from a client.

### Iteration 2: Health Checks

In this iteration, you'll make the server health check a bit more sophisticated but only enough to exercise the ability of the  `LoadBalancer` to resiliently route traffic to healthy nodes.

#### Acceptance Criteria
1. The `Server`'s `/health` endpoint has a 50/50 chance of returning a `200 OK` or a `500 Internal Server Error`.
2. The `LoadBalancer`'s check for the next available server to route requests to need to verify the server it has selected via the round-robin is indead healthy before routing traffic to it. If not, it tries for the next server in its list.

### Iteration 3: Graceful Shutdown

In this iteration you'll capture an OS signal (e.g. CTRL-C) that will prompt the `LoadBalancer` to shutdown each server cleanly, including itself. The `net/http` package's HTTP server has a built-in shutdown mechanism that you can investigate for this task.

#### Acceptance Criteria
1. Capture interupts (i.e. `os.Interrupt`, `syscall.SIGINT`, `syscall.SIGTERM`) in your `cmd/lb` executable and call a `Stop` method on your `LoadBalancer`.
2. `Stop` method on your `LoadBalancer` should iterate over its list of `Server`s and call `Stop()` on them in turn.
3. When your load balancer is running, `CTRL-C` should be trapped and perform the shutdown (emit some log output to show the sequence of events as they occur).

### Iteration 4: Request Modification

One of the capabilities of load balancers is their ability to modify the request in some way before passing it onto the downstream servers. In this iteration, you'll check an incoming request for the presence of an `X-Request-ID` header and if absent, you'll set it before passing the request onto a server.

#### Acceptance Criteria
1. Before `LoadBalancer` forwards request onto a server, check the request header and add it if missing.
2. Use a UUID for the request ID header, log it out from the `LoadBalancer` as well as on the receiving end (i.e. `Server`) when received so that you can visually verify.

#### Sample Output

```bash
$ go run cmd/lb/*.go
2023/09/26 01:07:50 INFO Starting server addr=:8083
2023/09/26 01:07:50 INFO Starting server addr=:8081
2023/09/26 01:07:50 INFO Started LoadBalancer ports="[:8081 :8082 :8083]"
2023/09/26 01:07:50 INFO LoadBalancer running... port=:8080
2023/09/26 01:07:50 INFO Starting server addr=:8082
```

(In a separate terminal)

```
$ for i in {1..10}; do curl -s http://localhost:8080/; echo; done
Server :8081 handled request 3c466dc4-2f64-4e7e-a15b-c93074bb71d9
Server :8082 handled request 92f15551-3b45-448b-8109-6daf38dd102e
Server :8083 handled request 20d523cb-cbd2-4032-9fe5-56a19401606f
Server :8081 handled request 215c8c30-1435-4b40-bb5a-7a24650a39b2
Server :8081 handled request 198e924e-4e7e-4ea0-8d2b-f91ea64d4e69
Server :8082 handled request bbceebf9-b6b5-4b5d-960b-188fc72b5d39
Server :8082 handled request 377aa043-dc15-47df-8bf6-06f325ba832d
Server :8082 handled request 50ffbe9c-e8b8-4bd8-89f4-505b42602ea5
Server :8081 handled request f096fc6f-1656-4007-9305-81b83259c885
Server :8083 handled request 3cb10942-38df-4f67-914f-b0175d4b21b4
```

(Back in first terminal)

```
2023/09/26 01:09:06 INFO LoadBalancer request=3c466dc4-2f64-4e7e-a15b-c93074bb71d9 server=http://:8081
2023/09/26 01:09:06 INFO LoadBalancer request=92f15551-3b45-448b-8109-6daf38dd102e server=http://:8082
2023/09/26 01:09:06 INFO LoadBalancer request=20d523cb-cbd2-4032-9fe5-56a19401606f server=http://:8083
2023/09/26 01:09:07 INFO LoadBalancer request=215c8c30-1435-4b40-bb5a-7a24650a39b2 server=http://:8081
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8082
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8083
2023/09/26 01:09:07 INFO LoadBalancer request=198e924e-4e7e-4ea0-8d2b-f91ea64d4e69 server=http://:8081
2023/09/26 01:09:07 INFO LoadBalancer request=bbceebf9-b6b5-4b5d-960b-188fc72b5d39 server=http://:8082
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8083
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8081
2023/09/26 01:09:07 INFO LoadBalancer request=377aa043-dc15-47df-8bf6-06f325ba832d server=http://:8082
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8083
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8081
2023/09/26 01:09:07 INFO LoadBalancer request=50ffbe9c-e8b8-4bd8-89f4-505b42602ea5 server=http://:8082
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8083
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8081
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8082
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8083
2023/09/26 01:09:07 INFO LoadBalancer request=f096fc6f-1656-4007-9305-81b83259c885 server=http://:8081
2023/09/26 01:09:07 WARN LoadBalancer skipping unhealthy server port=:8082
2023/09/26 01:09:07 INFO LoadBalancer request=3cb10942-38df-4f67-914f-b0175d4b21b4 server=http://:8083
```

> Note that the output above contains indications of the LoadBalancer performing a health check before routing and when an unhealthy server is found, it moves on to another. Also note the requedt ID being emitted, correlating to the request IDs from the previous terminal.

(CTRL-C in the terminal where the LB was run)

```bash
^C2023/09/26 01:13:06 INFO Stopping server addr=:8083
2023/09/26 01:13:06 INFO Stopping server addr=:8081
2023/09/26 01:13:06 INFO Stopping server addr=:8082
2023/09/26 01:13:06 WARN Server port=:8081 error="http: Server closed"
2023/09/26 01:13:06 WARN Server port=:8083 error="http: Server closed"
2023/09/26 01:13:06 WARN Server port=:8082 error="http: Server closed"
2023/09/26 01:13:06 WARN LoadBalancer error="http: Server closed"
```

> Note how the program traps the signal and triggers shutdowns of servers and load balancer respectively.

## Project 3: Build and Deploy a URL Shortener

Write-up coming momentarily.

## Project 4: Instrument with OpenTelemetry

In this project, you'll instrument an HTTP server to emit traces to Honeycomb, a popular observability platform that lets you explore OpenTelemetry traces and metrics. 

### Iteration 1: Quickstart

To get us started, we'll rely on the [Quickstart](https://docs.honeycomb.io/quickstart/) example provided by Honeycomb.

#### Acceptance Criteria
1. Create a throwaway project to try out instrumenting and follow the Quickstart guide.
2. Issue multiple requests against your running server to capture traces.
3. Go to the Honeycomb dashboard to observe your traces.

### Iteration 2: Instrument ZipDB

In this iteration, you'll use what you learned from the previous one to add traces to the ZipDB REST API.

#### Acceptance Criteria
1. Instrument all your API endpoints
2. Issue multiple requests against your running server to capture traces.
3. Go to the Honeycomb dashboard to observe your traces.
. 