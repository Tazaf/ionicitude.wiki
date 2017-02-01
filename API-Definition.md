# `addAction()`
Adds an Action to the Ionicitude Action Library that can then be triggered by an AR View, with a `document.location` statement. You can add an action by either passing a **name** and an **anonymous** callback, or just a **named** callback.

When called, the callback will be passed to arguments: `service`, the Ionicitude Service for you to call any of its method, and `param`, the object passed in the `document.location` URL. Declare your callback argument depending on its needs.

The Ionicitude Service is returned so that you can chain calls to `addAction()`.

## Arguments

Name|Type|Description
----|----|-----------
nameOrFunction|`STRING`/`FUNCTION`|If `STRING`, the name of the Action to add. If named `FUNCTION`, the Action to add under the same name.
callback|`FUNCTION`|_[Optionnal]_ If `nameOrFunction` is of type `STRING`, an anonymous function to add as the Action.

## Returns
- `OBJECT` - The Ionicitude Service

## Throws
- `TypeError` when
	1. `nameOrFunction` is neither a `STRING` nor a `FUNCTION`
	2. `nameOrFunction` is a `STRING` and `callback` is not present or `null`
	3. `nameOrFunction` is a `STRING` and `callback` is not a `FUNCTION`
	4. `nameOrFunction` is an anonymous `FUNCTION`
- `SyntaxError` when
	1. The name of the Action to add has already been used for a previsouly registered Action

## Usage
```javascript
Ionicitude
	.addAction('foo', function(service) {
		// This Action is named 'foo' and can access the Ionicitude Service API	
	}
	.addAction('bar', function(service, param) {
		// This Action is named 'bar' and can access both
		// the Ionicitude Service API (even if it doesn't need to)
		// and as any 'param' it needs
	}
	.addAction('baz', function() {
		// This Action is named 'baz' and doesn't need neither the Ionicitude Service nor any 'param'.
	};
```


# `callJavaScript()`
_This is a just a wrapper around the Wikitude plugin's `callJavaScript` function. See [Official Doc](http://www.wikitude.com/external/doc/documentation/latest/phonegap/referencephonegap.html#calljavascript) for more information._

Allows you to executre a JavaScript statement from the Ionic App into the context of the currently active AR View.

## Arguments

Name|Type|Description
----|----|-----------
js|`STRING`|A litteral javascript statement to execute in the context of the currently active AR View.

## Usage
```javascript
// Will prompt an alert in the AR View
Ionicitude.callJavaScript('alert(\'Hello\')');
```

# `captureScreen()`
_This is a wrapper around the Wikitude plugin's captureScreen function but it implements promises instead of callbacks. See [Official Doc](http://www.wikitude.com/external/doc/documentation/latest/phonegap/referencephonegap.html#capturescreen) for more information._

Allows you to take a screenshot of the currently active AR View.
## Arguments
Name|Type|Description
----|----|-----------
withUI|`BOOLEAN`|Indicates wether or not the AR View UI should be part of the screenshot.
fileNameOrPath|`STRING`/`NULL`|If it's a file name or a file path, the screenshot will be saved in the application bundle. If `NULL`, the screenshot will be saved in the device photo gallery.

## Returns
- `PROMISE` - A promise of a screenshot.

## Usage
```javascript
Ionicitude.captureScreen(true) // Screenshot will contain AR View UI and will be saved in the photo gallery.
	.then(function(success) {
		// React to a successfully captured screen
	}
	.catch(function(error) {
		// React to a failed captured screen
	};
```

# `checkDevice()`
_This method is called by the Ionicitude.init() method. You can force-skip this call by passing and argument to `Ionicitude.init()` (see [API Definition > `init()`](#init) for details). You should then manually call this method before launching an AR World._

Checks if the device supports the features needed by your app.
The result of the check will be available through the `Ionicitude.deviceSupportsFeatures` property.

By default, the needed features against which the device is check are `geo` and `2d_tracking`. You can change that by passing an argument to `Ionicitude.init()` (see [API Definition > `init()`](#init) for information).

## Returns
- `PROMISE` - A promise of a check result.

## Usage
```javascript
Ionicitude.checkDevice()
	.then(function(success) {
		// React to a device supporting all the requested features
	}
	.catch(function(error) {
		// React to a device not supporting at least one of the requested features
	};
```

# `close()`
_This is a just a wrapper around the Wikitude plugin's `close` function. See [Official Doc](http://www.wikitude.com/external/doc/documentation/latest/phonegap/referencephonegap.html#close) for more information._

Close the currently active AR View, and returns to the Ionic App last view.

## Usage
```javascript
Ionicitude.close();
```
# `hide()`
_This is a just a wrapper around the Wikitude plugin's `hide` function. See [Official Doc](http://www.wikitude.com/external/doc/documentation/latest/phonegap/referencephonegap.html#hide) for more information._

Allows you to hide the currently active AR View, in order to show it again at a later time using `Ionicitude.show()` (see [API Definition > `show()`](#show) for details).

## Usage
```javascript
Ionicitude.hide();
```
# `init()`
**Must be called prior to any other Ionicitude's API call.**

Initializes the Ionicitude Service, then returns it for you to chain methods calls, if necessary.

This initialization first loads up the Wikitude plugin, then sets up the Ionicitude's CHM (see [Ionicitude Callback Handling Mechanism](#ionicitude-callback-handling-mechanism-chm) for more information) and, finally, calls Ionicitude.checkDevice() (see [API Definition > `checkDevice()`](#checkdevice) for more information).

**Note that this method is designed to be called one time, and one time only. If you call it a second time, ~~you'll break the space-time continuum~~ nothing will happen.**

## Arguments
You can change the method's default behavior or modify some of the service's settings by passing an **object** as the method's argument. This object can have the following properties, that are all optionnal:

Name|Type|Description
----|----|-----------
customCallback|`FUNCTION`|Default to [Ionicitude CHM](#ionicitude-callback-handling-mechanism-chm). A function that will be used to handle and react to any `document.location` call executed from an AR View's JS code. This function must take one argument, which will be the value of the `document.location` statement.
doDeviceCheck|`BOOLEAN`|Default `TRUE`. Pass `FALSE` to skip the `checkDevice()` method call. If you do, you'll need to manually call the method later on.
reqFeatures|`ARRAY`|Default `['geo', '2d_tracking']`. An array of strings indicating which features are required by your app. Can be `'geo'`, `'2d_tracking'` or both. Anything else will be ignored.
worldLoadConfig|`OBJECT`|Default `{camera_position: 'back'}`. An object of additionnal settings for the AR Views. For now only one setting is available, `camera_position`, that can be either `front` (to use the device front camera) or `back` (to use the device back camera).
worldsRootFolder|`STRING`|Default `"wikitude-worlds"`. A string that references a folder's name in your app in which your AR Worlds' folders are stored (see [Expected File Organization](#expected-file-organization) for more information).

## Returns
- `OBJECT` - The Ionicitude Service.

## Usage
```javascript
// Full default usage
Ionicitude.init();

// With custom behavior and/or settings
Ionicitude.init({
	customCallback: function(URL) { /* Handle the URL yourself */ },
	doDeviceCheck: false, // Will skip the call to checkDevice()
	reqFEatures: ["geo"], // checkDevice() will only check the geolocalization feature
	worldLoadConfig: {camera_position: 'front'}, // The front camera will be used by the AR Views.
	worldsRootFolder: "my_custom_world_folder"
});
```

# `launchAR()`
Launch an AR World with the Wikitude plugin, and returns a promise. This creates a new AR View and switches the app's focus to it.

## Argument
Name|Type|Description
----|----|-----------
world_ref|`STRING`|The name of the folder that contains the files for the AR World to launch. This folder must exist in a folder named `"wikitude-worlds"` in your app's `www` directory. If you want to change the name of this folder (or event it's path), you can by passing an argument to `Ionicitude.init()` (see [API Definition > `init()` ](#init)for details).

## Returns
- `PROMISE` - A promise of a launched AR World.

## Throws
- `UnsupportedFeatureError` when:
	1. Trying to launch an AR World that requires features not supported by the device (see [Checking Device's Features](#checking-devices-features))

## Usage
```javascript
Ionicitude.launchAR("my_world_folder_name")
	.then(function(success) {
		// React to a successfull AR World launching
	})
	.catch(function(error) {
		// React to a failed AR World launching
	});
```

# `ready()`
Encapsulate your code that is using the Ionicitude service in this method. That will ensure that this code is executed only when or if the module has finished initializing.

## Argument
Name|Type|Description
----|----|-----------
code|`FUNCTION`|An anonymous function that contains the code to execute only when Ionicitude is fully initialized.

## Usage
```javascript
Ionicitude.ready(function () {
	Ionicitude.launchAR("myAR")
		.then(function(success) {
			// ...
		})
		.catch(function(error) {
			// ...
		});
});
```

# `show()`
_This is a just a wrapper around the Wikitude plugin's `show` function. See [Official Doc](http://www.wikitude.com/external/doc/documentation/latest/phonegap/referencephonegap.html#show) for more information._

Allows you to show a previously hidden AR View.

## Usage
```javascript
Ionicitude.show();
```
# `setLocation()`
_This is a just a wrapper around the Wikitude plugin's `setLocation` function. See [Official Doc](http://www.wikitude.com/external/doc/documentation/latest/phonegap/referencephonegap.html#setlocation) for more information._

Use this function to inject a user's location into the currently active AR View.

_It's not clear in the Wikitude documentation wether this method should be used for testing purpose (since they use the world "simulated" in the arguments description) or for production purpose. Anyway... since Wikitude automatically tracks the device location on a geolocalization-based AR World, you shouldn't need to call this method._

## Arguments
Name|Type|Description
----|----|-----------
latitude|`NUMBER`|The latitude (in decimal degree) of the location to inject.
longitude|`NUMBER`|The longitude (in decimal degree) of the location to inject.
altitude|`NUMBER`|The altitude (in meters) of the location to inject.
accuracy|`NUMBER`|The accuracy (in meters) of the location's data.

## Usage
```javascript
Ionicitude.setLocation(31.2543139, -24.258480555555554, -10000, 20000):
```