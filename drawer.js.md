## drawer.js

XenHTML has the ability to show all Applications through its API, this JS file just enhances this ability by making a full App Drawer and Launcher capable of the following Features

### Invoking the App Drawer/Add Apps to the Homescreen as App Shortcuts

Its `init()` function is basically a simple invoking function, that can easily be added as an event on any DOM Element.

**Usage**
```js
document.getElementById("element").addEventListener("click", function(){
    drawer.init({
        appContainer: [
            {
                id: ,//Your div className where you want user to add their own App Shortcuts
                title: ,//Any name that will be stored in localStorage
                limit: ,//Limit for number of apps you want a div to hold
                callback: (element) => {}//function to update apps in that div(element, api.apps)
            }, 
            //You can add multiple objects for multiple divs
        ]
    });
});
```

The `appContainer:[]` is an Array where the developer can keep adding to inform the Drawer where to put App Shortcuts to (Useful when you want to create a dynamic Dock on the Homescreen to make those added Apps appear)

### Replacing an App Shortcut with another App from the Homescreen

Suppose a user has already added an App Shortcut onto the Homescreen, but they decide to remove it and add another, Drawer has the ability to do that as well.

**Usage**
```js
drawer.init({
    oldApp: {
        id: ,//Your div className where you want user to add their own App Shortcuts
        appID: el.id,
        callback: () => //function to update apps in that div
    }
})
```

### Misc Functions can be used anywhere throughout the widget
* `drawer.openApp();` to open app
* `drawer.animateIcon();` to start animation for the app icon
* `drawer.invokeMenu = true/false;` related for menujs, to detect if menu is invoked or not
* `drawer.movedWhilePressing = true/false;` related to swiping gestures from touch, useful to disable invoking of an app whilst swiping the drawer.

