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