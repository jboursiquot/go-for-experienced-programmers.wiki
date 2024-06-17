Let's see how interfaces allow you to create flexible and more testable programs.

## Interface Basics

Go's interface type is one of its most powerful concepts and something you'll want to become familiar with right away as it is leveraged extensively in production-grade code. In the following exercise, you'll work with interfaces to mock the interaction with AWS DynamoDB.

### What you need to know

- Read the following [entry](https://gobyexample.com/interfaces) from Go by Example
- Read ["Interfaces"](https://tour.golang.org/methods/9) from the Go Tour
- Read ["Interfaces are implemented implicitly"](https://tour.golang.org/methods/10) from the Go Tour

> :bulb: The single-method interface is a powerful concept in Go. Though not required or enforced, when appropriate, it is often more advantageous to define multiple single-method interfaces than it is to have one large, multi-method interface.

## Exercise 1

Given the following program, implement the appropriate standard library interface to produce the output shown.

```golang
package main

import "fmt"

type person struct {
	name    string
	address string
	city    string
	state   string
	zip     string
}

type people []person

func main() {
	peeps := people{
		{name: "John", address: "123 Main St", city: "Jamestown", state: "NY", zip: "14701"},
		{name: "Jane", address: "234 Fleet St", city: "Columbia", state: "MD", zip: "21150"},
		{name: "Terry", address: "345 Charles Ave", city: "Gergetown", state: "DC", zip: "20007"},
	}

	fmt.Println(peeps)
}
```

Expected output:

```
John | 123 Main St, Jamestown, NY 14701
Jane | 234 Fleet St, Columbia, MD 21150
Terry | 345 Charles Ave, Gergetown, DC 20007
```

### Objectives

- Learn to make use of existing interfaces defined within the standard library. 

### What you need to know

- Read about [Stringers](https://tour.golang.org/methods/17) in the Go Tour
- Learn more about the [Stringer interface](https://golang.org/pkg/fmt/#Stringer)

## Use interfaces for dependency injection and mocking

Go's interface type is one of its most powerful concepts and something you'll want to become familiar with right away as it is leveraged extensively in production-grade code.
 
### Example

```go
type Storage interface {
    Save(data string) error
}

type MyService struct {
    storage Storage
}

func (s *MyService) DoSomething(data string) error {
    return s.storage.Save(data)
}
```
### Spotting opportunities for interfaces

Consider the following code:

```go
package mypackage

import (
	"context"
	"fmt"
	"os"

	"github.com/aws/aws-sdk-go/aws"
	"github.com/aws/aws-sdk-go/service/dynamodb"
	"github.com/aws/aws-sdk-go/service/dynamodb/dynamodbattribute"
)

type Person struct {
	Name string
}

var client *dynamodb.DynamoDB

func main() {
    client = dynamodb.New(aws.NewConfig().WithRegion("us-east-1")),

	ctx := context.Background()
	person := &Person{Name: "John Doe"}

    item, err := dynamodbattribute.MarshalMap(p)
	if err != nil {
        log.Fatalln("failed to marshal person for storage: %s", err)
	}

	input := &dynamodb.PutItemInput{
        Item:      item,
		TableName: aws.String(os.Getenv("TABLE_NAME")),
	}

	_, err := client.PutItemWithContext(ctx, input)
	if err != nil {
		fmt.Printf("Failed to save person: %v\n", err)
	}
}
```

The above code is hard to test for a number of reasons:

1. All behavior is bundled inside of `main`
2. AWS config is hard-coded
3. Tight coupling of DynamoDB client global
4. No error handling abstraction

## Exercise 2

Examine and start with the following code:

```golang
package mypackage

import (
	"context"
	"fmt"
	"os"

	"github.com/aws/aws-sdk-go/aws"
	"github.com/aws/aws-sdk-go/aws/request"
	"github.com/aws/aws-sdk-go/service/dynamodb"
	"github.com/aws/aws-sdk-go/service/dynamodb/dynamodbattribute"
)
// Person is a simple struct that we will use to store data in DynamoDB.
type Person struct {
  Name string
}

type ddbClient interface {
  // TODO: Add method to the interface for puting an item into DynamoDB. Look at how the client is used in the `Save` method below.
  // Note the key takeaway here:
  // We don't need to mock out the entire DynamoDB client interface, just the methods we need.
  // We don't even need to use the interface AWS provides for DynamoDB SDK, again, just the behavior we need.
}

// DynamoDBSaver is a wrapper that encapsulates interactions with DynamoDB.
type DynamoDBSaver struct {
	Client ddbClient
}

// Save performs the put operation on DynamoDB using the client we've assigned to DynamoDBSaver.
func (s *DynamoDBSaver) Save(ctx context.Context, p *Person) error {
	item, err := dynamodbattribute.MarshalMap(p)
	if err != nil {
		return fmt.Errorf("failed to marshal shoutout for storage: %s", err)
	}

	input := &dynamodb.PutItemInput{
		Item:      item,
		TableName: aws.String(os.Getenv("TABLE_NAME")),
	}

	_, err = s.Client.PutItemWithContext(ctx, input)

	return err
}
```

:one: Fill in the missing code for the `ddbClient` interface.

:two: Write a test that uses a mock DynamoDB client based on the `ddbClient` interface.

> At no point will your code interact directly with DynamoDB.

### Objectives
1. Create an interface type to provide dependency injection
2. Implicitly implement the functionality of an interface
3. Leverage interfaces during testing by writing stubs/mocks

## Summary

In this section you learned about interfaces which not only help you write more testable code but are also an important aspect of everyday Go programming.