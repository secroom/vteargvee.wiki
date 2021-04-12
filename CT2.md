In creative-toolkit are many useful functions used both in tag.js(part of the tagjs repo) and hooligan.

 📂creative-toolkit  
 ┣ 📜dom.js  
 ┣ 📜domFx.js  
 ┣ 📜entry.js  
 ┣ 📜features.js  
 ┣ 📜index.js  
 ┣ 📜location.js  
 ┣ 📜log.js  
 ┣ 📜message_man.js  
 ┣ 📜messages.js  
 ┣ 📜query.js  
 ┣ 📜url.js  
 ┣ 📜util.js  
 ┗ 📜version.js  

## dom.js
Selectors, DOM mutations and miscelaneous DOM convenience methods.
* [`ct.dom.ready(callback)`](#ctdomready)
* [`ct.dom.isNode(el)`](#ctdomisnode)
* [`ct.dom.isElement(el)`](#ctdomiselement)
* [`ct.dom.elementOrFind(elOrSelector)`](#ctdomelementorfind)
* [`ct.dom.find(selector)`](#ctdomfind)
* [`ct.dom.findAll(selector)`](#ctdomfindall)
* [`ct.dom.attr(el, name, value)`](#ctdomattr)
* [`ct.dom.addClass(el, className)`](#ctdomaddclass)
* [`ct.dom.removeClass(el className)`](#ctdomremoveclass)
* [`ct.dom.style(el, nameOrAttributes, value)`](#ctdomstyle)
* [`ct.dom.unstyle(el, attribute)`](#ctdomunstyle)
* [`ct.dom.create(name, attributesOrChildren, children)`](#ctdomcreate)
* [`ct.dom.on(el, eventName, callback)`](#ctdomon)
* [`ct.dom.append(elOrSelector, child)`](#ctdomappend)
* [`ct.dom.remove(el)`](#ctdomremove)

## domFx.js
DOM Animations and transitions
* [`ct.domFx.show(el)`](#ctdomfxshow)
* [`ct.domFx.hide(el)`](#ctdomfxhide)
* [`ct.domFx.toggle(el)`](#ctdomfxtoggle)
* [`ct.domFx.transition(options)`](#ctdomfxtransition)
* [`ct.domFx.fadeIn(el)`](#ctdomfxfadein)
* [`ct.domFx.fadeOut(el)`](#ctdomfxfadeout)
* [`ct.domFx.slideUp(el)`](#ctdomfxslideup)
* [`ct.domFx.slideDown(el)`](#ctdomfxslidedown)
* [`ct.domFx.zoomIn(el)`](#ctdomfxzoomin)
* [`ct.domFx.zoomOut(el)`](#ctdomfxzoomout)
* [`ct.domFx.animateIn(el, transition)`](#ctdomfxanimatein)
* [`ct.domFx.animateOut(el, transition)`](#ctdomfxanimateout)
* [`ct.domFx.animate(el, transition)`](#ctdomfxanimate)


## ct.messages
PubSub message bus for platform messages
* [`ct.messages.subscribe(messageName, windowOrCallback, callback)`](#ctmessagessubscribe)
* [`ct.messages.unsubscribe(id)`](#ctmessagesunsubscribe)
* [`ct.messages.publish(messageName, payload, targetWindow)`](#ctmessagespublish)
* [`ct.messages.broadcast(messageName, payload)`](#ctmessagesbroadcast)

## ct.features
Device and environment feature detection. These properties are boolean values.
* `ct.features.isApp`
* `ct.features.isMobileWeb`
* `ct.features.isIOS`
* `ct.features.isAndroid`
* `ct.features.supportsNativeClose`
* `ct.features.supportsMRAID`
* `ct.features.requiresAdChoices`


## ct.log
Event tracking API
* [`ct.log.track(eventName, params, options)`](#ctlogtrack)

## ct.query
Query helpers
* [`ct.query.encode(object)`](#ctqueryencode)
* [`ct.query.decode(string)`](#ctquerydecode)

## ct.url
URL helpers.
* [`ct.url.parse(url)`](#cturlparse)
	* `.hash`
	* `.host`
	* `.hostname`
	* `.href`
	* `.origin`
	* `.pathname`
	* `.port`
	* `.protocol`
	* `.search`

## ct.util
Utility functions
* [`ct.util.isObject(obj)`](#ctutilisobject)
* [`ct.util.isArray(obj)`](#ctutilisarray)
* [`ct.util.extend(obj...)`](#ctutilextend)


### 📑 dom.js
Functions to work with DOM.

#### `\_\_in\_\_(needle, haystack)`
Returns the index of the element in the array. Can be removed as it is used only in this file and does not make much sence.

Functions below are methods of `dom` object.

#### `ready(callback)` 
Runs a callback after the DOM is loaded. Same as JQuery's `$(document).ready` function.

_example_
```javascript
ct.dom.ready(function() {
// magic goes here
});
```

#### `isNode(obj)` 
Determines if a given object is an instance of Node.

_example_
```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isNode(obj); // false
ct.dom.isNode(node); // true
```

#### `isElement(obj)` 
Determines if a given object is an instance of HTMLElement.

_example_
```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isElement(obj); // false
ct.dom.isElement(node); // true
ct.dom.isElement(document.body); // true
```

#### `elementOrFind(elOrSelector) `
Returns element via selector, or the element passed in as an argument.

_example_
```javascript
ct.dom.elementOrFind('.foo') // <div class="foo"><div>
```
   
#### `find(selector, context)` 
Returns an element via a selector.

_example_
```javascript
ct.dom.find('#foo');
ct.dom.find('.bar'); 
```

#### `findAll(selector, context)`
Returns all elements given a selector.
This function is not used.

_example_
```javascript
ct.dom.findAll('.foo');
```

#### `attr(el, name, value)`  

_example_
```javascript
ct.dom.attr(el, 'data-foo', 'bar'); //set
ct.dom.attr(el, 'data-foo') // 'bar' //get
```



#### `addClass(el, className)`
Adds a class name to an element

_example_
```javascript
ct.dom.addClass(el, 'foo');
```

#### `removeClass(el, className)`
Removes a class name from an element.

_example_
```javascript
ct.dom.removeClass(el, 'foo');
```


#### `style(el, nameOrAttributes, value)`
Sets or retrieves a style or object of style declarations from an element.  
 
_example_
```javascript
ct.dom.style(el, 'height'); // '100px';
ct.dom.style(el, 'height', '100px');
ct.dom.style(el, {height: '100px', width: '100px'});
```     

#### `unstyle(el, value)` 
Removes a single style property from an element.  

_example_
```javascript
ct.dom.unstyle(el, 'display');
```

#### `create(name, attributesOrChildren = {}, children = [])`   
Builds DOM element(s), including children, and sets attributes. Can be called recursively to build DOM structures.  
Used for creating element, for example the creative's `iframe` in tagjs Views/tag.js `constructor()` (`iframe_tag.js` passing the element name).  
Or for creating <a> element with href in tagjs lib/logger.js `trackRedirect(eventData, options)`.   

For example when we are tapping to panel,     
`<a href="href="https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42&e=cta_lp&cpv=1.6.0&hbt=6&pul=1""></a>`

_example_
```javascript
ct.dom.create('div', {'data-foo': 'bar'});
// <div data-foo="bar"></div>

ct.dom.create('div', {'data-foo': 'bar'}, [
	ct.dom.create('h1', [
		document.createTextNode('Hello world!')
	]),
	ct.dom.create('p', [
		document.createTextNode('This is a DOM structure :D')
	])
]);
/*
<div data-foo="bar">
	<h1>Hello world!</h1>
	<p> This is a DOM structure :D </p>
</div>
*/
```

#### `on(el, eventName, callback)`
Sets an event listener on a given element.

_example_
```javascript
ct.dom.on(el, 'click', function() {
	// magic goes here
});
```


#### `append(elOrSelector, child)`
Appends an element to another element or selector.    

_example_
```javascript
ct.dom.append('.foo', child);
ct.dom.append(parent, child);
```

#### `remove(el)`
Removes an element from the DOM.  

_example_
```javascript
var el = ct.dom.find('#main');
ct.dom.remove(el);
```
