## *.go files organization

* package declaration
* imports
* public section
    * simple constants
    * enums: type followed by constants + iota
    * interfaces
    * structs and for each: 
        * constructors
        * public methods
        * private methods
    * public functions
    * vars 
    * singletons aka. `var workManager *managesWork = new(simpleWorkManager)

* private section
    * the same order as in public section

## code practices

(adhere to [google](https://code.google.com/p/go-wiki/wiki/CodeReviewComments) and roughly based on [soundcloud](http://peter.bourgon.org/go-in-production/))

#### allocating new structs:

* prefer `foo := pkg.Foo{}` instead of `var foo pkg.Foo`
* prefer `foo := &pkg.Foo{}` instead of `foo := new(pkg.Foo)`
           
