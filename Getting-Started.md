Our journey begins with setting up a project that we can use to review some basics, including constants vs variables, executable entry point (i.e. func main()), declarations and assignments, scope, imports, packages (library vs executable), standard library vs external dependencies, and more.

On this page:

* [Dive In!](#dive-in)
* [Development Environment Setup](#getting-started)
* [Looking Up Documentation](#looking-up-documentation)
* [Libraries vs Executables](#libraries-vs-executables)
* [Language Basics](#language-basics)

## Dive In!

We'll dive right in to experience working with Go through a simple program. We'll use the [Go Playground](https://play.go.dev) for this exercise to avoid getting bogged down by any local development setup issues (which we'll tackle next).

Copy the following program into a brand new [Go Playground](https://go.dev/play/) session (overwrite/clear out the default program):

```go
package main

import (
	"fmt"
	"github.com/jboursiquot/go-proverbs"
)

const location = "Remote"

var name string

func main() {
	name = "<your name>"
	from := `<where you're from>`
	var n int

	var proverb = "Undefined"
	if p, err := proverbs.Nth(4); err == nil {
		proverb = p.Saying
	}
	
	fmt.Printf("Hello, fellow %s Gophers!\n", location)
	fmt.Printf("My name is %s and I'm from %s.\n", name, from)
	fmt.Printf("By the time %d o'clock EST comes around, we'll know how to code in Go!\\n", n)
	fmt.Printf("Here's a Go proverb: %s\n", proverb)
	fmt.Println("Let's get started!")
}
```

> Alternatively, you can use [https://goplay.tools](https://goplay.tools/) as a Go playground.

### Instructor-led discussions:

- Constants vs variables
- Executable entry point (i.e. func main())
- Declarations and assignments
- Variable scopes
- Packages (library vs executable)
- Imports (dependencies, `init` execution order)
- Using imports (aliases, imports with blank identifier)
- Standard library vs external dependencies

## Development Environment Setup

We'll use the same exercise above as a way to test that our local development environment is good to go.

Follow the instructor's recommended steps below to get your Go development environment setup in a way that makes it easy to manage your projects and libraries now and in the future.

1️⃣ Open a terminal and navigate to your default Go workspace: `$HOME/<your-username>/go`.

2️⃣ Create the following directory structure under `$HOME/<your-username/go`:

```
src
└──github.com
   └──<your-username>
```

> Note that a GitHub account is not required for this setup.

Moving forward, all of our projects and libraries will have their own directories under `$HOME/go/src/github.com/<your-username>`.

### Exercise 1: Hello Gopher

#### Action Steps

:one: In your terminal, create a new project folder (in your workspace as set up above) where your Go code will live (e.g. `hellogopher`).

:two: Add a `main.go` file to your project and type the following code listing into it.

> If you're still new to Go, resist the urge to copy-paste this code. It's best to type in the code to get used to writing Go code.

```go
package main

import (
	"fmt"
	"github.com/jboursiquot/go-proverbs"
)

const location = "Remote"

var name string

func main() {
	name = "<your name>"
	from := `<where you're from>`
	var n int

	var proverb = "Undefined"
	if p, err := proverbs.Nth(4); err == nil {
		proverb = p.Saying
	}
	
	fmt.Printf("Hello, fellow %s Gophers!\n", location)
	fmt.Printf("My name is %s and I'm from %s.\n", name, from)
	fmt.Printf("By the time %d o'clock EST comes around, we'll know how to code in Go!\\n", n)
	fmt.Printf("Here's a Go proverb: %s\n", proverb)
	fmt.Println("Let's get started!")
}

```

:three: Try to run the program.

```bash
go build -o program .
./program
```

> `go build` produces an executable that you can run locally. Want to learn about cross-platform builds? Go [here](https://github.com/golang/go/wiki/WindowsCrossCompiling).

Or

```bash
go run main.go
```

Observe the error returned:

```
main.go:6:2: no required module provides package github.com/jboursiquot/go-proverbs: go.mod file not found in current directory or any parent directory; see 'go help modules'
```

This tells us we do not have the imported `go-proverbs` project available locally. To retrieve it, we must first make our project module-aware. We'll have a whole section on Modules later on but for now, follow these steps:

4️⃣ In your project's folder, issue the following command: `go mod init`. This creates a `go.mod` file that will now track your project's third-party dependencies. If you run into a "`cannot determine module path for source directory...`" error, use `go mod init github.com/<your-username>/hellogopher` where the `hellogopher` represents your project's module name.

5️⃣ Before we can run our project, we must retrieve its dependencies. Issue the following command: `go mod tidy`. 

> This will examine all of the source code in your project and determine which dependencies are required, include indirect ones. Any module you do not already have locally will be downloaded and your project's `go.mod` file will be updated to reflect the versions of the dependencies you now have.

6️⃣ You are now ready to run your project: `go run main.go`

> `go run` builds, executes, then discards the build artifact after execution.

7️⃣ After typing in this code and running it as is, take the following steps:

1. Set `<your name>` to your name.
2. Set `<where you're from>` to some city/state.
3. Noticed how the output of the program said `0 o'clock`? Fix that by setting the variable `n` to an integer (e.g. 4 or 5).
4. Noticed the `"\n"` right before `"Let's get started!"`? Fix that escaped newline character.
5. Attempt to assign a new value to `location`. What happens and why do you think that is?
6. Run the program again and let's discuss the various concepts in Go introduced here.

### Instructor-led discussions:

- Packages (library vs executable)
- Imports (dependencies and your local dev environment)
- Using imports
- Standard library vs external dependencies in your local dev environment

## Looking up documentation

Looking up package documentation is something you'll be doing often. [pkg.go.dev](https://pkg.go.dev/) is the official site to discover packages and their documentation. You'll find both standard library and community packages indexed.

Other documentation sites you will find useful:

- [https://go.dev/doc](https://go.dev/doc/) (Good general starting point)
- [https://pkg.go.dev/std](https://pkg.go.dev/std) (Standard Library)

## Libraries vs Executables

There are two kinds of Go projects you create:

1. those meant to be built and executed as we saw in the exercise above
2. those meant to be imported and used within your executables as we saw with the `go-proverbs` package being imported into our program

You will undoubtedly find yourself creating a lot of packages for use across projects. Let's get some practice creating them.

### Exercise 2: Create a Library

In this exercise, we'll create a package that is meant to be used as a library rather than an executable.

#### Action Steps

:one: Create a Go package named `stringutils` that exposes two behaviors: `Upper` and `Lower`. You may keep the package simple by leveraging an existing standard library package to do the heavy lifting.

:two: Make use of your new package `stringutils` in the `hellogopher` program from Exercise 1.

#### Success Criteria

1. Successfully import your `stringutils` (e.g. `github.com/<username>/stringutils`) package into your `hellogopher` project.
2. Successfully call on your package's behavior to perform an uppercase or lowercase of some string (e.g. `stringutils.Upper("some string")`).

Example output:

```bash
go run main.go
...
My name is JOHNNY and I'm from Haiti.
...
```

Feel free to use your own name and location here :wink:.

## Summary

In this section, we covered the following:

- The Go toolchain's run and build commands
- How to look up package documentation
- The difference between library code and executable code
- Reviewed some of the building blocks of Go programming

Let's now turn our attention to some language basics we'll need to build on.