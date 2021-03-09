Now let’s go dive into the code
There are two sections. Let's start with src/creative-toolkit. 
We can see many functions from creative-toolkit (ct) in the whole tag.js repository and hooligan, the functions also used in the creative-builder repository, and maybe somewhere else, that I don’t know yet. I'll mention the lines of projects where functions are used.

## 📑 FILE: dom.js
Here are many functions that are used in other functions and titled with very simple names, describing all their functionality.


### 🥝\_\_in\_\_(needle, haystack)
Return the index of the element in the array.

<sup>used in:</sup>    
<sup>src/creative-toolkit/dom.js - tagjs</sup>        



### 🥒ready(callback) 
Runs a callback after the DOM is loaded. Same as JQuery's `$(document).ready` function.

example
```javascript
ct.dom.ready(function() {
// magic goes here
});
```

<sup>used in: --</sup>



### 🥒isNode(obj) 
Determines if a given object is an instance of Node.

example
```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isNode(obj); // false
ct.dom.isNode(node); // true
```

<sup>used in: --</sup>



### 🥒isElement(obj) 
Determines if a given object is an instance of HTMLElement.
Used in `elementOrFind(elOrSelector)` function for getting data by element and in `append(elOrSelector, child)` function for checking given argument (if it is not element then creating text node and appending to the element. `append(elOrSelector, child)` function used in tagjs Views/tag.js in `appendTo(selector)` function which is getting from controllers selector which is `<div class=vrvWrap>` for banners and `<body>` for panels and creating `<iframe>` element by given options appending to selector).  

example
```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isElement(obj); // false
ct.dom.isElement(node); // true
ct.dom.isElement(document.body); // true
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/dom.js - tagjs</sup>        



### 🥒elementOrFind(elOrSelector) 
Returns element via selector, or the element passed in as an argument.
Used in `append(elOrSelector, child)` function for getting element for appending some data or element. `append(elOrSelector, child)` function used in tagjs Views/tag.js in `appendTo(selector)` function which is getting from controllers selector which is `<div class=vrvWrap>` for banners and `<body>` for panels(with help of `append(elOrSelector, child)` -> elementOrFind(elOrSelector)) and creating `<iframe>` element by given options appending to selector).  

example
```javascript
ct.dom.elementOrFind('.foo') // <div class="foo"><div>
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/dom.js - tagjs</sup>        



### 🥒find(selector, context) 
Returns an element via a selector.
Used in `elementOrFind(elOrSelector)` function. Function, eventually serving for appending banner or panel iframe in the correct (finding via `find(selector, context)`, `isElement(obj)`, `elementOrFind(elOrSelector)` functions selector).  

example
```javascript
ct.dom.find('#foo');
ct.dom.find('.bar'); 
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/dom.js - tagjs</sup>        



### 🥒findAll(selector, context)
Returns all elements given a selector.
This function is not used.

example
```javascript
ct.dom.findAll('.foo');
```

<sup>used in: --</sup>



### 🥒attr(el, name, value)
Sets or retrieves an element's attribute depending on the number of arguments.
Used in `create(name, attributesOrChildren = {}, children = [])`. And the create function used for creating element, for example the creative's `iframe` in tagjs Views/tag.js `constructor()` (`iframe_tag.js` passing the element name).
Or for creating <a> element with href in tagjs lib/logger.js `trackRedirect(eventData, options)`.   

For example when we are tapping to panel,   
`<a href="href="https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42&e=cta_lp&cpv=1.6.0&hbt=6&pul=1""></a>`
call button,    

   

`<a href="https://go.vrvm.com/t?f=42&amp;c=42&amp;r=42&amp;adnet=42&amp;paid=42&amp;poid=42&amp;ui=42&amp;uis=42&amp;e=cta_call&amp;cpv=1.6.0&amp;hbt=19&amp;pul=18&amp;u=tel%3A555-324-5678"></a>`   
or  
DAA(disclose) button. 
`<a href="href="https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42&e=disclose&o=daa&cpv=1.6.0&hbt=7&u=https%3A%2F%2Fwww.verve.com%2Foptout%2F""></a>`   
  
(logs from mobile web, expandable, and not publishing creative)
  
in controllers/app_expandable_ad.js `handleClick()` 
TODO
in creative-toolkit/url.js
TODO

example
```javascript
ct.dom.attr(el, 'data-foo', 'bar'); //set
ct.dom.attr(el, 'data-foo') // 'bar' //get
```

<sup>used in:</sup>      
<sup>src/creative-toolkit/dom.js - tagjs</sup>       



### 🥒addClass(el, className)
Adds a class name to an element

example
```javascript
ct.dom.addClass(el, 'foo');
```

<sup>used in: -- </sup>



### 🥒removeClass(el, className)
Removes a class name from an element.

example
```javascript
ct.dom.removeClass(el, 'foo');
```

<sup> used in: --</sup>



### 🥒style(el, nameOrAttributes, value)
Sets or retrieves a style or object of style declarations from an element.  

Used in functions of creative-toolkit/domFx.js for hiding element, transitioning, animations...  
Here in `create(name, attributesOrChildren = {}, children = [])`.  
In mobileweb controllers for preventing parent scroll or enabling (TODO).  

example
```javascript
ct.dom.style(el, 'height'); // '100px';
ct.dom.style(el, 'height', '100px');
ct.dom.style(el, {height: '100px', width: '100px'});
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/dom.js - tagjs</sup>        
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>        
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>        


### 🥒unstyle(el, value) 
Removes a single style property from an element.  
Used in functions of creative-toolkit/domFx.js for showing element, transitioning, animations...  

example
```javascript
ct.dom.unstyle(el, 'display');
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        


### 🥒create(name, attributesOrChildren = {}, children = [])   
Builds DOM element(s), including children, and sets attributes. Can be called recursively to build DOM structures.  
Used for creating element, for example the creative's `iframe` in tagjs Views/tag.js `constructor()` (`iframe_tag.js` passing the element name).  
Or for creating <a> element with href in tagjs lib/logger.js `trackRedirect(eventData, options)`.   

For example when we are tapping to panel,     
`<a href="href="https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42&e=cta_lp&cpv=1.6.0&hbt=6&pul=1""></a>`
call button,      

   

`<a href="https://go.vrvm.com/t?f=42&amp;c=42&amp;r=42&amp;adnet=42&amp;paid=42&amp;poid=42&amp;ui=42&amp;uis=42&amp;e=cta_call&amp;cpv=1.6.0&amp;hbt=19&amp;pul=18&amp;u=tel%3A555-324-5678"></a>`    
or  
DAA(disclose) button. 
`<a href="href="https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42&e=disclose&o=daa&cpv=1.6.0&hbt=7&u=https%3A%2F%2Fwww.verve.com%2Foptout%2F""></a>`
  
_(logs from mobile web, expandable, and not publishing creative)_
  
in controllers/app_expandable_ad.js `handleClick()` 
TODO
in creative-toolkit/url.js
TODO

example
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

<sup>used in:</sup>    
<sup>src/creative-toolkit/url.js - tagjs</sup>          
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/lib/logger.js - tagjs</sup>           
<sup>src/tagjs/views/tag.js - tagjs</sup>          


### 🥒on(el, eventName, callback)
Sets an event listener on a given element.

example
```javascript
ct.dom.on(el, 'click', function() {
	// magic goes here
});
```

<sup>used in: --  </sup>


### 🥒append(elOrSelector, child)
Appends an element to another element or selector.  
Used in tagjs Views/tag.js in `appendTo(selector)` function which is getting from controllers selector which is `<div class=vrvWrap>` for banners and `<body>` for panels and creating `<iframe>` element by given options appending to selector).    

example
```javascript
ct.dom.append('.foo', child);
ct.dom.append(parent, child);
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/dom.js - tagjs</sup>          
<sup>src/tagjs/lib/logger.js - tagjs</sup>          
<sup>src/tagjs/views/tag.js - tagjs</sup>          


### 🥒remove(el)
Removes an element from the DOM.  
The main purpose of this function is destructing in tagjs, views/tag.js, `destruct()`.  
Tagjs, lib/logger.js `destruct()` function, for removing anchor tag (anchor tag is adding for trigger redirect - wen we are tapping to DAA button(disclose), to panel(cta-lp), to phone number on expandable map(cta-call), to direction on expandable map(cta_map)....  
Using also in mobile web interstitial controller in the `destruct()` method for removing friendly frame(TODO).  

example
```javascript
var el = ct.dom.find('#main');
ct.dom.remove(el);
```

<sup>used in:</sup>    
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>          
<sup>src/tagjs/lib/logger.js - tagjs</sup>          
<sup>src/tagjs/views/tag.js - tagjs</sup>          




## 📑 FILE: domFx.js


### 🥒show(el)
Removes display property from a given element (assumes it was previously `display:none;`).
First use in tag.js, views/tag.js, `show` method. And from here using app expandable ad for showing panel and in the mraid ads.
Using also here for animations and `toogle(el)` function.   

example
```javascript
var el = ct.dom.find('.button');
ct.domFx.show(el);
```


<sup>used in:</sup>    
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        
<sup>src/tagjs/views/tag.js - tagjs</sup>        


### 🥒hide(el)
Sets `display:none;` on a given element.
Using here for animations and `toogle(el)` function.  And in ads controllers in expanded close handlers.  

example
```javascript
var el = ct.dom.find('.button');
ct.domFx.hide(el);
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        
<sup>src/tagjs/views/tag.js - tagjs</sup>        


### 🥒toggle(el)
Toggles `display` property of a given element between `block` and `none`.
A useless function :D. We can get only in tagjs, views/tag.js.

example
```javascript
var el = ct.dom.find('.button');
ct.domFx.toggle(el);
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/dom.js - tagjs</sup>        


### 🥒transition(options = {})
Low-level animation function. Accepts options object with optional callbacks and a duration property. The default duration is 400ms. Returns a promise object.  
Use here for `fadeIn(el)`, fadeOut(el), slideUp(el), slideDown(el), zoomIn(el), zoomOut(el).

example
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

<sup>used in:</sup>     
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        


### 🥒fadeIn(el)
Transitions an elements `opacity` property from 0 to 1. It returns the promise from `ct.domFx.transition` as it uses that under the hood.  
Use here for `animateIn(el, transition)`. 
example
```javascript
ct.domFx.fadeIn(el).then(function() {
	ct.domFx.fadeIn(anotherEl);
})
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        


### 🥒fadeOut(el)
Transitions an elements `opacity` property from 1 to 0. It returns the promise from `ct.domFx.transition` as it uses that under the hood.  
Use here for `animateOut(el, transition)`. 

example
```javascript
ct.domFx.fadeOut(el).then(function() {
	ct.domFx.fadeOut(anotherEl);
})
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/domFx.js - tagjs</sup>         


### 🥒slideIn(el)
Transitions an elements` top` property from -100% to 100% (slides it from the bottom up). It returns the promise from `ct.domFx.transition` as it uses that under the hood.  
Use here for `animateIn(el, transition)`.  

example
```javascript
ct.domFx.slideUp(el).then(function() {
	ct.domFx.slideUp(anotherEl);
})
```

<sup>used in: --</sup>



### 🥒slideDown(el)
Transitions an elements `top` property from 100% to -100% (slides it from the top down). It returns the promise from `ct.domFx.transition` as it uses that under the hood.
Use here for `animateOut(el, transition)`.   

example
```javascript
ct.domFx.slideDown(el).then(function() {
	ct.domFx.slideDown(anotherEl);
})
```

<sup>used in:</sup>      
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        


### 🥒zoomIn(el)
Transitions an elements `zoom` property from 0 to 1. It returns the promise from `ct.domFx.transition` as it uses that under the hood.
Use here for `animateIn(el, transition)`.  

example
```javascript
ct.domFx.zoomIn(el).then(function() {
	ct.domFx.zoomIn(anotherEl);
})
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        


### 🥒zoomOut(el)
Transitions an elements `zoom` property from 1 to 0. It returns the promise from `ct.domFx.transition` as it uses that under the hood.
Use here for `animateOut(el, transition)`.  

example
```javascript
ct.domFx.zoomOut(el).then(function() {
	ct.domFx.zoomOut(anotherEl);
})
```

<sup>used in:</sup>     
<sup>src/creative-toolkit/domFx.js - tagjs</sup>        


### 🥒animateIn(el, transition)
Delegates to either the `slideUp` or `zoomIn` transition to animate an element into view.

example
```javascript
ct.domFx.animateIn(el, 'zoom');
ct.domFx.animateIn(el, 'slide');
```

<sup>used in:</sup>    
<sup>src/creative-toolkit/domFx.js - tagjs</sup>          
<sup>src/tagjs/views/tag.js - tagjs</sup>        


### 🥒animateOut(el, transition)
Delegates to either the `slideDown` or `zoomOut` transition to animate an element out of view.

example
```javascript
ct.domFx.animateOut(el, 'zoom');
ct.domFx.animateOut(el, 'slide');
```

<sup>used in:</sup>      
<sup>src/creative-toolkit/domFx.js - tagjs</sup>          
<sup>src/tagjs/views/tag.js - tagjs</sup>        


### 🥒animate(el, transition)
Higher level function over `animateIn` and `animateOut` that detects if an element is in view and applies the correct animation. If an element is `display:none;` it will `animateOut`, otherwise it will `animateIn`.
A useless function :D. We can get only in tagjs, views/tag.js.

example
```javascript
ct.domFx.animate(el, 'slide');
ct.domFx.animate(el, 'zoom');
```

<sup>used in:</sup>     
<sup>src/tagjs/views/tag.js - tagjs</sup>        


## 📑 FILE: message_man.js

### 🥒constructor(opts = {})
TODO 


### 🥒subscribe(messageName, windowOrCallback, callback)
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



### 🥒unsubscribe(id)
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


### 🥒publish(messageName, payload, targetWindow)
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


### 🥒broadcast(messageName, payload)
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


### 🥒registerWindow(otherWindow)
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


### 🥒isWindowRegistered(otherWindow)
Checking existence given window.

<sup>used in:</sup>      
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup>          
<sup>src/creative-toolkit/controllers/messages.js - tagjs</sup>          


### 🥝_handleWindowMessage(messageObject)

If the argument has broadcast and rebroadcast options then data are publishing from all items _otherWindows array. Else calling callback functions of the _listeners array items with message payload.

<sup>used in:</sup>        
<sup>src/creative-toolkit/controllers/message_man.js - tagjs</sup>          


## 📑 FILE: log.js


### 🥒track(eventName, params = {}, options = {})
Track an event to Verve's Event Service.
This function mostly used in hooligan. For example in hooligan tags/daa.tag, 
here tracked "disclose" event and passing to params redirectUrl and object- "daa", then track function publishing "track" event with data and it's catching in tagjs controllers/bases/ad_base.js when it is subscriing to track and using handleTrack method and by passing argument it'is firing pixel. As ad_base is the base of all ads, then all ads are subscribing to this event.
Track function is used in following files for the same purpose

example
```javascript
ct.log.track('cta_tap');
ct.log.track('cta_swipe', {o: slideNumber});
```

 <sup>used in:</sup>   
 <sup>in_some_creative/scroll.js - National_Ad_Custom</sup>  
 <sup>in_some_creative/panel.js - National_Ad_Custom</sup>  


 <sup>tags/canopy.tag- hooligan</sup>       
 <sup>tags/click-tracker.tag- hooligan</sup>          
 <sup>tags/daa.tag- hooligan</sup>          
 <sup>tags/mapbox-direction.tag- hooligan</sup>  
 <sup>tags/verve-video.tag- hooligan</sup>  






## 📑 FILE: query.js

### 🥒encode(obj = {})
Flattens and then builds a query string from an object. Supports nested objects and objects with arrays as values.
Using for getting url params and handle events. For example in tagjs lib/event_factory.js `_buildVerveEventUrl(data)` function or in the thagjs controllers/app_expandable_ad.js `handleClick()` we are encoding expandedParams and using for creating `<a>` element with url (where is the encoded params) and dispatching event. In the following files it used for the same purpose.

example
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

<sup>used in:</sup>        
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>          
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>          

<sup>src/tagjs/controllers/bases/expandable_ad_base.js - tagjs</sup>          
<sup>src/tagjs/controllers/bases/interstitial_ad_base.js - tagjs</sup>          
<sup>src/tagjs/lib/event_factory.js - tagjs</sup>          


### 🥒decode(str)
Builds an object from a query string. Unfortunately, this does not support query strings with arrays as values (third example for `ct.query.encode`), as there is no way to differentiate the key when building an object.
When we are passing some params to url, we have some information in these params and for executing them we use `decode(str)` for example in tagjs creative-toolkit/features.js we decoding the params and getting info about device type, mraid support, ad choice requires...

example
```javascript
var basicQuery = 'foo=bar&kanye=west';
var nestedQuery = 'foo=bar&artists[kanye]=west&artists[justin]=beiber';

ct.query.decode(basicQuery); // {foo: 'bar', kanye: 'west'}
ct.query.decode(nestedQuery); // {foo: "bar", artists[kanye]: "west", artists[justin]: "beiber"}
```

<sup>used in:</sup>        
<sup>src/creative-toolkit/features.js - tagjs</sup>          
<sup>src/creative-toolkit/util.js - tagjs</sup>          
<sup>config.js - hooligan</sup>              


### 🥝_flatten
Flattens object.
`_flatten()` uses here for right encoding. 

Example
```javascript
var obj = {foo: {bar: {kanye: 'west'}}};
obj = this._flatten(obj); //  'foo[bar][kanye]': 'west'
```

<sup>used in:</sup>  
<sup>src/creative-toolkit/query.js - tagjs</sup>      


## 📑 FILE: url.js


### 🥒parse(urlString)
Wraps are given URL with an interface to query many different properties.
It is use in tagjs tagjs/util.js `configParams()`. 

example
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

<sup>used in:</sup>        
<sup>src/tagjs/util.js - tagjs</sup>                       
 

### 🥒chain(urls)
Chaining urls. Used in tagjs tagjs/lib/event_factory.js in _buildUrlChain(urls). TODO

example
```javascript
var chainedUrls = ct.url.chain(['https://google.com?url=', 'https://papajohns.com']);
// https%3A%2F%2Fgoogle.com%3Furl%3Dhttps%3A%2F%2Fpapajohns.com
```

<sup>used in:</sup>  _  
<sup>src/tagjs/lib/event_factory.js - tagjs</sup>          


## 📑 FILE: util.js

### 🥒isObject(obj)
Determine if a given value is an object. Returns a boolean.
Used in tagjs creative-toolkit/dom.js in `style()` function for determining second argument object or no. And here in the `extend(obj)` function for the same purpose.

example
```javascript
ct.util.isObject({}); // true
ct.util.isObject([1, 2]); // false
ct.util.isObject('foo'); // false
```

<sup>used in:</sup>        
<sup>src/tagjs/dom.js - tagjs</sup>          
<sup>src/tagjs/util.js - tagjs</sup>          


### 🥒isArray(arg)
Determine if a given value is an array. Returns a boolean

example
```javascript
ct.util.isObject([1, 2]); // true
ct.util.isObject({}); // false
ct.util.isObject('foo'); // false
```

<sup>used in:</sup>     
<sup>_tags/canopy.tag - hooligan</sup>  
<sup>_tags/mapbox.tag - hooligan</sup>  
<sup>src/creative-toolkit/dom.js - tagjs</sup>  
<sup>src/creative-toolkit/query.js - tagjs</sup>  
<sup>src/creative-toolkit/util.js - tagjs</sup>  
<sup>src/creative-toolkit/window_bridge.js - tagjs</sup>  


### 🥒extend(obj)
Extend an object with another object. Takes infinite objects as arguments. Supports nested objects. The function should extend the base object with key values from source objects and override values in the base with values from the sources.
Using only in tagjs project for extending objects in following files.

example
```javascript
ct.util.extend({}, {foo: 'bar'}); // {foo: 'bar'}
ct.util.extend({foo: 'bar'}, {kanye: 'west'}); // {foo: 'bar', kanye: 'west'}
ct.util.extend({}, {foo: 'bar'}, {kanye: 'west'}); // {foo: 'bar', kanye: 'west'}
```


<sup>used in:</sup>        
<sup>_mapbox-gljs.js - hooligan</sup>              

<sup>src/creative-toolkit/log.js - tagjs</sup>          
<sup>src/tagjs/controllers/bases/ad_base.js - tagjs</sup>          
<sup>src/tagjs/controllers/bases/interstitial_ad_base.js - tagjs</sup>          
<sup>src/tagjs/lib/logger.js - tagjs</sup>          
<sup>src/tagjs/models/config.js - tagjs</sup>          
<sup>src/tagjs/views/creative_tag.js - tagjs</sup>          


## 📑 FILE: entry.js
Here we are importing `expose-loader` and making `ct` object global.
The `expose-loader` allows exposing a module (in whole or in part) to a global object (self, window, and global).
		


## 📑 FILE: location.js
This function is requesting user location from the window.navigator.geolocation.getCurrentPosition, but it is never used.



## 📑 FILE: messages.js
TODO
Here we are auto-registering windows that we receive messages from to support creatives display within iframes (sometimes the tag and expanded panels are in different windows)



## 📑 FILE: version.js
For assigning the current version.



## 📑 FILE: features.js
Decoding the creative's `location.hash` we can get a lot of info about the creative. When this hash info is passing here we will talk in the second section. But now we can see here that from the location we are creating the most essential features object, where we are saving info about device type, info about mraid support, ad choices, and native close. 

Used in tagjs controllers/factories/ad_factory.js in function `_useMraid(appmw)` for getting info about supporting mraid and select correct controller, but here hardcoded be falsy for mraid ://.

Features using in ad_base.js controller for passing info in env field about device type(IOS or Android), mraid support, creative runs in verve sdk or no, and is preview or no.

We can find usage in hooligan also. 
In config.js `refreshLocation()` for android some versions (< 3.3.6) getting location works differently and function isIOS helps us to get correct device type. 
Some tags use helpful functions of the `features` object.
In the tilt.tag. That is unused tag.
In the daa.tag for `requiresAdChoices`(display DAA tag or not).
In the close-button.tag for features.nativeClose, if there are native close then creative should not show close button.
In the canopy.tag for `transformTouchIgnoreZones(function)`. There are some differences between Android and IOS sizes and function isIOS helps us to get correct calculations.
And in creatives scroll.js file in `getWindowScroll()` function.



## 📑 FILE: index.js
Importing and exporting all data. When you change something here, please be sure that calling `ct` will not be changed, because the global object ‘`ct`’ using in the hooligan, creatives, and maybe some other projects :)
