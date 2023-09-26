In this section, we look at some best practices for managing dependencies.

Though it is highly-recommended that you use the Go standard library as much as possible, sooner or later, you may need to bring in a third-party dependency or several. The Go tool chain comes with the get command which goes out to the host/repository specified and pull that code into $HOME/go/src for you. 

## Go Modules

Go has a built-in mechanism to retrieve and cache third-party dependencies. 

Back in the previous section on building HTTP servers, we mentioned that you could make use of community-built multiplexers instead of using the limited `ServeMux` from the standard library. Let's see how we can pull the `gorilla/mux` dependency using the go get command.

For example:

```
$ go get -u github.com/gorilla/mux
```

This command goes out to GitHub and pull the latest versioned release of that repository and puts it in $HOME/go/src/github.com/gorilla/mux for your own source code to reference when you import it like so:

```
import github.com/gorilla/mux
```

## Exercise 1

Navigate to your $HOME/go/src directory. What dependencies can you already see in there? Can you find out what kind of content pkg and bin directories hold?

### What you need to know
- [Using Go Modules](https://blog.golang.org/using-go-modules)
- [justforfunc #42: Intro to Go Modules and SemVer](https://www.youtube.com/watch?v=aeF3l-zmPsY)

### Action Steps

1. Next, create a new project and within it, issue the command `go mod init <module-name>` where `module-name` is the expected package path.
2. Modify or refactor your program to make use of the `gorilla/mux` package as shown in the following listing.

```go

package main

import (
	"errors"
	"fmt"
	"log"
	"net/http"
	"strconv"

	"github.com/gorilla/mux"
)

func main() {
	ph := newProverbsHandler()

	r := mux.NewRouter()
	r.Handle("/proverbs/{id}", ph)

	log.Fatal(http.ListenAndServe("127.0.0.1:8080", r))
}

type proverb struct {
	id    int
	value string
}

type proverbsHandler struct {
	proverbs []proverb
}

func (ph *proverbsHandler) lookup(id int) (*proverb, error) {
	for _, p := range ph.proverbs {
		if id == p.id {
			return &p, nil
		}
	}
	return nil, errUnknownProverb
}

func newProverbsHandler() *proverbsHandler {
	return &proverbsHandler{
		proverbs: []proverb{
			proverb{id: 1, value: "Don't communicate by sharing memory, share memory by communicating."},
			proverb{id: 2, value: "Concurrency is not parallelism."},
			proverb{id: 3, value: "Channels orchestrate; mutexes serialize."},
			proverb{id: 4, value: "The bigger the interface, the weaker the abstraction."},
			proverb{id: 5, value: "Make the zero value useful."},
		},
	}
}

func (ph *proverbsHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	switch r.Method {
	case http.MethodGet:
		id, err := strconv.Atoi(vars["id"])
		if err != nil {
			w.WriteHeader(http.StatusBadRequest)
			return
		}

		p, err := ph.lookup(id)
		if err == errUnknownProverb {
			http.Error(w, errUnknownProverb.Error(), http.StatusNotFound)
			return
		}

		fmt.Fprintln(w, p.value)
		return
	default:
		w.WriteHeader(http.StatusMethodNotAllowed)
		return
	}
}

var errUnknownProverb = errors.New("Unknown Proverb")
```

### Action Steps (continued)

1. In your terminal, navigate to your project and inside that folder, issue the following command: `go mod tidy`
2. This ensures that all your dependencies and their appropriate versions are all identified for your project.
3. Show the contents of your go.mod file to see what released version was retrieved for your dependencies.

```
$ cat go.mod
```

## Summary

In this section you learned about using third-party dependencies in your projects and how to manage them using the built-in Go modules capability. 