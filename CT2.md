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

## entry.js
Import expose-loader and make ct object global.

## features.js
Device and environment feature detection.

## index.js
Used to import and export all data from other files.

## location.js
This function requests user location from `window.navigator.geolocation.getCurrentPosition`, but it is never used.

## log.js
Event tracking API.
* [`ct.log.track(eventName, params, options)`](#ctlogtrack)

## message_man.js
PubSub message bus for platform messages
* [`ct.messages.subscribe(messageName, windowOrCallback, callback)`](#ctmessagessubscribe)
* [`ct.messages.unsubscribe(id)`](#ctmessagesunsubscribe)
* [`ct.messages.publish(messageName, payload, targetWindow)`](#ctmessagespublish)
* [`ct.messages.broadcast(messageName, payload)`](#ctmessagesbroadcast)

## messages.js
Auto-registers windows that we receive messages from.

## query.js
Query helpers.
* [`ct.query.encode(object)`](#ctqueryencode)
* [`ct.query.decode(string)`](#ctquerydecode)
* [`_flatten(data)`](#ctqueryflatten)

## url.js
URL helpers.
* [`ct.url.parse(url)`](#cturlparse)
* [`ct.url.chain(url)`](#cturlchain)

## util.js
Utility functions.
* [`ct.util.isObject(obj)`](#ctutilisobject)
* [`ct.util.isArray(obj)`](#ctutilisarray)
* [`ct.util.extend(obj...)`](#ctutilextend)

## dom.js
Functions to work with DOM.

## version.js
Nothing special, just exports the current version.

## `Methods`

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

### 📑 domFx.js

#### `show(el)`
Removes display property from a given element (assumes it was previously `display:none;`). 

_example_
```javascript
var el = ct.dom.find('.button');
ct.domFx.show(el);
```

#### `hide(el)`
Sets `display:none;` on a given element.

_example_
```javascript
var el = ct.dom.find('.button');
ct.domFx.hide(el);
```

#### `toggle(el)`
Toggles `display` property of a given element between `block` and `none`.
A useless function :D.

_example_
```javascript
var el = ct.dom.find('.button');
ct.domFx.toggle(el);
```      

#### `transition(options = {})`
Low-level animation function. Accepts options object with optional callbacks and a duration property. The default duration is 400ms. Returns a promise object.  

_example_
```javascript
var el = ct.dom.find('.car');
var opacity = 0;

ct.domFx.transition({
	init() {
		ct.dom.style(el, "opacity", opacity);
		this.show(el);
	},
	step(interval, duration, elapsed) {
		opacity = elapsed / duration;
		ct.dom.style(el, "opacity", opacity);
	},
	done() {
		ct.dom.unstyle(el, "opacity");
	}
}).then(function() {
	console.log('element has faded into view');
});
```      

#### `fadeIn(el)`
Transitions an elements `opacity` property from 0 to 1. It returns the promise from `ct.domFx.transition` as it uses that under the hood.  

_example_
```javascript
ct.domFx.fadeIn(el).then(function() {
	ct.domFx.fadeIn(anotherEl);
})
```    

#### `fadeOut(el)`
Transitions an elements `opacity` property from 1 to 0. It returns the promise from `ct.domFx.transition` as it uses that under the hood.  

_example_
```javascript
ct.domFx.fadeOut(el).then(function() {
	ct.domFx.fadeOut(anotherEl);
})
```   

#### `slideIn(el)`
Transitions an elements` top` property from -100% to 100% (slides it from the bottom up). It returns the promise from `ct.domFx.transition` as it uses that under the hood.  

_example_
```javascript
ct.domFx.slideUp(el).then(function() {
	ct.domFx.slideUp(anotherEl);
})
```

#### `slideDown(el)`
Transitions an elements `top` property from 100% to -100% (slides it from the top down). It returns the promise from `ct.domFx.transition` as it uses that under the hood.

_example_
```javascript
ct.domFx.slideDown(el).then(function() {
	ct.domFx.slideDown(anotherEl);
})
```    

#### `zoomIn(el)`
Transitions an elements `zoom` property from 0 to 1. It returns the promise from `ct.domFx.transition` as it uses that under the hood.

_example_
```javascript
ct.domFx.zoomIn(el).then(function() {
	ct.domFx.zoomIn(anotherEl);
})
```

#### `zoomOut(el)`
Transitions an elements `zoom` property from 1 to 0. It returns the promise from `ct.domFx.transition` as it uses that under the hood.

_example_
```javascript
ct.domFx.zoomOut(el).then(function() {
	ct.domFx.zoomOut(anotherEl);
})
```

#### `animateIn(el, transition)`
Delegates to either the `slideUp` or `zoomIn` transition to animate an element into view.

_example_
```javascript
ct.domFx.animateIn(el, 'zoom');
ct.domFx.animateIn(el, 'slide');
```   

#### `animateOut(el, transition)`
Delegates to either the `slideDown` or `zoomOut` transition to animate an element out of view.

_example_
```javascript
ct.domFx.animateOut(el, 'zoom');
ct.domFx.animateOut(el, 'slide');
```

#### `animate(el, transition)`
Higher level function over `animateIn` and `animateOut` that detects if an element is in view and applies the correct animation. If an element is `display:none;` it will `animateOut`, otherwise it will `animateIn`.
A useless function :D. 

_example_
```javascript
ct.domFx.animate(el, 'slide');
ct.domFx.animate(el, 'zoom');
```

### 📑 entry.js

Import expose-loader and make ct object global. The expose-loader allows exposing a module (in whole or in part) to a global object (self, window, and global).


### 📑 features.js

Device and environment feature detection. These properties are boolean values.
* `ct.features.isApp`
* `ct.features.isMobileWeb`
* `ct.features.isIOS`
* `ct.features.isAndroid`
* `ct.features.supportsNativeClose`
* `ct.features.supportsMRAID`
* `ct.features.requiresAdChoices`

By decoding the creative's location.hash we get a lot of info about the creative. From this information we create the most essential `features` object - about device type, mraid support, ad choices, and native close.

Used in tagjs `controllers/factories/ad_factory.js` to get info about mraid support and select the correct controller, but the value is hardcoded to false ://. No explanation why it was done.

`features` object is used in hooligan as well.
* In config.js refreshLocation() to get correct device type. 
* In the tilt.tag, although that tag is unused. 
* In the daa.tag to find out whether to display DAA tag or not. 
* In the close-button.tag to know if there is native close.
* In the canopy.tag in transformTouchIgnoreZones(function). There are some differences between Android and IOS sizes and function isIOS helps us to make the correct calculations for the specific OS. 
* In scroll.js(can be found in creatives) file.

### 📑 index.js

Used to import and export all data from other files. When changing something in this file, be sure not to change the calling of `ct`, because the global object ‘`ct`’ is used in the hooligan and creatives. :)


### 📑 location.js
This function requests user location from `window.navigator.geolocation.getCurrentPosition`, but it is never used.


### 📑 log.js

#### `track(eventName, params = {}, options = {})`
Track an event to Verve's Event Service.

_example_
```javascript
ct.log.track('cta_tap');
ct.log.track('cta_swipe', {o: slideNumber});
```

 <sup>used in:</sup>  
 <sup>{any_creative}/scroll.js - National_Ad_Custom and in National_Ad_Development skeletons</sup>  
 <sup>{any_creative}/panel.js - National_Ad_Custom and in National_Ad_Development skeletons</sup>  

 <sup>tags/canopy.tag- hooligan</sup>       
 <sup>tags/click-tracker.tag- hooligan</sup>          
 <sup>tags/daa.tag- hooligan</sup>          
 <sup>tags/mapbox-direction.tag- hooligan</sup>  
 <sup>tags/verve-video.tag- hooligan</sup>  












TODO
### 📑 message_man.js


#### `constructor(opts = {})` 


#### `subscribe(messageName, windowOrCallback, callback)`
Subscribe to a message with a callback.
Here 3 arguments - messageName, windowOrCallback and callback.
But we can pass 2 arguments, then the second will be the callback. Technically here we are creating a listener object with our arguments and passing also an id and pushing it in the listeners' array. After all, we are returning listener.id :). 

example
```javascript
ct.messages.subscribe('someMessage', function(data) {
	// do stuff with data
});
```

<sup>used in:</sup>     
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/ad_base.js - tagjs</sup>          
<sup>src/tagjs/controllers/bases/expandable_ad_base.js - tagjs</sup>          
<sup>src/tagjs/lib/visibility.js - tagjs</sup>          
<sup>src/tagjs/lib/window_bridge.js - tagjs</sup>          

<sup>mraid-bridge.js - hooligan</sup>              
<sup>vrvsdk.js - hooligan</sup>              
<sup>tags/panel.tag - hooligan</sup>              
<sup>tags/verve-video.tag - hooligan</sup>              

<sup>in_some_creative/scroll.js - National_Ad_Custom</sup>  



#### `unsubscribe(id)`
Remove a subscription via an ID. `ct.messgaes.subscribe()` returns an ID for the purposes of unsubscribing.

example
```javascript
var subscriptionId = ct.messages.subscribe('someMessage', function(data) {
	// magic goes here
});
ct.messages.unsubscribe(subscriptionId);
```

<sup>used in:</sup>   
<sup>src/tagjs/controllers/ad_base.js - tagjs</sup>        
<sup>src/tagjs/lib/visibility.js - tagjs</sup>        
<sup>mraid-bridge.js - hooligan</sup>            
<sup>in_some_creative/scroll.js - National_Ad_Custom  


#### `publish(messageName, payload, targetWindow)`
Publish a message to all registered windows.

Here we are making a data object with messageName, type: 'verve-message', and payload. If we have a target window, we are posting from this window to all others, else we are posting from all windows 'registered' in _otherWindows array (actually this is an array with windows. Windows are pushing in the registerWindow function if there does not exist a given window).

example
```javascript
ct.messages.publish('someMessage', {data: someData});
ct.messages.publish('someMessage');
ct.messages.publish('someMessage', {foo: bar});
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/controllers/log.js - tagjs</sup>          
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup>          
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/app_interstitial_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_interstitial_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/ad_base.js - tagjs</sup>          
<sup>src/tagjs/lib/window_bridge.js - tagjs</sup>          

<sup>in_some_creative/scroll.js - National_Ad_Custom  

<sup>cls.js - hooligan</sup>            
<sup>config.js - hooligan</sup>            
<sup>mraid-bridge.js - hooligan</sup>            
<sup>vrvsdk.js - hooligan</sup>            
<sup>tags/banner.tag- hooligan</sup>            
<sup>tags/canopy.tag- hooligan</sup>            
<sup>tags/close-button.tag- hooligan</sup>            
<sup>tags/panel.tag- hooligan</sup>     


#### `broadcast(messageName, payload)`
Send a message to all creative windows on the page. TagJS is responsible for receiving the message and rebroadcasting to all other windows with new property: broadcast: true}.

example
```javascript
// banner.js
ct.messages.broadcast('clsData', {pois: pois});

// panel.js
ct.messages.subscribe('clsData', function(data) {
	// do something with data.pois
});
```

<sup>used in:</sup>      
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup>    


#### `registerWindow(otherWindow)`
We are pushing otherWindow in the _otherWindows array. And then from them calling postMessage to all windows if we are broadcasting or publishing without target window :)

<sup>used in:</sup>      
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup>          
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/app_interstitial_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_interstitial_ad.js - tagjs</sup>          


#### `isWindowRegistered(otherWindow)`
Checking existence given window.

<sup>used in:</sup>      
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup>          
<sup>src/creative-toolkit/controllers/messages.js - tagjs</sup>          


#### `_handleWindowMessage(messageObject)`

If the argument has broadcast and rebroadcast options then data are publishing from all items _otherWindows array. Else calling callback functions of the _listeners array items with message payload.

<sup>used in:</sup>        
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup> 










### 📑 messages.js
Auto-registers windows that we recieve messages from to support creatives display within iframes.
Sometimes the tag and expanded panels are in different windows.

### 📑 query.js

#### `encode(obj = {})`
Flattens and then builds a query string from an object. Supports nested objects and objects with arrays as values.

_example_
```javascript
var obj = {
	foo: 'bar',
	kanye: 'west'
};

var nested = {
	foo: 'bar',
	artists: {
		kanye: 'west',
		justin: 'beiber',
	}
};

var arrayValue = {
	foo: 'bar',
	artists: ['kanye', 'justin']
};

ct.query.encode(obj); // foo=bar&kanye=west
ct.query.encode(nested); // foo=bar&artists[kanye]=west&artists[justin]=beiber
ct.query.encode(arrayValue); // foo=bar&artists[]=kanye&artists[]=justin
```      

#### `decode(str)`
Builds an object from a query string. Unfortunately, this does not support query strings with arrays as values (third example for `ct.query.encode`), as there is no way to differentiate the key when building an object.

_example_
```javascript
var basicQuery = 'foo=bar&kanye=west';
var nestedQuery = 'foo=bar&artists[kanye]=west&artists[justin]=beiber';

ct.query.decode(basicQuery); // {foo: 'bar', kanye: 'west'}
ct.query.decode(nestedQuery); // {foo: "bar", artists[kanye]: "west", artists[justin]: "beiber"}
```

<sup>used in:</sup>              
<sup>config.js - hooligan</sup>              

#### `_flatten`
Flattens the object.
`_flatten()` creates one dimensional object from multidimensional.

_Example_
```javascript
var obj = {foo: {bar: {kanye: 'west'}}};
obj = this._flatten(obj); //  'foo[bar][kanye]': 'west'
```

### 📑 url.js

#### `parse(urlString)`
Wraps given URL with an interface to query many different properties.

_example_
```javascript
var interface = ct.url.parse('https://google.com/some/path#foo=bar?kanye=west');

interface.hash // #foo=bar
interface.searh // ?kanye=west
interface.host // google.com
interface.hostname // google.com
interface.href // https://google.com
interface.origin // https://google.com
interface.pathname // /some/path
interface.port // ""
interface.protocol // https:
```

#### `chain(urls)`
Concatenates given urls.

`example`
```javascript
var chainedUrls = ct.url.chain(['https://google.com?url=', 'https://papajohns.com']);
// https%3A%2F%2Fgoogle.com%3Furl%3Dhttps%3A%2F%2Fpapajohns.com
```

## 📑 util.js

#### `isObject(obj)`
Determine if a given value is an object. Returns a boolean.

_example_
```javascript
ct.util.isObject({}); // true
ct.util.isObject([1, 2]); // false
ct.util.isObject('foo'); // false
```     

#### `isArray(arg)`
Determine if a given value is an array. Returns a boolean.

_example_
```javascript
ct.util.isObject([1, 2]); // true
ct.util.isObject({}); // false
ct.util.isObject('foo'); // false
```

<sup>used in:</sup>     
<sup>_tags/canopy.tag - hooligan</sup>  
<sup>_tags/mapbox.tag - hooligan</sup>  

#### `extend(obj)`
Extend an object with another object. Takes infinite objects as arguments. Supports nested objects. The function should extend the base object with key values from source objects and override values in the base with values from the sources.

_example_
```javascript
ct.util.extend({}, {foo: 'bar'}); // {foo: 'bar'}
ct.util.extend({foo: 'bar'}, {kanye: 'west'}); // {foo: 'bar', kanye: 'west'}
ct.util.extend({}, {foo: 'bar'}, {kanye: 'west'}); // {foo: 'bar', kanye: 'west'}
```

<sup>used in:</sup>        
<sup>_mapbox-gljs.js - hooligan</sup>              


## 📑 version.js
Nothing special, just exports the current version.
