In this section, we'll use what we've learned so far to build command line tools. We'll also introduce more advanced language constructs such as pointers, structs, and methods.

## Exercise 1: Working with arguments

Modify your program from Exercise 3 of the last section to take a file path as an argument. This should allow your program to read the contents of any text file and provide a summary of the characters found on each line.

### Objectives

1. Use an argument for the file to read (e.g. `go run main.go some-file.txt`).
2. Make use of the `os` package to work with arguments.
3. Exit the program with an error message if the file path provided is incorrect. Do not panic.
4. Exit the program if no file path is provided. Do not panic.
5. User input can be unpredictable. How might you improve your program to ensure that the file you receive is indeed a text file? (Hint: Check the standard library for a package that might help with this.)

### What you need to know

1. [Command-Line Arguments](https://gobyexample.com/command-line-arguments)
2. [Exit](https://gobyexample.com/exit)

## Exercise 2: Working with flags

Enhance your program so that it is able to work with either a command line flag (`-f`) or an environment variable of the name FILE. The flag should override the environment variable when present. If neither flag nor environment variable is provided, your program should exit cleanly with an error message indicating as much.

### Objectives

1. Exit the program with an error if neither file flag nor environment variable is provided.
2. In the case where both flag and environment variable are present, the flag should be used.
3. Make use of the `flag` package to work with flags.
4. Make use of the `os` package to read environment variables.

### What you need to know

1. [Command-Line Flags](https://gobyexample.com/command-line-flags)
2. [Environment Variables](https://gobyexample.com/environment-variables)

## Exercise 3: Working with Structs

In this exercise, we'll make use of structs and methods on our structs to track each proverb and its character counts.

### What you need to know

* [Structs](https://gobyexample.com/structs)
* [Methods](https://gobyexample.com/methods)

### Objectives

1. Create a `proverb` struct type that has a `line` attribute (of type string) and a `chars` attribute (of type `map[rune]int`).
2. Define a method `countChars()` on your `proverb` type whose job is to perform the same character counting you were doing previously. Your method should not return a `map[rune]int` but instead mutate the `chars` map attached to the proverb.
3. Define a (package-level) `newProverb(line string)` function (not a method on proverb) that takes in a proverb string and returns a pointer to a value of type proverb (i.e. `*proverb`). The returned proverb should be fully initialized with its characters already counted (hint: make use of the `countChars()` method when you initialize your proverb).
4. Create a new function named `loadProverbs` that accepts a valid file path parameter, loads all of the proverbs from the file specified, and returns a slice of pointer to `proverb` and an `error` (recall multi-value returns).
5. Change your program's output to iterate over each proverb in your list and output the character listing as we've done up to this point.

## Summary

In this section, you learned to work with command line arguments, flags, and environment variables to capture input from the environment in which your program is being executed.

You also learned about structs and methods that help you encapsulate related data together and using pointers to pass references to them when other parts of your program need to access them.