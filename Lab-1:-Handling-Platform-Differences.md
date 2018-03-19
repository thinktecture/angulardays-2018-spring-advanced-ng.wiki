# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

We want to reduce nesting and decisions of the kind `switch` or `#IFDEF` in our code by making the decision once and injecting a concrete class based on the environment. In this example, we want to inject a camera service depending on if the device is a mobile device (i.e. running inside a Cordova app container) or not.

- [x] The author already added the services for mobile and desktop environments (their calling signature is the same).
- [x] Create an abstract base class and modify the concrete services to extend this base class. Refer to the [TypeScript class documentation](http://www.typescriptlang.org/docs/handbook/classes.html#inheritance) if necessary.
- [x] Now add the base class to the app module’s providers in `app.module.ts`. Use a factory to decide which concrete service should be instantiated. If the Angular app is executed within a Cordova container, a `cordova` property will exist on the global `window` object. In this case, use the mobile camera service. Otherwise, create a new instance of the desktop service. Refer to the [Angular Dependency Injection documentation](https://angular.io/guide/dependency-injection#factory-providers) if necessary.
- [x] Finally, use the abstract camera service in the picture component by defining a parameter with the abstract type in the constructor. Then, implement the `takePhoto` method to update the image source after the photo was taken.

<details>
<summary><strong>Device Deployment</strong></summary>

This is a bonus lab which you may want to try _at home_. Your mobile device needs to be developer-unlocked.

- [x] Install Cordova (`npm i -g cordova`)
- [x] Create a new Cordova project (`cordova create`). Refer to the [Cordova documentation](https://cordova.apache.org/#getstarted) if necessary.
- [x] Deploy the app to your device (`cordova run ios`)

Hint: `ng build --prod` will create a production-ready build of your app in the `dist` directory. You will have to add a script tag including the `cordova.js` file in your `index.html` (at the top of the `script` tags). Add the camera plugin using `cordova plugins add cordova-plugin-camera` and a platform of your choice (e.g. `cordova add platform ios`).

</details>