In this section, you'll learn how the concurrency primitives work in go. You'll use goroutines to do work and channels to communicate between and synchronize goroutines.

## Let's build a Port Scanner!

During the following set of exercises we'll build an incrementally sophisticated program to scan for open ports on our local computer. Our port scanner will leverage the standard library's `net` package's `Dial` function to attempt a connection over a given port number.

We'll use the following program as a starting point for our scanner:

```go
package main

import (
	"fmt"
	"log"
	"net"
)

func main() {
	for i := 5200; i <= 5500; i++ {
		conn, err := net.Dial("tcp", fmt.Sprintf("localhost:%d", i))
		if err != nil {
			log.Printf("%d CLOSED (%s)\n", i, err)
			continue
		}
		conn.Close()
		log.Printf("%d OPEN\n", i)
	}
}
```

When we run this program, our output will look similar to the following:

```bash
...
2024/05/20 14:14:46 5428 CLOSED (dial tcp [::1]:5428: connect: connection refused)
2024/05/20 14:14:46 5429 CLOSED (dial tcp [::1]:5429: connect: connection refused)
2024/05/20 14:14:46 5430 CLOSED (dial tcp [::1]:5430: connect: connection refused)
2024/05/20 14:14:46 5431 CLOSED (dial tcp [::1]:5431: connect: connection refused)
2024/05/20 14:14:46 5432 OPEN
2024/05/20 14:14:46 5433 CLOSED (dial tcp [::1]:5433: connect: connection refused)
2024/05/20 14:14:46 5434 CLOSED (dial tcp [::1]:5434: connect: connection refused)
2024/05/20 14:14:46 5435 CLOSED (dial tcp [::1]:5435: connect: connection refused)
2024/05/20 14:14:46 5436 CLOSED (dial tcp [::1]:5436: connect: connection refused)
2024/05/20 14:14:46 5437 CLOSED (dial tcp [::1]:5437: connect: connection refused)
2024/05/20 14:14:46 5438 CLOSED (dial tcp [::1]:5438: connect: connection refused)
...
```

What we're seeing above is an excerpt of the 300 ports that we're connecting to and treating `connection refused` errors from `net.Dial` for those ports as an indication that they're closed. We do have one open port here and that's `5432` which incidentally happens to be the PostgreSQL server the instructor has running locally.

So what makes this port scanner a good candidate for concurrency? There is no dependency between the checks we're performing. We do not need to wait on the response from one `net.Dial` call to the next. This classifies our problem as an "embarrassingly parallel" one, meaning we have the opportunity to spin up a goroutine for each one of the calls we're currently making sequentially.

## Exercise 1: Using and synchronizing goroutines

Your first improvement to the starter program above is to launch each "scan" of a port in its own goroutine. When you launch your goroutines, ensure that your program waits for them to finish their work. Go!

### What you need to know

1. [Goroutines](https://gobyexample.com/goroutines)
2. [Goroutines](https://tour.golang.org/concurrency/1)
3. [sync.WaitGroup](https://golang.org/pkg/sync/#WaitGroup)

### Objectives

1. Use the `go` keyword to launch an anonymous function for each port you need to scan.
2. Watch out for [loop iteration gotchas](https://github.com/golang/go/wiki/CommonMistakes#using-goroutines-on-loop-iterator-variables) with goroutines and closures.
3. Leverage a `sync.WaitGroup` to ensure the `main` goroutine waits for all the active goroutines you've spun off.

## Unbounded Concurrency

Go's concurrency capabilities are great but with great power comes great responsibility (you probably saw that one coming :smile:). In certain cases, unmanaged concurrency can create some unexpected results in your programs, especially when the things your programs interact with have constraints of their own which in turn impact your implementation.

Consider the following sample solution for the previous exercise:

```go
// Abbreviated program. See ... for complete source.

func main() {
  ...

	var wg sync.WaitGroup
	wg.Add(toPort - fromPort)
	for i := fromPort; i <= toPort; i++ {
		go func(p int) {
			defer wg.Done()
			conn, err := net.Dial("tcp", fmt.Sprintf("%s:%d", host, p))
			if err != nil {
				log.Printf("%d CLOSED (%s)\n", p, err)
				return
			}
			conn.Close()
			log.Printf("%d OPEN\n", p)
		}(i)
	}
	wg.Wait()
}
```

If we invoke the program with a wider range than the host environment is configured to allow, trouble may ensue.

> Let's introduce a real-world constraint on the program using [`ulimit`](https://www.mongodb.com/docs/manual/reference/ulimit/#ulimit). We'll limit the number of allowed file descriptors available to the program which in turn limits the number of network connections it can open.

```
$ ulimit -n 100; go run main.go -from 5000 -to 65535
```

```bash
2024/05/20 17:59:49 5078 CLOSED (dial tcp 127.0.0.1:5078: connect: connection refused)
2024/05/20 17:59:49 5310 CLOSED (dial tcp 127.0.0.1:5310: connect: connection refused)
2024/05/20 17:59:49 5353 CLOSED (dial tcp 127.0.0.1:5353: connect: connection refused)
2024/05/20 17:59:49 5094 CLOSED (dial tcp 127.0.0.1:5094: connect: connection refused)
2024/05/20 17:59:49 5275 CLOSED (dial tcp 127.0.0.1:5275: connect: connection refused)
2024/05/20 17:59:49 5077 CLOSED (dial tcp 127.0.0.1:5077: connect: connection refused)
2024/05/20 17:59:50 5273 CLOSED (dial tcp 127.0.0.1:5273: connect: connection refused)
2024/05/20 17:59:50 18385 CLOSED (dial tcp 127.0.0.1:18385: socket: too many open files)
2024/05/20 17:59:50 17716 CLOSED (dial tcp 127.0.0.1:17716: socket: too many open files)
2024/05/20 17:59:50 17838 CLOSED (dial tcp 127.0.0.1:17838: socket: too many open files)
2024/05/20 17:59:50 18635 CLOSED (dial tcp 127.0.0.1:18635: socket: too many open files)
2024/05/20 17:59:50 18386 CLOSED (dial tcp 127.0.0.1:18386: socket: too many open files)
2024/05/20 17:59:50 17717 CLOSED (dial tcp 127.0.0.1:17717: socket: too many open files)
2024/05/20 17:59:50 17839 CLOSED (dial tcp 127.0.0.1:17839: socket: too many open files)
2024/05/20 17:59:50 18511 CLOSED (dial tcp 127.0.0.1:18511: socket: too many open files)
2024/05/20 17:59:50 18387 CLOSED (dial tcp 127.0.0.1:18387: socket: too many open files)
2024/05/20 17:59:50 18307 CLOSED (dial tcp 127.0.0.1:18307: socket: too many open files)
2024/05/20 17:59:50 17968 CLOSED (dial tcp 127.0.0.1:17968: socket: too many open files)
```

As we iterated over the wide range of ports fed in by the end-user, we eventually ran into a system limit on the number of file handles our program was allowed to have. To control the number of goroutines we're spinning up, we can use the "worker pool" pattern.

## Exercice 2: Managing Unbounded Concurrency

The [worker pool](https://gobyexample.com/worker-pools) pattern is a common one used to control the number of goroutines that are running concurrently at any given time.  Before diving in, you'll need to be familiar with [Channels](https://gobyexample.com/channels), [Buffered Channels](https://gobyexample.com/channel-buffering), and [Channel Synchronization](https://gobyexample.com/channel-synchronization).

### Objectives

1. Create a buffered channel that will contain up to n number of ports you want to be scanning at any given moment. This number also correlates to the number of workers you'll have in play.
2. When you invoke the worker, you'll need to pass in a ports channel (optionally set to receive-only) and a results channel on which to send results (optionally set to send-only).
3. Capture your results in a slice as you read open ports from the results channel.

### What you need to know

1. [Channels](https://gobyexample.com/channels)
2. [Buffered Channels](https://gobyexample.com/channel-buffering)
3. [Channel Synchronization](https://gobyexample.com/channel-synchronization)
4. [Worker Pools](https://gobyexample.com/worker-pools)

## Using Semaphores

In Go, semaphores offer a way of controlling the number of goroutines that can be executing at any given time--just like worker pools. So what's the difference?

With a semaphore there's no need to manage channels for the workers yourself. Let's look at the example given from the `golang.org/x/sync/semaphore` package that we will use later in our exercise:

> Source: https://pkg.go.dev/golang.org/x/sync/semaphore?tab=doc#example-package-WorkerPool

```go
ctx := context.TODO()

var (
	maxWorkers = runtime.GOMAXPROCS(0)
	sem        = semaphore.NewWeighted(int64(maxWorkers))
	out        = make([]int, 32)
)

// Compute the output using up to maxWorkers goroutines at a time.
for i := range out {
	// When maxWorkers goroutines are in flight, Acquire blocks until one of the
	// workers finishes.
	if err := sem.Acquire(ctx, 1); err != nil {
		log.Printf("Failed to acquire semaphore: %v", err)
		break
	}

	go func(i int) {
		defer sem.Release(1)
		out[i] = collatzSteps(i + 1)
	}(i)
}

// Acquire all of the tokens to wait for any remaining workers to finish.
//
// If you are already waiting for the workers by some other means (such as an
// errgroup.Group), you can omit this final Acquire call.
if err := sem.Acquire(ctx, int64(maxWorkers)); err != nil {
	log.Printf("Failed to acquire semaphore: %v", err)
}
```

## Exercise 3: Use a semaphore in the port scanner

In this exercise, you must update the previous exercise and swap the channels mechanism controlling the number of goroutines in flight for a semaphore mechanism instead.

### Objectives

Using your solution to the previous exercise, remove the channels that manage the worker pool and use a semaphore instead.

### What you need to know

- [golang.org/x/sync/semaphore](https://pkg.go.dev/golang.org/x/sync/semaphore)

## Using Semaphores with Timeouts

Semaphores are a nice mechanism on their own but sometimes you need to control how long your program is allowed to run altogether. Just like in HTTP clients and servers, timeouts are a mechanism that prevent a resource from being exhausted simply because we never stop it. Building resilient systems and programs can often include mechanisms such as timeouts like we're about to show here.

When using semaphores, we can take advantage of the `content.Context` that their `Acquire` method accepts to control the maximum length of time allowed to acquire the semaphore. 

```go
func (s *Weighted) Acquire(ctx context.Context, n int64) error
```

By coming up with a `context.Context` with a deadline attached to it, it becomes relatively simple to support semaphores with a timeout. Once the timeout elapses, the context cancellation will propagate through the semaphore and cause our program to stop.

## Exercise 4: Use a context.Context to constrain semaphore acquisition

### Objectives

Using your solution to the previous exercise, modify the program so that new semaphore acquisitions are done with a `context.Context` that's been initialized with a timeout.

### What you need to know

- [Go Concurrency Patterns: Context](https://pkg.go.dev/golang.org/x/sync/semaphore?tab=doc#Weighted.Acquire)
- [context.Context](https://golang.org/pkg/context/)
- [semaphore.Acquire(ctx context.Context, n int64)](https://pkg.go.dev/golang.org/x/sync/semaphore?tab=doc#Weighted.Acquire)

## Summary

In this section you learned some concurrency basics including how to synchronize goroutine access to shared resources. You also learned how to use worker pools and semaphores to constrain you concurrent programs when they need to be.