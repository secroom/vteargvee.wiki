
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
{x: 0.15, poi: 9089312, lat: "40.737", long: "-73.992", lacc: 50, …}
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
