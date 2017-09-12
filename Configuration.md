To overwrite Unite.js default configuration, create a `unite.config.json` file on your project root folder. Inside it, you can set the modules which will be used by your testing environment.

## dom

`dom` is an object containing two properties:

+ `required`:  `bool`    Defines if the DOM should be created.   Default : false.
+ `module`:    `require(module)`  Defines the DOM implementation package. Default : JSDom.

## assertions

`assertions` is an object which contains a single property:

+ `module`:    `require(module)`  Defines the assertion library. Default : Chai.

## ajax

`ajax` is an object which contains a single property:

+ `module`:    `require(module)`  Defines the ajax mocking and spy library. Default : Jasmine-ajax.