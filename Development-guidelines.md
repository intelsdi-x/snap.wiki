## go file organization

* package declaration
* imports
* public section 
    * simple constants
    * enums: type followed by constants + iota
    * structs and for each: 
        * constructors
        * public methods
        * private methods
        * private struct only used within given public struct (eg. small structs which are used by only this public struct, should be close to this struct)
    * interfaces (close to entity that utilizes interface)
    * public functions
    * public vars and singletons

* private section (things that are used within whole package)
    * the same order as in public section

#### example 

```go
package pkg

import "time"

// ----- public section/external API -------

// public constants
const (
    PublicConstant = 3.14
)

// enums
type FooState int

const (
    // is on
    FooOn FooState = iota
    // is off
    FooOff
)

// structs
type SimpleFoo struct {
    // Public fields
    Bar string
    // private fields
    baz internalData
}

// constructor(s)
func NewSimpleFoo() *SimpleFoo {
    return &SimpleFoo{}
}

// DoFoo is public method
func (sf SimpleFoo) DoFoo(int) int {
    return 1
}

// doThat is private method
func (sf *SimpleFoo) doThat() {
}

// internalData is private struct used only within preceding public struct
type internalData struct {
}

// interface for being Fooer
type Fooer interface {
    // DoFoo does foo for given bar and returns number of bars
    DoFoo(bar int) int
}

// DoSomething does something publicly (and Fooer interface is part of function signature)
func DoSomething(foo Fooer) int {
    return 2
}

// global public vars (not recommended) and singletons
var Timeout time.Duration
var SomeStruct = &generallyUsed{}

// ----- private section/internals -------

// used within pkg but in many other structs
type generallyUsed struct {
}

// private method used withing pkg
func makePrivateThing(a, b generallyUsed) int {
    return 1
}
```

## code practices

(adhere to [google](https://github.com/golang/go/wiki/CodeReviewComments) and roughly based on [soundcloud](http://peter.bourgon.org/go-in-production/))

#### allocating new structs:

* prefer `foo := pkg.Foo{}` instead of `var foo pkg.Foo`
* prefer `foo := &pkg.Foo{}` instead of `foo := new(pkg.Foo)`
           
