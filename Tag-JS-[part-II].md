
# 🥅 Controllers

## 📑 FILE: controllers/bases/ad_base.js

The base of creatives. Main controller in the MVC pattern.


### 🍊constructor(options={})  

Logging options -   

```json  
config:
adnetId: "42"
appmw: "mw"
bannerUrl: "./banner.html"
creativeId: "42"
creativeParams:
landingPageUrl: ""
segmentId: ""
variant: ""
__proto__: Object
expandedUrl: "https://tags-prod.vrvm.com/tags//expanded.html?tagjs_version=1.6.0"
flightId: "42"
height: "50"
latitude: "33.1308002"
longitude: "-117.3205237"
panelUrl: "./panel.html"
requestId: "42"
trackBase: "https%3A%2F%2Fgo.vrvm.com%2Ft%3Ff%3D42%26c%3D42%26r%3D42%26adnet%3D42%26paid%3D42%26poid%3D42%26ui%3D42%26uis%3D42"
trackClick: ""
trackImp: ""
transition: "fade"
type: "expandable"
width: "320"
__proto__: Object
tagElement: div.vrvWrap
```  

The fields are - 

```javascript
this.config = new Config(options.config);
this.env = {
      isIOS: features.isIOS,
      isAndroid: features.isAndroid,
      mraid: features.mraid,
      vrvsdk: Boolean(window.vrvsdk),
      isPreview: Boolean(this.config.param('isCreativePreview'))
    };
this.scope = {
      window: this.belongsToFriendlyIframe() ? parent : window
    };
this.timer = new Timer();
this.pulseTimer = new Timer();
this.logger = new Logger
(util.extend(this.config.eventParams(),this.env), this.timer, 
this.pulseTimer);
this.messageMan = new MessageMan({rebroadcast: true});
this.tagElement = options.tagElement || document.body;

util.extend(AdBase.prototype, windowBridge);
```


Subscribing to  
`click`,  
`track`,  
`windowEvent`,  
`bindEvent`,  
`query`,  
`visibility`,  
`subscribeWindowBridge`  
from `window_bridge.js`

If we have `hbt` or `pul` in params then we are setting up in `setOffset` and starting timer.
If our creative running in verve `sdk` then we are registering creative. TODO  why ???

### 🥒destruct()
The regular destruct method.  
    
```javascript
    this.unSubscribeVisibility();
    this.unsubscribeWindowBridge();
    this.config.destruct();
    this.config = null;
    this.logger.destruct();
    this.logger = null;
    this.messageMan.destruct();
    this.messageMan = null;
    this.tagElement = null;
```

<sup>used in:</sup>  
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/app_interstitia_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_interstitial_ad.js - tagjs</sup>  


### 🥒logCreativeId(results, ctg)  
Logging registration details if our creative runned in the `verve sdk`.  


### 🥒belongsToFriendlyIframe()  
Checking existence of ‘`friendly_iframe`’ string in `window.location.pathname`.
This function for filling the `this.scope` field - if the `this.belongsToFriendlyIframe()` returns `true`, then our scope will be **parent** window else the **current** window.
[Learn more](https://developer.mozilla.org/en-US/docs/Web/API/Window/parent)  

### 🥒trackImp()
Calling the `this.logger.trackPixel("imp")`;
Calling from `handleImp()`;  


### 🥒trackClick() 
Calling the `this.logger.trackPixel("click")`;
Calling from `handleClick()`;  


### 🥒handleImp()  
Calling `this.trackImp();`
Calling `handleImp` on loading banner frame.
<sup>used in:</sup>  
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/app_interstitia_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_interstitial_ad.js - tagjs</sup>  



### 🥒handleClick()   
Calling `this.trackClick();`.
We are subscribing to the ‘click’ event in a constructor for triggering clicks.
`this.messageMan.subscribe("click", this.handleClick.bind(this));`
Learn more about messageMan.

used in:
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>  


### 🥒handleTrack(notification)  
Logging notification  
Tapping to the banner’s `daa` element

```json
{
  eventName: ‘disclose’, 
  redirectUrl: ‘https://www.verve.com/optout/’, 
  o: ‘daa’
}
```

If we have `eventName`, `redirectUrl`, and `type` we are taking from notification and if we have `redirectUrl` or `type` is `redirect`
We are calling 
`this.logger.trackChain(eventName, notification, redirectUrl || '');`
`else this.logger.trackPixel(eventName, notification);`



### 🥒handleWindowEvent(data)
TODO


### 🥒handleBindEvent(data)
TODO


### 🥒handleQuery(data)
TODO


### 🥒handleVisibility(state)
Publishing `'visibilityChange'` with current state.  
Read more in visibility.js




## 📑 FILE: controllers/bases/expandable_ad_base.js


### 🍊constructor(options = {})
`super(options)`

Logging the options in expandable creative  

```javascript
config:
adnetId: "42"
appmw: "mw"
bannerUrl: "./banner.html"
creativeId: "42"
creativeParams:
landingPageUrl: ""
segmentId: ""
variant: ""
__proto__: Object
expandedUrl: "https://tags-prod.vrvm.com/tags//expanded.html?tagjs_version=1.6.0"
flightId: "42"
height: "50"
latitude: "33.1308002"
longitude: "-117.3205237"
panelUrl: "./panel.html"
requestId: "42"
trackBase: "https%3A%2F%2Fgo.vrvm.com%2Ft%3Ff%3D42%26c%3D42%26r%3D42%26adnet%3D42%26paid%3D42%26poid%3D42%26ui%3D42%26uis%3D42"
trackClick: ""
trackImp: ""
transition: "fade"
type: "expandable"
width: "320"
__proto__: Object
tagElement: div.vrvWrap
```

Subscribing to `close`, `resizeBanner`, and `restoreBannerSize`.


### 🥒handleClose()  
Published by the creative when the close button is clicked in a panel.

<sup>used in:</sup>  
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/bases/expandable_ad_base.js - tagjs</sup>  
<sup>src/tagjs/controllers/bases/interstitial_ad_base.js - tagjs</sup>  




### 🥒chandleLocation()  
Find in used files :))
<sup>used in:</sup>  
<sup>src/tagjs/controllers/mraid_banner_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/bases/expandable_ad_base.js - tagjs</sup>  
<sup>src/tagjs/controllers/bases/interstitial_ad_base.js - tagjs</sup>  
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>  



### 🥒handleResize(data) 

Especially useful for `MRAID` resizing. `resizeBanner` takes a `width` and `height` parameter, and sets the banner iframe width and height properties. `restoreBannerSize` restores the banner to its initial dimensions. 

Usage:

```javascript
ct.messages.publish("resizeBanner", {
  width: "100%",
  height: "100%",
});
```

```javascript
ct.messages.publish("restoreBannerSize");
```

We can log data running canopy creative (more about canopy TODO:AREV)
Logging data
`"100%" //  width`  
`"100%" //  height`

`handleResize` is called at the first when the canopy banner is loading, then if we tapping on canopy close button `handleRestoreSize()`.  

<sup>used in:</sup>
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>



### 🥒handleRestoreSize()  
Also using canopy and calling when we are tapping on the canopy close button.  
Here we are giving usually `100% width` and `50px height`. 
Read more in handleResize(data).  

<sup>used in:</sup>  
<sup>src/tagjs/controllers/banner_ad.js - tagjs</sup>  


### 🥒🥒bannerLocation(notification) && expandedLocation(notification)  

Logging notification in expandable canopy creative.

At the first, when `panel.js` have not called `refreshLocation`, we have not `lacc` & `la` ->   
here fired `imp_poi` `(trackPixel(eventName, params))`. 

```javascript
lat: 40.736
long: -73.9894
poi: 9089312
x: 0.15
```

Logging eventName and params - 
imp_poi
Object

```javascript
cpv: "1.6.0"
hbt: 2
lat: 33.1785
long: -117.3301
poi: 9090937
x: 3.34
```


Then we are calling `refreshLocation` and getting 

```javascript
cpv: "1.6.0"
hbt: 1
la: 1614022711391
lacc: 50
lat: "40.737"
long: "-73.992"
poi: 9089312
x: 0.15
```

Logging eventName and params - 

refresh
```javascript
{x: 0.15, poi: 9089312, lat: "40.737", long: "-73.992", lacc: 50, ...}
cpv: "1.6.0"
hbt: 16
la: 1614022727349
lacc: 50
lat: "40.737"
long: "-73.992"
poi: 9089312
x: 0.15
```

Please notice conditions are different, in the banner 
`(notification.lacc || notification.la)`, and if it is false we are tracking pixel with imp_poi event name.
In the panel
`(!notification.lacc || !notification.la)`, and if it is false we are tracking pixel with refresh event name.

TODO  why we need track ‘refresh’ event
[Learn more](https://www.google.com/url?q=https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1119849452/Request%2BParameters&sa=D&source=editors&ust=1616669824158000&usg=AOvVaw0FWaSc6yMj_nrtQaoCHr5Q)  




### 🥒buildBannerFrame()  
Here we are creating href and hashString.

Logging href which is `this.config.param('bannerUrl')` in interstitial creative with variant - hello
About variants TODO
`./banner.html?variant=orange`


Logging the hashString which is 

`ct.query.encode(this.config.creativeParams()) + "&DAA=true"`  

in interstitial creative with variant - hello
About variants TODO

`creativeParams[variant]=&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Ff%253D42%2526c%253D42%2526r%253D42%2526adnet%253D42%2526paid%253D42%2526poid%253D42%2526ui%253D42%2526uis%253D42&appmw=mw&latitude=33.1308002&longitude=-117.3205237&flightId=42&creativeId=42&requestId=42&adnetId=42&width=320&height=50&DAA=true`


Returning CreativeTag instance passing object with src key and joining string of hash and hashString.

```javascript
new CreativeTag({
      src: [href, hashString].join('#')}) ...
```
Creative tag is making iframe element and pushing in corresponding parent element(element we are giving in demo.html - creatives)



### 🥒buildExpandedFrame()  
Here we are creating `href` and `hashString`.

Logging href which is `this.config.param('panelUrl')` in interstitial creative with variant - hello
About variants TODO
`./panel.html?variant=orange`


Logging the hashString which is 
`ct.query.encode(this.config.creativeParams()) + "&DAA=true"`  

in interstitial creative with variant - hello
About variants TODO

`creativeParams[variant]=orange&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Ff%253D42%2526c%253D42%2526r%253D42%2526adnet%253D42%2526paid%253D42%2526poid%253D42%2526ui%253D42%2526uis%253D42&appmw=mw&latitude=33.1308002&longitude=-117.3205237&flightId=42&creativeId=42&requestId=42&adnetId=42&width=320&height=50&DAA=false`


Returning `CreativeTag` instance passing object with src key and joining string of hash and hashString.


```javascript
new CreativeTagExpanded({
      src: [href, hashString].join('#')}) ...
```

Creative tag is making iframe element and pushing in corresponding parent element(element we are giving in demo.html - creatives)




## 📑 FILE: controllers/bases/interstitial_ad_base.js

### 🍊constructor(options = {})
`super(options)`

Logging the options in interstitial creative  

config:
```json
adnetId: "42"
appmw: "mw"
creativeId: "42"
creativeParams:
landingPageUrl: ""
segmentId: ""
variant: ""
__proto__: Object
flightId: "42"
height: "1"
latitude: "33.1308002"
longitude: "-117.3205237"
panelUrl: "./panel.html"
requestId: "42"
trackBase: "https%3A%2F%2Fgo.vrvm.com%2Ft%3Ff%3D42%26c%3D42%26r%3D42%26adnet%3D42%26paid%3D42%26poid%3D42%26ui%3D42%26uis%3D42"
trackClick: ""
trackImp: ""
transition: "fade"
type: "interstitial"
width: "1"
__proto__: Object
tagElement: div.vrvWrap 
```

Subscribing to location and close.

Calling `this.logger.destruct();` TODO why

```javascript
this.logger = new Logger(ct.util.extend(this.config.eventParams(),
{implyClickOnCta: true}, TODO why
this.env), 
this.timer, 
this.pulseTimer);
```


### 🥒buildInterstitialFrame()  
 
Here we are creating href and hashString.  

Logging href which is `this.config.param('panelUrl')` in interstitial creative with variant - hello
About variants TODO
`./panel.html?variant=hello`


Logging the hashString which is 
`ct.query.encode(this.config.creativeParams()) + "&DAA=true"`  
in interstitial creative with variant - hello  
About variants TODO  
`creativeParams[variant]=hello&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Ff%253D42%2526c%253D42%2526r%253D42%2526adnet%253D42%2526paid%253D42%2526poid%253D42%2526ui%253D42%2526uis%253D42&appmw=mw&latitude=33.1308002&longitude=-117.3205237&flightId=42&creativeId=42&requestId=42&adnetId=42&width=1&height=1&DAA=true`


Returning CreativeTagExpanded instance passing object with src key and joining string of hash and hashString.

```javascript
new CreativeTagExpanded({
      src: [href, hashString].join('#')})
```


### 🥒handleLocation(notification)
Published by the creative in response to location data. Use this in response to a successful VLS call, or when you receive a user's location. The actual event that is tracked is dependent on the context. For example, location events that include `lacc` and `la` are tracked as `refresh` events.

TODO
??????
```javascript
if (notification.lacc && notification.la) {
      this.logger.trackPixel('refresh', notification);
    } else {
      this.logger.trackPixel('imp_poi', notification);
    }
}
```

### 🥒handleClose()  
Empty




## 📑 FILE: factories/ad_factory.js

### 🥒makeAd(tagElement = document.body, options = {})  
The most interesting function in all tag.js project(using factory pattern). At the first go to the creative and check the demo.html. From there starting work tag.js, we are calling the makeAd with our creative params.

Logging params in expandable banner

Options --
```json
adnetId: "42"
appmw: "mw"
bannerUrl: "./banner.html"
creativeId: "42"
creativeParams:
landingPageUrl: ""
segmentId: ""
variant: ""
__proto__: Object
expandedUrl: "https://tags-prod.vrvm.com/tags//expanded.html?tagjs_version=1.6.0"
flightId: "42"
height: "50"
latitude: "33.1308002"
longitude: "-117.3205237"
panelUrl: "./panel.html"
requestId: "42"
trackBase: "https%3A%2F%2Fgo.vrvm.com%2Ft%3Ff%3D42%26c%3D42%26r%3D42%26adnet%3D42%26paid%3D42%26poid%3D42%26ui%3D42%26uis%3D42"
trackClick: ""
trackImp: ""
transition: "fade"
type: "expandable"
width: "320"
tagElement
<div class=”vrvWrap” style=”width: 100%; height: 100%”>...</div>
```  

Here we are choosing controller by creative type (banner, interstitial, expandable), by environment (app, mobile web or mraid type(hardcoded - false)).
TODO  why mraid is hardcoded false.  



## 📑 FILE: controllers/mobile_web_expandable.js

### 🍊constructor(options = {})
Fields

```javascript
    this.bannerFrame = this.buildBannerFrame();
    this.expandedFrame = this.buildExpandedFrame();
```

Appending banner to `this.tagElement` (comping from demo.html) -- 

```html
<div class=’vrvWrap’ style=’width: 100%; height: 100%’>...</div>
```

Appending panel to  
`tag.util.expandedTarget()` -- 

```html
<body style=’margin: 0; padding: 0’>...</body>
```

`this.expandedFrame.hide();`


Registering windows 
Learn more
	
```javascript
this.messageMan.registerWindow(this.bannerFrame.window());
this.messageMan.registerWindow(this.expandedFrame.window());
```

Subscribing to ‘`location`’ for banner and expandable

```javascript
    this.bannerFrame.el.onload = () => {
      this.messageMan.registerWindow(this.bannerFrame.window());
      this.handleImp();
      this.messageMan.publish("env", this.env);
    };

    this.expandedFrame.el.onload = () => {
      this.messageMan.registerWindow(this.expandedFrame.window());
      this.messageMan.publish("env", this.env);
    };
```


On banner and expandable frames load we are publishing ‘`env`’ with 

```json
isAndroid: false
isIOS: false
isPreview: false
mraid: true
vrvsdk: true
```

Object, and only on banner load handling `imression` (imp)


### 🥒destruct()

```json
    this.enableParentScroll();
    this.bannerFrame.el.onload = null;
    this.bannerFrame.destruct();
    this.bannerFrame = null;
    this.expandedFrame.el.onload = null;
    this.expandedFrame.destruct();
    this.expandedFrame = null;
    super.destruct();
```

### 🥒🥒bannerLocation(notification) && expandedLocation(notification) 
Read more 


### 🥒handleClick()
Animating “`in`” with transition expanded frame.  
Publishing “`show`” message.  


Message name: ``show``  
TODO   I can't find the subscription to show  


Notifies the creative that the panel is loaded and in view. Subscribe to this message to ensure your code is only executed after the panel is in view, such as prompting for user location or requesting Google Maps.  

Tracking click with `trackClick`  
`snapShotParentStyles();`  
`preventParentScroll();`  



### 🥒handleClose()
enableParentScroll();
Animating ”out” with transition expanded frame

### 🥒preventParentScroll()  
TODO  


### 🥒enableParentScroll()  
TODO  


snapShotParentStyles()  
TODO  





## 📑 FILE: controllers/mobile_web_interstitial.js

### 🍊constructor(options = {})
Fields
```javascript
this.interstitialFrame = this.buildInterstitialFrame();
this.expandedFrame.hide();
```

TODO why here 2 onload ??????

```javascript
this.interstitialFrame.el.onload = () => {
      this.showInterstitial();
    };
```

Appending panel to `tag.util.expandedTarget()` -- 

```html
<body style=’margin: 0; padding: 0’>...</body>
```

Registering windows 
Learn more
	
`this.messageMan.registerWindow(this.interstitialFrame.window());`

 
```javascript
this.interstitialFrame.el.onload = () => {
  this.showInterstitial();
  this.messageMan.publish("env", this.env);
};
```


On banner and expandable frames load we are publishing ‘`env`’ with

```json 
isAndroid: false
isIOS: false
isPreview: false
mraid: true
vrvsdk: true
```

Object, and only on banner load handling `impression`.


### 🥒destruct()
```javascript
    this.enableParentScroll();
    this.interstitialFrame.el.onload = null;
    this.interstitialFrame.destruct();
    this.interstitialFrame = null;
    super.destruct();

    if (this.inFriendlyFrame()) {
      this.removeFriendlyFrame();
    }
```

### 🥒showInterstitial()
Animating “`in`” with transition expanded frame.
Publishing “`show`” message.


Message name: `show` TODO   I can't find the subscription to show

Notifies the creative that the panel is loaded and in view. Subscribe to this message to ensure your code is only executed after the panel is in view, such as prompting for user location or requesting Google Maps.

Tracking impression with `handleImp()`
`snapShotParentStyles();`
`preventParentScroll();`



### 🥒handleClose()  
Animating ”out” with transition expanded frame.  
And destructing.   

### 🥒inFriendlyFrame()   
TODO. 

### 🥒removeFriendlyFrame()  
TODO. 


### 🥒preventParentScroll()  
TODO. 


### 🥒enableParentScroll()   
TODO. 


### 🥒snapShotParentStyles()  
TODO. 



## 📑 FILE: controllers/banner_ad.js

### 🍊constructor(options = {})

config:
```javascript
adnetId: "54"
appmw: "app"
bannerUrl: "https://ad.vrvm.com/creative/custom/test/examples/banner_ad/banner.html"
creativeId: "2916071"
creativeParams:
segmentId: ""
variant: ""
__proto__: Object
dfpUrl: ""
flightId: "0"
height: "50"
latitude: "40.72"
longitude: "-73.99"
redirectUrl: ""
requestId: "000000b0603776db85f893c08c74f918"
trackBase: "https%3A%2F%2Fgo.vrvm.com%2Ft%3Fc%3D2916071%26f%3D0%26adnet%3D54%26paid%3D4279%26poid%3D38%26r%3D000000b0603776db85f893c08c74f918%26ui%3D0fb3d3f3-be83-4db0-9cef-c0b2dc9bda3e%26uis%3Dg%26countryCode%3DUS"
trackClick: ""
trackImp: ""
type: "banner"
width: "320"
__proto__: Object
tagElement: div.vrvWrap
```


Here you can get more options because this creative was already published. 

Making fields     
`this.setupSubscriptions = this.setupSubscriptions.bind(this);`
`this.setupBannerFrame = this.setupBannerFrame.bind(this);`

Calling this two methods 
`this.setupBannerFrame();`
`this.setupSubscriptions();`



Appending to `tagElement` (`<div class="vrvWrap" style=”width: 100%; height: 100%;”></div`>)

Subscribing to `resizeBanner` && `restoreBannerSize`




### 🥒destruct()

```javascript
    this.bannerFrame.el.onload = null;
    this.bannerFrame.destruct();
    this.bannerFrame = null;
    super.destruct();
```


### 🥒handleLocation(notification)

Logging notification
```json
cpv: "1.6.0"
hbt: 3
lat: 40.7185
long: -73.9876
poi: 9089311
x: 0.16
```
Tracking pixel via trackPixel 
This function is called from setupSubscibtion, subscribing to ‘location’


### 🥒handleResize(data)
Logging data
```json
height: "100%"
width: "100%"
```
Working for canopy banner only when baner is loading 


### 🥒handleRestoreSize()
Working only for canopy banner and calling when we are collapsing canopy or automatically it is collapsed. 


### 🥒setupBannerFrame()
`this.bannerFrame = this.buildBannerFrame();`  
On load registering bannerFrame window, handling `impression`  
Publishing  ’`env`’ event name, with env TODO  

### 🥒setupSubscriptions()  
Registering bannerFrame window :// second time ://  
And subscribing to location - handleLocation.  



### 🥒buildBannerFrame()
Logging href 
https://ad.vrvm.com/creative/custom/test/examples/banner_ad/banner.html



Logging `this.config.param("bannerUrl")`  
`https://ad.vrvm.com/creative/custom/test/examples/banner_ad/banner.html`  


Logging hashString  

`creativeParams[variant]=&creativeParams[segmentId]=&width=320&height=50&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Fc%253D2916071%2526f%253D0%2526adnet%253D54%2526paid%253D4279%2526poid%253D38%2526r%253D000000d46037848e6ffa8e9529d8cd15%2526ui%253D0fb3d3f3-be83-4db0-9cef-c0b2dc9bda3e%2526uis%253Dg%2526countryCode%253DUS&appmw=app&latitude=40.72&longitude=-73.99&flightId=0&creativeId=2916071&requestId=000000d46037848e6ffa8e9529d8cd15&adnetId=54&DAA=true`

Returning a new Creative Tag with href, hashString, verve-creative-banner class name, config’s height and 100% width.  



### 🥒handleClick()
Chaining new invent with click name and notification.trackClick || this.config.param('redirectUrl').




## 📑 FILE: controllers/app_expandable_ad.js


### 🍊constructor(options = {})

The field are 
```javascript
    this.handleClick = this.handleClick.bind(this);
    this.handleClose = this.handleClose.bind(this);

    this.setupBannerFrame = this.setupBannerFrame.bind(this);
    this.setupExpandedFrame = this.setupExpandedFrame.bind(this);
```

TODO  
I can’t understand difference between `this.config.param(‘expanded’)` and `else`  
:/// because banner creatives are not created by `this controller`. 
By the way if it is true. 
`this.setupExpandedFrame();`  
Subscribing to location, registering expandedFrame and appending to `tag.util.expandedTarget()`.  
And calling `this.expandedFrame.show()`. 

else we are setting up banner frame `this.setupBannerFrame()`;  
Subscribing to location, registering bannerFrame and appending to `this.tagElement`. 

### 🥒setupBannerFrame()
`this.bannerFrame = this.buildBannerFrame();`
On bannerFrame load registering window, handling impression and publishing ‘`env`’ event TODO ‘`env`’.





### 🥒setupExpandedFrame()
`this.expandedFrame = this.buildExpandedFrame();`
On expandedFrame load registering expandedFrame window, Publishing ‘`show`’ and ‘`env`’  TODO ‘`env`’.



### 🥒destruct()

```javascript
    if (this.bannerFrame) {
      this.bannerFrame.el.onload = null;
      this.bannerFrame.destruct();
      this.bannerFrame = null;
    }
    if (this.expandedFrame) {
      this.expandedFrame.el.onload = null;
      this.expandedFrame.destruct();
      this.expandedFrame = null;
    }
    super.destruct();
```



### 🥒handleClick()

Click to banner -- 
tracking click and creating expandedUrl `https://tags-prod.vrvm.com/tags/d1qo7E/expanded.html?tagjs_version=1.6.0#creativeParams[variant]=&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackImp=&trackClick=&type=expandable&width=320&height=50&bannerUrl=https%3A%2F%2Fad.vrvm.com%2Fcreative%2Fcustom%2Ftest%2Fexamples%2Fexpandable_ad%2Fbanner.html&panelUrl=https%3A%2F%2Fad.vrvm.com%2Fcreative%2Fcustom%2Ftest%2Fexamples%2Fexpandable_ad%2Fpanel.html&expandedUrl=https%3A%2F%2Ftags-prod.vrvm.com%2Ftags%2Fd1qo7E%2Fexpanded.html%3Ftagjs_version%3D1.6.0&transition=fade&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Fc%253D2916073%2526f%253D0%2526adnet%253D54%2526paid%253D4279%2526poid%253D38%2526r%253D000002106037ba3a860f5bea50297032%2526ui%253D0fb3d3f3-be83-4db0-9cef-c0b2dc9bda3e%2526uis%253Dg%2526countryCode%253DUS&appmw=app&latitude=36.12&longitude=-115.14&flightId=0&creativeId=2916073&requestId=000002106037ba3a860f5bea50297032&adnetId=54&dfpUrl=&cpv=1.6.0&expanded=true&hbt=15&pul=0`.

Creating a element giving this link to href attribute and dispatching event



### 🥒handleClose()
`this.expandedFrame.hide();`



## 📑 FILE: controllers/app_interstitial_ad.js
### 🍊constructor(options = {})
`this.interstitialFrame = this.buildInterstitialFrame();`
Appending interstitialFrame to expandedTarget and registering window.

On load registering window, publishing ‘`show`’ and ‘`env`’
Handling impression.

### 🥒destruct()
this.interstitialFrame.el.onload = null;    
this.interstitialFrame.destruct();
this.interstitialFrame = null;
super.destruct();



## 📑 FILE: controllers/mraid_banner_ad.js
I can't test it because we have not received `mraid` creatives. Please find it in `ad_factory`, when we are choosing a controller for creative. Looking to the code you can notice that here we haven't event subscription in constructor `resizeBanner` and `restoreBanneSize`, and we are not appending to `tagElement` banner frame and in setupBannerAd that is same with usual banner `buildBannerFrame` method there is only missing `this.messageMan.registerWindow(this.bannerFrame.window())`;
line.  Other methods are the same.




## 📑 FILE: controllers/mraid_expandable_ad.js


## 📑 FILE: controllers/mraid_interstitial_ad.js





### 🥅 Views
## 📑 FILE: view/tag.js  

### 🍊constructor(name = 'div', attributes = {}, children = [])

```javascript
constructor(name = 'div', attributes = {}, children = []) {
    this.el = ct.dom.create(name, attributes, children);
  }
```

Logging 
Name -- iframe
Attributes -- 

```json
allow: "geolocation"
class: "verve-creative verve-creative-expanded"
height: "100%"
scrolling: "auto"
seamless: "seamless"
src: "./panel.html?variant=orange#creativeParams[variant]=orange&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Ff%253D42%2526c%253D42%2526r%253D42%2526adnet%253D42%2526paid%253D42%2526poid%253D42%2526ui%253D42%2526uis%253D42&appmw=mw&latitude=33.1308002&longitude=-117.3205237&flightId=42&creativeId=42&requestId=42&adnetId=42&width=320&height=50&DAA=false"
width: "100%"
```

Children -- `[]`

Here we are creating element with given attributes

And giving possibility with `ct` functions to: 
### 🥒destruct()

### 🥒hide()

### 🥒show()

### 🥒toggle()

### 🥒animateIn(transition = 'fade')

### 🥒animateOut(transition = 'fade')

### 🥒animate(transition = 'fade')
 
### 🥒appendTo(selector)



## 📑 FILE: view/iframe_tag.js

### 🍊constructor(options = {})
Calling super constructor with  ‘`iframe`’ -> creating iframe with following attributes
      
```json
      src: options.src,
      class: options.class,
      width: options.width,
      height: options.height,
      scrolling: options.scrolling,
      seamless: options.seamless,
      style: options.style,
      allow: options.allow,
```
window

Returning `this.el.contentWindow`.


## 📑 FILE: view/creative_tag.js
Calling super constructor with following attributes

```json
      src: options.src,
      class: (options.class ? `verve-creative ${options.class}` : 'verve-creative'),
      width: options.width,
      height: options.height,
      scrolling: options.scrolling || 'no',
      seamless: 'seamless',
      allow: 'geolocation',
      style: ct.util.extend({
        display: 'block',
        border: 'none',
        overflow: 'hidden',
        '-webkit-touch-callout': 'none',
        '-webkit-user-select': 'none'
      }, options.style)
```


## 📑 FILE: view/creative_tag_expanded.js
Calling super constructor with following attributes.

```json
src: options.src,
      class: 'verve-creative-expanded',
      width: '100%',
      height: '100%',
      scrolling: 'auto',
      allow: 'geolocation',
      style: {
        position: 'absolute',
        top: 0,
        left: 0,
        right: 0,
        bottom: 0,
        width: '100%',
        height: '100%',
        'z-index': 2147483647,
        '-webkit-overflow-scrolling': 'touch',
        'overflow-y': 'scroll'
      }
```