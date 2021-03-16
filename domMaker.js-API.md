## domMaker.js

Inspired by Junesiphone's createDOM.js, this JS file can be used to dynamically create DOM Elements easily, by using JS' own 
`document.createElement()`

It provides an easier way with just a few lines of code, to add return back DOM Elements with its
* type of DOM (div, style, p, a, etc.)
* id
* classname
* src (if using an image)
* innerHTML
* custom made Attributes

It also provides an easier way to append multiple DOM Elements as children to any Parent Element with its function as domAppender();

## Usage
```js
 /* - To Create HTML Element */
 domMaker.init({
     type: ,//Enter the type of element you want to create
     src: ,//For image tags
     className: ,//For Element's class
     id: ,//For Element's id
     innerHTML: ,//For adding html data inside element
     attribute: //For custom Attributes
 })
 /* - To Append multiple items to an HTML Element */
 domMaker.domAppender({
     div: ,//Element where to add items
     children: [] //All the Elements in form of an Array
 })
```