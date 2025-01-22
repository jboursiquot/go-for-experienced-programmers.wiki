Let's now familiarize ourselves with the basic types and constructs that Go offers.

### Go Proverbs

The exercises in this section will make use of a set of sayings (proverbs) that we in the community take to heart when working with Go. These proverbs originate from a [conference talk](https://www.youtube.com/watch?v=PAAkCSZUG1c) given by one of the creators of the language, Rob Pike.

```
Don't communicate by sharing memory, share memory by communicating.
Concurrency is not parallelism.
Channels orchestrate; mutexes serialize.
The bigger the interface, the weaker the abstraction.
Make the zero value useful.
interface{} says nothing.
Gofmt's style is no one's favorite, yet gofmt is everyone's favorite.
A little copying is better than a little dependency.
Syscall must always be guarded with build tags.
Cgo must always be guarded with build tags.
Cgo is not Go.
With the unsafe package there are no guarantees.
Clear is better than clever.
Reflection is never clear.
Errors are values.
Don't just check errors, handle them gracefully.
Design the architecture, name the components, document the details.
Documentation is for users.
Don't panic.
```

> :bulb: Treat the whole set of proverbs as a single newline-delimited raw string literal and store it in a constant before you start working with it. See [spec](https://golang.org/ref/spec#String_literals) for more on string literals in Go.

### Exercise 1

Given the newline-delimited proverbs string, count the number of words that appear on each line.

> :bulb: If you see `RR` throughout this material, it stands for "Recommended Reading" and points you additional resouces for deeper understanding.

#### What you need to know

- [Values](https://gobyexample.com/values)
- [Variables](https://gobyexample.com/variables)
- [Constants](https://gobyexample.com/constants)
- [For](https://gobyexample.com/for)
- [If/Else](https://gobyexample.com/if-else)
- [Switch](https://gobyexample.com/switch)
- [Arrays](https://gobyexample.com/arrays)
- [Slices](https://gobyexample.com/slices) ([RR](https://go.dev/blog/slices-intro))
- [Range](https://gobyexample.com/range) 

> :bookmark: You will also find [Strings, bytes, and runes](https://blog.golang.org/strings) blog useful for understanding how Go treats strings.

#### Success Criteria

Your program output should look like the following:

```
1. Don't communicate by sharing memory, share memory by communicating. (WC: 9)
2. Concurrency is not parallelism. (WC: 4)
3. Channels orchestrate; mutexes serialize. (WC: 4)
4. The bigger the interface, the weaker the abstraction. (WC: 8)
5. Make the zero value useful. (WC: 5)
6. interface{} says nothing. (WC: 3)
7. Gofmt's style is no one's favorite, yet gofmt is everyone's favorite. (WC: 11)
8. A little copying is better than a little dependency. (WC: 9)
9. Syscall must always be guarded with build tags. (WC: 8)
10. Cgo must always be guarded with build tags. (WC: 8)
11. Cgo is not Go. (WC: 4)
12. With the unsafe package there are no guarantees. (WC: 8)
13. Clear is better than clever. (WC: 5)
14. Reflection is never clear. (WC: 4)
15. Errors are values. (WC: 3)
16. Don't just check errors, handle them gracefully. (WC: 7)
17. Design the architecture, name the components, document the details. (WC: 9)
18. Documentation is for users. (WC: 4)
19. Don't panic. (WC: 2)
```

> :bulb: Use the `strings` package and find the appropriate function that helps you split your lines into words.

### Exercise 2

In this exercise your task is to work with our original set of proverbs once more to count the occurrence of each character per line. You will need to make use of several of the concepts you've learned about so far, including variables, values, for/range, slices, and now maps and functions.

#### What you need to know

- [Maps](https://gobyexample.com/maps)
- [Functions](https://gobyexample.com/functions)
- [Multiple Return Values](https://gobyexample.com/multiple-return-values)

#### Success Criteria

Your program's output should look _similar_ to the following:

```
Don't communicate by sharing memory, share memory by communicating.
'y'=4, 'b'=2, 'n'=5, '''=1, ' '=8, 'i'=4, 's'=2, 'r'=4, ','=1, 'o'=5, 't'=3, 'c'=4, 'm'=8, 'u'=2, 'a'=4, 'e'=4, 'h'=2, 'D'=1, '.'=1, 'g'=2,

Concurrency is not parallelism.
'r'=3, 's'=2, 'y'=1, 'i'=2, 'm'=1, 'o'=2, 'u'=1, 'e'=2, 't'=1, 'p'=1, 'a'=2, '.'=1, 'C'=1, 'c'=2, ' '=3, 'n'=3, 'l'=3,

Channels orchestrate; mutexes serialize.
's'=4, 'r'=3, 'c'=1, 'x'=1, 'z'=1, '.'=1, 'i'=2, 'C'=1, 'a'=3, ' '=3, 'o'=1, 't'=3, ';'=1, 'm'=1, 'h'=2, 'n'=2, 'e'=7, 'l'=2, 'u'=1,

The bigger the interface, the weaker the abstraction.
't'=6, 's'=1, 'o'=1, '.'=1, 'h'=4, 'i'=3, 'g'=2, 'w'=1, 'e'=9, 'c'=2, ','=1, 'r'=4, 'n'=2, 'f'=1, 'a'=4, 'k'=1, 'T'=1, ' '=7, 'b'=2,

Make the zero value useful.
'M'=1, 'a'=2, 't'=1, 'v'=1, 'u'=3, 's'=1, 'h'=1, 'l'=2, 'f'=1, 'k'=1, 'o'=1, 'e'=5, ' '=4, 'z'=1, 'r'=1, '.'=1,

interface{} says nothing.
'i'=2, 'g'=1, ' '=2, 'y'=1, 'r'=1, 'c'=1, '{'=1, 's'=2, 'h'=1, 'n'=3, 'e'=2, 'a'=2, 'o'=1, '.'=1, 't'=2, 'f'=1, '}'=1,

Gofmt's style is no one's favorite, yet gofmt is everyone's favorite.
's'=6, 'e'=8, 'n'=3, ','=1, 'g'=1, 'f'=4, 'o'=7, ' '=10, 'i'=4, 'a'=2, 'G'=1, 'y'=3, 't'=6, '''=3, 'l'=1, 'v'=3, 'r'=3, '.'=1, 'm'=2,

A little copying is better than a little dependency.
'A'=1, 'o'=1, 'p'=2, 'a'=2, '.'=1, 'e'=7, 'c'=2, 'y'=2, 'n'=4, 'h'=1, 'd'=2, ' '=8, 't'=7, 'g'=1, 'b'=1, 'r'=1, 'l'=4, 'i'=4, 's'=1,

Syscall must always be guarded with build tags.
'S'=1, 'a'=5, 'u'=3, 'l'=4, 'e'=2, 'g'=2, 'd'=3, 'y'=2, 's'=4, ' '=7, 'w'=2, 'b'=2, 'i'=2, 'h'=1, '.'=1, 'c'=1, 'm'=1, 't'=3, 'r'=1,

Cgo must always be guarded with build tags.
'e'=2, 'd'=3, 'a'=4, 'w'=2, 'm'=1, 'u'=3, 'b'=2, 'i'=2, 'C'=1, ' '=7, 'r'=1, 'h'=1, '.'=1, 's'=3, 'l'=2, 't'=3, 'y'=1, 'g'=3, 'o'=1,

Cgo is not Go.
'g'=1, 'i'=1, 'n'=1, 'G'=1, '.'=1, 'C'=1, 'o'=3, ' '=3, 's'=1, 't'=1,

With the unsafe package there are no guarantees.
'o'=1, 'i'=1, 't'=4, 'e'=8, 'n'=3, 'g'=2, 'W'=1, 'h'=3, ' '=7, 's'=2, 'r'=3, 'u'=2, 'a'=6, 'p'=1, '.'=1, 'f'=1, 'c'=1, 'k'=1,

Clear is better than clever.
'i'=1, 'h'=1, 'n'=1, 'c'=1, 'e'=5, 'a'=2, 's'=1, 'b'=1, '.'=1, 'C'=1, 'l'=2, 't'=3, 'v'=1, 'r'=3, ' '=4,

Reflection is never clear.
'R'=1, 'l'=2, 'o'=1, ' '=3, 'r'=2, 'f'=1, 'c'=2, 't'=1, 'n'=2, 'i'=2, 's'=1, 'v'=1, 'a'=1, 'e'=5, '.'=1,

Errors are values.
'E'=1, 'r'=4, 'o'=1, 'e'=2, 'v'=1, 'u'=1, 's'=2, ' '=2, 'a'=2, 'l'=1, '.'=1,

Don't just check errors, handle them gracefully.
'y'=1, 'o'=2, 'e'=5, 'g'=1, 'm'=1, 'n'=2, 'j'=1, 'r'=4, 's'=2, 'c'=3, 'k'=1, 'a'=2, 'l'=3, 'D'=1, '''=1, 'u'=2, 'f'=1, '.'=1, ','=1, 'd'=1, 't'=3, ' '=6, 'h'=3,

Design the architecture, name the components, document the details.
'r'=2, 'm'=3, 'p'=1, '.'=1, 'g'=1, 'h'=4, 's'=3, 't'=8, 'u'=2, 'D'=1, 'e'=10, 'a'=3, 'd'=2, 'l'=1, 'i'=3, ' '=8, ','=2, 'o'=3, 'n'=5, 'c'=4,

Documentation is for users.
'f'=1, '.'=1, 'D'=1, 't'=2, ' '=3, 'c'=1, 's'=3, 'o'=3, 'n'=2, 'a'=1, 'i'=2, 'r'=2, 'u'=2, 'm'=1, 'e'=2,

Don't panic.
'o'=1, 't'=1, 'i'=1, '.'=1, 'D'=1, '''=1, ' '=1, 'p'=1, 'a'=1, 'c'=1, 'n'=2,
```

:thinking_face: If you used a map to help you solve this problem, can you think of why the order of the characters might differ each time you run the program? 

> :bookmark: Check out [Go maps in action](https://blog.golang.org/maps).

### Exercise 3

In this exercise, you will build on what you've done in the previous exercise but this time, you will read your initial set of data (the proverbs) from a file.

#### What you need to know

- [Errors](https://gobyexample.com/errors)
- [Reading Files](https://gobyexample.com/reading-files)

> :bookmark: You will find the Go Tour useful to understand [type conversions](https://tour.golang.org/basics/13) and [type assertions](https://tour.golang.org/methods/15) in Go.

**Action Steps**

:one: Copy the proverbs into a file in your project directory called proverbs.txt next to your main.go file.

:two: Modify your program (or a copy of it) to read the initial string containing the proverbs from a file instead. 

#### Success Criteria

1. Your program should make use of a standard library package to read the file.
2. Always handle your errors. If reading the file fails, you should stop execution of the program with an error message.
3. Reading a file's content yields a slice of bytes (`[]byte`). If you're working with strings, you may need to make a type conversion.
4. Your program's output should be the exact same as the previous exercise.

> :bulb: Most of your program will not change. Use the standard library to find the means of reading a file (it's ok to read all of the file's content at once to keep things simple for now), and using that content to do what you were doing before.

## Summary

Now that we are a little more comfortable with some of these fundamentals, let's make use of this knowledge while building some command line tools in the next section.