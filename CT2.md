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

example
```javascript
ct.dom.ready(function() {
// magic goes here
});
```

#### `isNode(obj)` 
Determines if a given object is an instance of Node.

example
```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isNode(obj); // false
ct.dom.isNode(node); // true
```

#### `isElement(obj)` 
Determines if a given object is an instance of HTMLElement.

example
```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isElement(obj); // false
ct.dom.isElement(node); // true
ct.dom.isElement(document.body); // true
```

#### `elementOrFind(elOrSelector) `
Returns element via selector, or the element passed in as an argument.

example
```javascript
ct.dom.elementOrFind('.foo') // <div class="foo"><div>
```
   
