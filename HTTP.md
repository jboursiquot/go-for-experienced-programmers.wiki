In this section, we learn the fundamentals of building HTTP servers and clients in Go. Let's begin with servers.

There are entire books written and videos produced about building web applications in Go. We'll focus on some fundamentals here so that you can further explore confidently on your own. Here's what we'll cover:

1. HTTP handlers and how to write them
2. Multiplexers
3. Leveraging the context package within your handlers

## The Handler Interface

The most important concept to understand from the start is that of the `net/http` package's `Handler` interface. When you create a "handler" in your code, it means you create a custom type (usually a struct) that implements this single-method interface: 

```go
type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}
```

For a type to satisfy this interface, it simply needs to have a `ServeHTTP` method attached which accepts an `http.ResponseWriter` value and a pointer to an `http.Request`, whereas the `ResponseWriter` is used to send back a response to the user while the `Request` contains all the information about the incoming request, including HTTP method, path, headers, and more.

With your handler defined, you can use that with the `http.ListenAndServe` function which accepts an address (or just a listening port) and a pointer to your handler.

`http.ListenAndServe` signature:

```go
func ListenAndServe(addr string, handler Handler) error
```

Let's start with a simple example of a handler in action:

```go
package main

import (
	"fmt"
	"net/http"
)

type greeter struct{}

func (h *greeter) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "Greetings!")
}

func main() {
	http.ListenAndServe("127.0.0.1:8080", &greeter{})
}
```

### Exercise 1

1. Run the example above locally. You will not see any output from running the program.
2. In a new terminal window, use an HTTP client like [curl](https://curl.haxx.se/) or your browser to navigate to http://localhost:8080 where you should see the text "Greetings!" displayed or returned.

## The HandlerFunc Helper

The `net/http` package has a `HandlerFunc` helper that can be used as a shorthand version of the full handler implementation we saw above, especially when we don't need a custom type to attached the `ServeHTTP` function to in order to satisfy the `Handler` interface.

`http.HandlerFunc`'s signature:

```go
type HandlerFunc func(ResponseWriter, *Request)
```

Let's see it in action.

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	h := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Greetings!")
	})

	log.Fatal(http.ListenAndServe("127.0.0.1:8080", h))
}
```

In the above, note the use of the `http.HandleFunc` function that turns an anonymous function into a `Handler` that we use to pass into the `http.ListenAndServe` call.

> You'll often see `log.Fatal` wrap the `http.ListenAndServe` in code out in the wild. All that's doing is capturing any error that might get returned from the `ListenAndServe` call and exiting your program with a non-zero status code should there actually be an error. 

### Exercise 2

1. Run the example above locally. You will not see any output from running the program.
2. In a new terminal window, use a client like curl or your browser to navigate to http://localhost:8080 where you should see the text "Greetings!" displayed or returned.
3. Notice anything different? Why or why not?
4. Leave the program running and try running it a second time in a separate terminal. What happens? Why?

## Multiplexers

When building HTTP servers and applications, you typically want to _route_ requests for different endpoints to separate handlers. The construct that handles this routing is commonly referred to as a "multiplexer" or "mux" for short. In Go, the `ServeMux` type is what handles this routing logic.

By default, Go will make use of its own `DefaultServeMux` when you don't specify one. Look back at the [`http.ListenAndServe` documentation](https://pkg.go.dev/net/http#ListenAndServe) for when this happens. Here's the example code:

```go
package main

import (
	"io"
	"net/http"
	"log"
)

// hello world, the web server
func HelloServer(w http.ResponseWriter, req *http.Request) {
	io.WriteString(w, "hello, world!\n")
}

func main() {
	http.HandleFunc("/hello", HelloServer)
	log.Fatal(http.ListenAndServe(":12345", nil))
}
```

Whenever the second argument to `http.ListenAndServe` is nil, a `DefaultServeMux` is used.

## Custom ServeMux

Naturally, Go allows you to define your own `ServeMux` to handle the routing for your application. Here's an example of a custom `ServeMux` for handling different requests for our original application:

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

type morningHandler struct{}

func (mh *morningHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "Good Morning!")
}

type eveningHandler struct{}

func (mh *eveningHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	switch r.URL.Path {
	case "/evening/tea":
		w.WriteHeader(http.StatusTeapot)
		fmt.Fprintf(w, "Good Evening! Have some tea.")
		return
	case "/evening":
		fmt.Fprintf(w, "Good Evening!")
		return
	}
}

func main() {
	eh := &eveningHandler{}
	mh := &morningHandler{}

	mux := http.NewServeMux()
	mux.Handle("/evening/tea", eh)
	mux.Handle("/evening", eh)
	mux.Handle("/morning", mh)
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Greetings!")
	})

	log.Fatal(http.ListenAndServe("127.0.0.1:8080", mux))
}
```

Use a client to issue multiple requests to the routes listed above and note the different response for each. 

Try sending a request to an endpoint that you did not specify in your routing (e.g. /foo). Does the server still respond? Why/why not?

## Enchanced Routing

As of version 1.22, the net/http package’s router has seen some improvements around [path pattern matching and wildcards](https://pkg.go.dev/net/http#ServeMux).

> :bulb: Recommended Reading: [Routing Enhancements](https://go.dev/blog/routing-enhancements).

We can now specify the HTTP method we want to match on when we define our routes and also capture any path variables we may need in our handlers. Here's an example:

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

var stats map[string]map[string]int

func init() {
	stats = make(map[string]map[string]int)
	stats["morning"] = make(map[string]int)
	stats["evening"] = make(map[string]int)
}

type morningHandler struct {
	requestCount int
}

func (mh *morningHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	mh.requestCount++

	beverage := r.PathValue("beverage")
	temperature := r.PathValue("temperature")

	if beverage == "" || temperature == "" {
		http.Error(w, "beverage and temperature are required", http.StatusBadRequest)
		return
	}

	stats["morning"][beverage]++
	stats["morning"][temperature]++

	fmt.Fprintf(w, "Good Morning! Have some %s %s.", temperature, beverage)
}

type eveningHandler struct {
	requestCount int
}

func (eh *eveningHandler) HandleEvening(w http.ResponseWriter, r *http.Request) {
	eh.requestCount++
	fmt.Fprintf(w, "Good Evening!")
}

func (eh *eveningHandler) HandleEveningBeverage(w http.ResponseWriter, r *http.Request) {
	eh.requestCount++

	beverage := r.PathValue("beverage")
	if beverage == "" {
		http.Error(w, "beverage is required", http.StatusBadRequest)
		return
	}

	stats["evening"][beverage]++

	fmt.Fprintf(w, "Good Evening! Have some %s.", beverage)
}

func main() {
	eh := &eveningHandler{}
	mh := &morningHandler{}

	mux := http.NewServeMux()
	mux.Handle("GET /evening", http.HandlerFunc(eh.HandleEvening))
	mux.Handle("GET /evening/{beverage}", http.HandlerFunc(eh.HandleEveningBeverage))
	mux.Handle("GET /morning/{beverage}/{temperature}", mh)
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Greetings!")
	})
	mux.HandleFunc("/stats", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Morning: %v\n", stats["morning"])
		fmt.Fprintf(w, "Evening: %v\n", stats["evening"])
	})

	log.Println("Listening on 8080...")
	log.Fatal(http.ListenAndServe("127.0.0.1:8080", mux))
}
```

### Exercise 3

```
Don't communicate by sharing memory, share memory by communicating.
Concurrency is not parallelism.
Channels orchestrate; mutexes serialize.
The bigger the interface, the weaker the abstraction.
Make the zero value useful.
```

Given our short list of proverbs above, write an HTTP server that responds to the following requests:

1. `GET /proverbs/{id}` returns a specific proverb (e.g. `GET /proverbs/2` returns "Concurrency is not parrallelism")
2. `GET /proverbs/` returns a `404 Bad Request` in the response header
3. `[METHOD] /proverbs` returns `405 Method Not Allowed` in the response header for any METHOD other than `GET`

**Extra Credit**

1. POST /proverbs adds a new proverb to the list (it does not need to be persisted to disc or anything, in-memory storage is fine).
2. DELETE /proverbs/{id} deletes a proverb.
3. Use the encoding/json package to return JSON output instead of plain text.

### Objectives

1. Create a custom ServeMux
2. Use enhanced routing features of `net/http` to handle requests.
3. Learn to write HTTP headers and appropriate status codes

## Other Muxes

In most cases, the standard library's ServeMux is good enough for basic routing and pattern matching. That said, you'll come across several community-based multiplexers that offer a more feature-rich experience if you need it. Check out the following once you get comfortable with the limitations of the standard library ServeMux:

1. [gin](https://github.com/gin-gonic/gin) (lightweight)
2. [labstack/echo](https://github.com/labstack/echo) (lightweight)
3. [buffalo](https://github.com/gobuffalo/buffalo) (full-featured framework)

## Testing HTTP servers

You can make use of the testing package to test your HTTP servers too. In addition, the net/http/httptest package provides some helpers that make the process painless.

### Exercise 4

Using your solution to Exercise 3 above (or [this one](https://gist.github.com/jboursiquot/57ff92475a43b944150a9b971503145f)) as a starting point, write a test function that uses the `net/http/httptest` package to record the your server's HTTP response so you can verify the status code and body for each scenario. Use table-driven testing to iterate over the different scenarios we specified in our original expectations of the program back in Exercise 3.

#### Objectives

1. Make use of the net/http/httptest package to check response status code and body for each scenario.
2. Use table-driven testing technique.

#### What you need to know

- Take a quick look at the [`net/http/httptest`](https://golang.org/pkg/net/http/httptest/) package document examples to see how it's used in practice.

## Test Coverage

As you test, you may find it useful to see how much of your code you're covering with your tests. Go offers the ability to generate a coverage report after your tests are run. The coverage report for a [solution to Exercise 4](https://gist.github.com/jboursiquot/43c28f3bf20e286c89a60dbf90cefd75) above looks like this:

```
go test -v -cover
=== RUN   TestProverbsHandler
--- PASS: TestProverbsHandler (0.00s)
PASS
coverage: 68.2% of statements
ok      github.com/jboursiquot/go-in-3-weeks/exercises/http/e4   0.020s
```

### Exercise 5

The Go toolchain also provides a richer coverage report experience through a generated HTML report. Your task is to figure out the command line options for producing and consuming this report. For example, the richer version of the coverage report above for the solution looks like this:

![Test Coverage](images/http-e5.png)

> Check out [The cover story](https://blog.golang.org/cover) for an interesting read of how the cover tool is used in Go.

#### Objectives

1. Use the go toolchain to generate an HTML coverage report you can consume in your browser.

:bulb: Rather than running the multi-step process of generating the coverage report manually, you could use tools like Make to bundle all of the commands under one call.

## Summary

This section packed a lot of information and we've only covered the minimum you need to understand in order to dive deeper. We saw how to use the `Handler` interface, how to use the `HandlerFunc` helper, what multiplexers are, how to use the `net/http` package's built-in support for path variable matching and routing, how to test handlers, and how to get test coverage reports. In the next section, we'll cover more advanced HTTP topics like throttling and backoff strategies.