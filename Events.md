Unite.js emits events during its lifecycle which you can hook into and add callbacks to be run at those specific moments.
For instance, before running tests, Unite.js will fire the `beforeEachTest` event. To add your own code to be run before every test on the suite:

```js
  unite.beforeEachTest(() => {
    // code to be run
  });
```

By adding multiple code blocks, the functions will run in order:

```js
  unite.beforeEachTest(() => {
    console.log("Ran 1st");
  });
  unite.beforeEachTest(() => {
    console.log("Ran 2nd");
  });

  // on emit => Log: Ran 1st Ran 2nd
```

## Registering Custom Events

In case you wish to register your own custom events:

```js
  // Register event
  unite.$events.register("yourEvent");

  // Add callback
  unite.yourEvent(() => {
    console.log("Your event was fired");
  });

  // Emitting
  unite.$emit("yourEvent"); // => Log: Your event was fired
```

Do not name your events as these reserved words: `$emit`, `$events`, `$config`, `__initializeEvents__`, `__initializeModules__`.