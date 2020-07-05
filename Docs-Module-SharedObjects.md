**SharedObjects** enable us to write data from our application and to persist the data on the client machine, much in the same way as a cookie behaves.
> Note: SharedObjects is a wrapper around `indexedDB`, and uses `localStorage` where applicable.

## Creating a SharedObject:

To create a **SharedObject**, we do not call the constructor of the object. Instead we call the `getLocal()` static method. The `getLocal()` method determines if an object exists and if it does, opens it for reading; if it doesn't exist, it creates a new one. Then, a shared object instance is returned.

```js
const SharedObject = flevar.SharedObject;
const mySharedObject = SharedObject.getLocal("my_so");
```

All **SharedObjects** have a property called `data` . This property is itself an object and is used to store user data. The variables that we want to save in our application are added as properties of the **SharedObject**'s data container:

```js
mySharedObject.data.username = "Bob";
mySharedObject.data.age = 23;
mySharedObject.data.hobbies = ["brawling", "building", "reading", "mining"];
```
> Note: Common JavaScript datatypes such as Number, Boolean, String, Object can be saved. Functions cannot be saved.

## Saving a SharedObject:

Although the **SharedObject** has been created in the application, it hasn't yet been saved to the browser. You must explicitly choose to save the **SharedObject** to disk using the `flush()` method. 

```js
await mySharedObject.flush();
```
> Note: `flush()` is an asynchronous method.

However, to automatically save the **SharedObject** to disk when the page is closed, pass in the `autosave: true` option upon Engine Initializing. Autosave is false by default.
> Caveat: Due to browser limitations, `indexedDB` cannot save upon browser close. Passing `autosave: true` will force the **SharedObject** to use the `localStorage` API, which will inherit all the disadvantages, such as limited space (5MB max).
 If you want to use the `indexedDB` driver, keep autosave false.
Additionally, the `localStorage` driver is automatically used on browsers that do not support `indexedDB`.

## Deleting a SharedObject: