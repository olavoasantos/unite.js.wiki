Modules are classes responsible for initializing and destroying certain aspects of the testing environment, including DOM and the assertion library. They extend the `Module` class and require three default methods:

+ `initialize`:  Initializes the module
+ `make`:  Builds the module
+ `destroy` Destroys the module

By default, Modules have two properties:

+ `unite`:  Is the main Unite.js object
+ `config`:  The configuration contained in the `unite.config.js` files