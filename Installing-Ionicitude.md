OK :ok_hand: ! Now that you have successfully installed the cordova Wikitude plugin (right?), it's time to install Ionicitude, in order to manipulate this freshly installed cordova plugin. To install ionicitude, you have several choices.

## 1a. With `ionic add` _(recommanded)_

Using any command ligne tool, go to your app's root directory and type:

`ionic add tazaf/ionicitude`

or

`bower install --save-dev tazaf/ionicitude`

After some download, Ionicitude will be installed on your project.

**The files will be locate in `www/lib/ionicitude`.**

You will then need to add the following line in your app's `index.html`, after the calls to `ionic.bundle.js` and `cordova.js` :

```html
<script src="lib/ionicitude/dist/ionicitude.min.js"></script>
```

Or, if you want the humanly readable version :

```html
<script src="lib/ionicitude/dist/ionicitude.js"></script>
```

## 1b. Using `npm install`
For those of you who prefer to use `npm install`, you can use this to install the ionicitude plugin.
This can be achieved using the following command:

```
npm install Tazaf/ionicitude
```

The plugin will then be available in your app's `node_modules` folder, and the `.js` files are located on the `dist` subfolder.

Unfortunately, considering that Ionic only serves files if they are placed on the `www` folder or one of its subfolders, you'll still need to copy/paste the file you want to use there, and add it to your `index.html` file after the calls to `ionic.bundle.js` and `cordova.js` :

```html
<script src="path/to/the/file/ionicitude.min.js"></script>
```

Or, if you copied the humanly readable version :

```html
<script src="path/to/the/file/ionicitude.js"></script>
```

## 1b. Manually
You can simply [download the latest version of this project](https://github.com/Tazaf/ionicitude/releases) on your computer and place it wherever you like in your project. Then, locate either the `ionicitude.min.js` file **or** the `ionicitude.js` file, both being in the `dist` folder of the downloaded project, and copy them in your own project, wherever you like.

You will then need to include the file in your app's `index.html`, after the calls to `ionic.bundle.js` and `cordova.js` :

```html
<script src="path/to/the/file/ionicitude.min.js"></script>
```

Or, if you copied the humanly readable version :

```html
<script src="path/to/the/file/ionicitude.js"></script>
```

_Note: you'll obviously need to replace `path/to/the/file` with the actual path to the file._

## 2. Registering the dependency
Whatever installing method you choose, you'll finally have to register the module in your app's dependencies:

```javascript
// In app.js or wherever you created your app's module
angular.module('app', ['ionic', 'IonicitudeModule', /* other dependencies */]);
```