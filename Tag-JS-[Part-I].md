This is a second part of documentation tag.js repository. Here are creating our creatives.
In this folder we can find 5 files and 4 folders. Let's start from files.
The short workflow of tag.js you can find here.

##  📑 FILE: index.js
Importing and exporting all data. When you change something here, please be sure that calling `Verve` will not be changed, because the global object `Verve` is used in the hooligan, creatives, and maybe some other projects :)

##  📑 FILE: entry.js
Here we are importing expose-loader and making `Verve` object global.
The expose-loader allows to expose a module (in whole or in part) to global object (self, window and global).

##  📑 FILE: version.js
For assigning current version.

##  📑 FILE: config.js
Here we can find two arrays
VALID_EVENTS and 
PULSE_EVENTS where are all possible events that creative can have and trigger.


🏓 **'imp'**  
Formerly "adimp", this is an impression event. Any time a banner is rendered, the event tracker should fire this request. "Rendered" means that the creative actual rendered on a user's device.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API) 

🏓 **'imp_poi'**  
POI specific event. Originally the POI information was bundled with the imp event, but we've recently discovered that if VLS may not always return a timely response. The imp event will fire first and the imppoi will fire when we receive the VLS response. In the situation where VLS doesn't respond, an error event should be sent.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)

🏓 **'click'**  	
The first tap on the banner. Can lead to a landing page or an expanded panel. Expanded panels were known as "ExpandImp" but we should just consolidate this to a click.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)

🏓 **'cta_tap'**  
Call to action-tap. This describes a tap on a page but doesn't direct the user to an external location. The object will specify what was specifically tapped. In the example of a JCP creative, a user can tap the logo to change the brand they want to view. Each brand is a different object such as jcp, fiesta, or cosmo.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411524612/2013-05-01+Samsung+Project+J+-+Production+Page)  

🏓 **'cta_face'**  
When tapping FB Like button.   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411523907/2013-03-25+Firefly+Campaign+Production+Page)
  
🏓 **'cta_call'**  
Click cta_call, phone number should pop up like from cls response and cta_call event should be fired once.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1077018691/Tag+Builder+QA)  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)  

🏓 **'cta_cal'**  
When tapping on Add to Calendar button (Important: the calendar event should be dynamically created to match the month, day & time of the event shown on the panel - this is the first time we have done dynamic iCal file creation since there are about 50 individual calendar items needed).  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518028/2013-02-14+Cub+Cadet+Production+Page)   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)  

🏓 **'cta_map'**  
Click cta_map, should be redirected to map with address like from cls response, map is in the panel.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)  

🏓 **'refresh'**
This was formerly labeled as cta_refresh, however it was never user initiated. We removed the cta pre-fix to correctly capture the intent.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)    
[<sup>read comments</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518676/2013-05-20+MOCNI+Hot+n+Spicy+Production+Page)   

🏓 **'cta_tap_refresh'**  
Call to action-tap for user to update their location voluntarily. This event only fires when the user taps yes on the secondary OS prompt. For this event to fire-two taps have to occur-the tap to refresh voluntarily and the tap on the OS to use location. 
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)    
[<sup>read comments</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518676/2013-05-20+MOCNI+Hot+n+Spicy+Production+Page)  

🏓 **'cta_twit'**  
Event when tapping Twitter icon or on click to Twitter share. 
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518491/2012-01-21+McDonalds+MBO+5+for+5+Production+Page)   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1116568917/VLM+DataSphere+-+Production+Page)  

🏓 **'cta_lp'**  
Event firing when we clicking anywhere on the panel (landing page).  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518763/2013-05-13+USAA+Life+Sweeps+Production+Page)  

🏓 **'cta_video'**  
Call to action-tap to launch video. The cta_video – gets triggered any time video play() happens.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518033/2013-02-13+Wilson+Electronics+Production+Page)  
  
🏓 **'cta_swipe'**  
This event indicates the interaction when a use moves through a gallery. Each "swipe" is an interaction when they view the next picture/page/image.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)

🏓 **'cta_save_coupon'**  
Call to action-tap to save image / coupon. Optionally the object param can be used to specify what type of coupon was downloaded.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)  

🏓 **'cta_email'**
Call to action-tap to send e-mail. This event is sent regardless of a user entering their e-mail address or sending the client directly to the e-mail client.
  
🏓 **'video0'**  
Video start--  
The NEW video tracker is "play/pause-based", meaning you'll notice the video0 event ONLY if the video gets paused before playback reaches 25% duration.  
 
🏓 **'video25'**  
Video view through hits 25 percent.  

video0,25,50,75,100 – gets triggered ONLY when a pause event happens, and will report only the highest increment that has been reached.  
  
🏓 **'video50'**  
Video view through hits 50 percent.   

🏓 **'video75'**  
Video view through hits 75 percent. 
  
🏓 **'video100'**  
Video view through hits 100 percent.  

🏓 **'duration'**  
Pending Deprecation. (See heartbeat.) User duration on the page. Recorded in seconds.  
 
🏓 **'error'**  
Error event, indicates when something went wrong like a VLS timeout. A separate message field will indicate the description of the error.  

🏓 **'heartbeat'**  
Pending Implementation. Replaces "duration". Fires periodically at set intervals while the user is viewing the ad in an expanded state (expandable or interstitial). The intervals (in seconds) are: 2, 5, 10, 20, 30, 60, 300, and are sent via the elap query parameter (e.g., "e=heartbeat&elap=30").  

🏓 **'disclose'**  
Track when privacy or other disclosure related actions occur. Object describes privacy partner specifics (e.g., o=daa for Digital Advertising Alliance).  

🏓 **'cta_scroll_map'**  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1076199548/SDK+Integration+Test)
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1077051411/Foundry+Creative+Types)  


🏓 **'cta_swipe_poi'**  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1077051411/Foundry+Creative+Types) 

🏓🏓🏓🏓  
**'auto_video0'**   
**'auto_video25'**    
**'auto_video50'**   
**'auto_video75'**   
**'auto_video100'**   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EN/pages/1006833180/Smartrise+Video)   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1077051411/Foundry+Creative+Types)   
 
🏓 **'auto_panel_video100'**  
-TODO.   

🏓 **'auto_panel_video_75'**   
-TODO.  

🏓 **'auto_panel_video_50'**  
-TODO.  

🏓 **'auto_panel_video_25'**   
-TODO.  

🏓 **'auto_panel_video_0'**   
-TODO.   

🏓 **'auto_video100_loop'**   
-TODO.  

🏓 **'cta_mute'**  
User mutes video.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EN/pages/1006833180/Smartrise+Video) 

🏓 **'cta_unmute'**  
User unmutes video.  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EN/pages/1006833180/Smartrise+Video)

🏓🏓🏓🏓  
**'initial_scroll_quartile_0'**   
**'initial_scroll_quartile_25'**  
**'initial_scroll_quartile_50'**  
**'initial_scroll_quartile_75'**   
**'initial_scroll_quartile_100'**  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1077051411/Foundry+Creative+Types)   
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/VQA/pages/1077051418/National+QA+Process)

🏓 **'repeat_scroll_quartile_0'**   
-TODO.  

🏓 **'repeat_scroll_quartile_25'**  
-TODO.  

🏓 **'repeat_scroll_quartile_50'**  
-TODO.  

🏓 **'repeat_scroll_quartile_75'**   
-TODO. 
 
🏓 **'repeat_scroll_quartile_100'** 
-TODO.  
 
🏓 **'close_transparent_portion'**  
Fired both when the creative automatically collapses and when the user clicks the X (close) CTA
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/EN/pages/1006833180/Smartrise+Video)
 
🏓 **'cinemagraph'**  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518324/Creative+CTA)

🏓 **'cinemagraph_100'**  
[<sup>read here</sup>](https://pubnativegmbh.atlassian.net/wiki/spaces/adops/pages/1411518324/Creative+CTA) 

🏓 **'visibility:true'**  
Tells your JavaScript application if the page is visible to the user or in the background.  

🏓 **'visibility:false'**  
Tells your JavaScript application if the page is visible to the user or in the background.  

🏓 **'subscribe:visibility:failed'
-TODO.  



##  📑 FILE: util.js
There are 8 functions usefull functions. These functions only help us in tag.js project.


### 🥒currentScript()
Looking for current script on document and returning.  
    
<sup>used in:</sup>
<sup>src/tagjs/util.js - tagjs</sup>. 


### 🥒configParams()  
Getting the current script from currentScript function and parsing with ct.url.parse. Returning url search params in decoded format with ct.query.decode function.  
  
<sup>used in: --</sup>  


### 🥒expandedTarget()  
This function returns top.document.body via parentBody function.  

<sup>used in:</sup>  
<sup>src/tagjs/controllers/app_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/app_interstitia_adl.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mraid_interstitial_ad.js - tagjs</sup>  


### 🥒parentWindow()
This function returns top.window.  

<sup>used in:</sup>   
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  

### 🥒parentDocument()  
This function returns top.document.  

<sup>used in:</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  


### 🥒body()
This function returns a document body.  

<sup>used in:</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/lib/logger.js - tagjs</sup>  


### 🥒parentBody()  
This function returns top.document.body. 

<sup>used in:</sup>  
<sup>src/tagjs/controllers/mobile_web_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/controllers/mobile_web_interstitial_ad.js - tagjs</sup>  
<sup>src/tagjs/lib/logger.js - tagjs</sup>  

### 🥒decode(str)
Returning a given string across  ct.query.decode function.  

<sup>used in:--</sup>  



##  📑 FILE: lib/event_factory.js

### 🥝_buildVerveEventUrl(data)
Here we are preparing our url for triggering events. Logging the data argument we are getting in creative’s browser window this data -

When creative appears  
```json
baseUrl: "https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42"
eventName: "imp"
eventParams: {cpv: "1.6.0", hbt: 0}
```

Clicking on banner. 
```json
baseUrl: "https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42"
eventName: "click"
eventParams: {cpv: "1.6.0", hbt: 72, pul: 0}
```

Scrolling to map. 
```json
baseUrl: "https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42"
eventName: "cta_scroll_map"
eventParams: {cpv: "1.6.0", hbt: 233, pul: 160}
```  
...  

All our actions are calling this function and passing data about action/event. All possible events you can find in config.js.  

Now we will figure out our function. After getting data we are starting to make our url. First of all we are going to concatenate the base url, event name, params, if we have (cpv: "1.6.0", hbt: 233, pul: 160), redirect url or track click with value u=
 
_baseUrl coming from creatives demo.html, after publishing creative we can get base url in_  
_`https://ads.verve.com/creatives/{creative_id}` or  `https://ads.verve.com/creatives/2848488` in finel tag tab,_
_'trackBase': '%%VTRACK_BASE%%',_
_that is mean that we must get it from macros via ad server_  

In the end we will have this url (params will be changed by event)
`https://go.vrvm.com/t?f=1&c=2&r=3&e=cta_lp&u=https%3A%2F%2Ftrackclick.com%26url%3D`  



### 🥝_reformatPhoneNumber(redirectUrl)

Here are two types - `tel:`  or `sms:` 
This function only formatting data.

Expecting format is  

`'tel:1-858-555-3555'`  
or without country code `'tel:858-555-3555'`  
or for sms `'sms:1-858-555-3555'`  
or without country code `'sms:858-555-3555'`  



### 🥝_buildUrlChain(urls)
This function using `ct.url.chain` function from creative-toolkit.  




### 🥒build(data)
This is the main function of the EventFactory object that is used to get our event urls and trigger events 😍😍😍.
Here an array that are filling with _buildVerveEventUrl(data) and if we have dfpUrl(TODO) then it is shifting in array. If the event is `cta_call` then the redirect url represented phone number and we are pushing with formatted type (`_reformatPhoneNumber(redirectUrl)`) and the same with `redirectUrl` and `trackClick(TODO)`. After all we are returning this array via `_buildUrlChain(urls)`.   
Example is 

`https://go.vrvm.com/t?f=42&c=42&r=42&adnet=42&paid=42&poid=42&ui=42&uis=42&e=cta_call&cpv=1.6.0&hbt=22&pul=11&u=tel%3A555-324-5678`

<sup>used in:</sup>
<sup>src/tagjs/lib/logger.js - tagjs</sup>



## 📑 FILE: lib/logger.js

### 🥝_isValidEvent(name, eventList = VALID_EVENTS)  

Logging the name we are getting event names by action.
E.g 
`imp`  
`imp_poi`  
`click`  
`cta_scroll_map`  
`cta_swipe_poi`  


And filtering with function `__in__`.  
Function returns true if event name matching to some item from `VALID_EVENTS`.  
If yes → we are returning `true`.  
If splitting name we get some array with > 1 length then we must check the existence of all events with `__in__` function, then return `true` or `false` depending on event names existence in `VALID_EVENTS`.


### 🥝_createClickEvent()
Creating event for ios and all types devices except IOS :D 


### 🥝_updateAnchor(href)
Updating an element href by argument.

### 🍊constructor(options = {}, timer = null, pulseTimer = null)

Logging -  

```json options -   
cpv: "1.6.0"
isAndroid: false
isIOS: false
isPreview: false  TODO
mraid: true
trackBase: "https%3A%2F%2Fgo.vrvm.com%2Ft%3Ff%3D42%26c%3D42%26r%3D42%26adnet%3D42%26paid%3D42%26poid%3D42%26ui%3D42%26uis%3D42"
trackClick: ""
trackImp: ""
vrvsdk: true ```  


timer -  
```json
{
  started: true, 
  offset: 0, 
  startTime: 1613665883130
}
```  

pulseTimer -  
```json
{
  started: false, 
  offset: 0
}
```  


If we have not `baseUrl` -- throw `"Must pass trackBase to Logger"`  

**params**  
```javascript 
this.baseUrl = decodeURIComponent(decodeURIComponent(options.trackBase));

if (options.dfpUrl) { this.dfpUrl = options.dfpUrl; }
this.timer = timer;
this.pulseTimer = pulseTimer;

this.ctaCount = 0;
this.implyClickOnCta = options.implyClickOnCta || false;
this.trackImp = options.trackImp || options.thirdPartyImp;
this.trackClick = options.trackClick || options.thirdPartyClick;
this.anchor = ct.dom.create('a');
this.options = options;
```  

Here we are appending `this.anchor` to `tag.util.body()`, if `options.isPreview` is `true` else to `tag.util` `parentBody()`. But I am logging isPreview in a banner and expandable and in these two cases it is false. It can be true only from `demo.html`. I hardcoded false to true in function and notice - 
**`isPreview` - `false`**  
`<a>` element is in the main html document  
**`isPreview` - `true`**  
`<a>` element is in nested iframe, where is  
There is also difference --  
if `isPreview` - `true`, then anchor tag have attribute `target="_blank"`  

```html 
<div id="app-nav"></div>
<div id="app"></div>
<div id="vrvWrapContainer"></div>
<a></a>
```


<sup>used in:</sup>  
<sup>src/tagjs/controllers/bases/ad_base.js - tagjs</sup>  
<sup>src/tagjs/controllers/bases/interstitial_ad_base.js - tagjs</sup>  




### 🥒defaultParams()  
The function is returning an object  `{cpv: tag.version}`.  
And if we have `this.timer` we are adding also `params.hbt = this.timer.getDuration()`.  




### 🥒destruct()  
Function is removing anchor tag via `ct.dom.remove`.
```javascript
This.anchor = null
```


### 🥒trackPixel(eventName, params = {})  
If event name is not matching to list of config file -- throw `"Invalid event name"`.   
Using `ct.util.extend` we are joining params with `this.defaultParams()`



**Logs Before calling the** `ct.util.extend`:  
At the first:   
Params: -- `{cpv: "1.6.0", hbt: 0}`  
defaultParams: --  `{cpv: "1.6.0", hbt: 0}`  

Then:
Params: -- `{cpv: "1.6.0", hbt: 1, lat: 33.1785, long: -117.3301, poi: 9090937, x: 3.34}`   
defaultParams: --  `{cpv: "1.6.0", hbt: 1}`  

Tapping on banner:  
Params: -- `{cpv: "1.6.0", hbt: 44, pul: 0}`  
defaultParams: --  `{cpv: "1.6.0", hbt: 44}`  


Then:  
Params: -- {cpv: "1.6.0", hbt: 52, pul: 8}`  
defaultParams: --  {cpv: "1.6.0", hbt: 52}`  

Tapping to the map slider:  
Params: -- {cpv: "1.6.0", hbt: 57, o: "poi2", pul: 14}`  
defaultParams: --  {cpv: "1.6.0", hbt: 57}`  
….  


Now we must add `pulseTimer`. But `pulseTimer` adding only if event name is matching with list of config’s `PULSE_EVENTS` and the event name is not `'visibility:false'`. Pulse timer starts after the first action/event on creative. Usually it is the click event on banner, when we want to open the expandable panel.  

Now, we are creating an data object with `eventName`,
```javascript
eventParams: params,
baseUrl: this.baseUrl
```  

-Please remember this object, because in the end of this function we must use.-

Then we test the cta string for a match in an event name and if yes we are increasing this.ctaCount by 1. But before that if our this.implyClickOnCta is true (TODO I don't know when it is true, because we don't have such as data in our options and there are by default value - false )  and our ctaCount is 0 we are changing event name on `click|${eventName}` and giving to our data, that we must remember.  


If our string is not contain `cta` but contain `imp` 😋😋😋 and moreover we have `trackImp`
We are firing impression by very interest way, we are making `Image` element with trackImp(this is url, and we are getting this from tag integration from `options.thirdPartyClick`) source and assigning our event to this url 🤗🤗.  

But if our string is not contain neither `cta` nor `imp` and not even `click`,,o noooo 

We are checking two things:  
If we have `dfpUrl` we are giving to our data, that we must remember -- `data.dfpUrl = this.url` :D 
(TODO) I don’t know for what it is and why we are using `dfpUrl`, but it must come from tag integration.
If we have a `trackClick` then we are firing image with track click url:

And in the end if our string is not contain neither `cta` nor `imp` and not even `click` we just firing an image with `EventFactory.build(data)`
source. Tadamm! the data here, in our magic build method :D yuhuuu


### 🥒trackChain(...events)
This function is called by ad_base, banner_ad.js ,mraid_banner_ad.js, mraid_expandable_ad.js, and mraid_interstitial_ad.js. 
The function is calling `this.trackRedirect(events)`;


### 🥒mraidTrackChain(...events)
This function is only called by mraid_expandable_ad.js and mraid_interstitial_ad.js. I can’t make creative with mraid support because in ad_factory we have 
  _useMraid(appmw) {
    // return appmw === 'app' && ct.features.mraid;
    return false;
  },
The function is calling this.trackRedirect(events, {mraid: true});


### 🥒trackRedirect(eventData, options)
LOGGING:
Tapping on the banner in banner creative, because it working only on banner
eventData:
["click", {…}, "https://www.verve.com/"]
options: 
undefined

Then
    let eventName = eventData.shift(),
      redirectUrl = eventData.pop(),
      eventParams = eventData[0] || {},
      data = {eventName, eventParams, redirectUrl, baseUrl: this.baseUrl};

And extending eventParams, this.defaultParams() like trackPixel
Then counting pulse like in trackPixel
Testing cta, imp, click in the event name like trackPixel

But after all we are not firing an image like in trackPixel
We are getting url from EventFactory.build(data)
And triggering this._triggerRedirect(eventUrl, options); 
TODO now the options is undefined and I don’t know when it is defined :D

### 🥝_triggerRedirect(destination, options = {})  

If our creative support mraid then we are opening it by `window.mraid.open(destination)`;
Destination is the url building with `EventFactory.build(data)` in `trackRedirect` method.
Else we are updating our anchor with new destination, creating click event and dispatching.

## 📑 FILE: lib/timer.js

The result of timer we can notice at the first when we are firing `imp` in 
`tackPixel(eventName, params = {})`

Logging the params argument we can get `hbt` and `pul`
```json
cpv: "1.6.0"
hbt: 11
pul: 4
```

In expandable creative at the first is working hbt - heart beat, it is starting from the first second with imp event and counting seconds without interruption(_may be there are cases, but I don’t come across these ://_ ). When we are tapping to the banner then starting count pulse and after closing expandable it continues counting.
In case of interstitial pulsate starting count after 1 second. At the first counting `hbt`, and all this time the count of pulsate is by 1 less than `hbt`.  

For banner type creative working only `hbt`.

### 🍊constructor()
In Timer class we have constructor that have two fields 
this.started = false;
this.offset = 0;  

<sup>used in:</sup>   
<sup>src/tagjs/controllers/bases/ad_base.js - tagjs</sup>  


### 🥒setOffset(amount)
This is for app expandable type. 
Banners must pass the current `hbt` value through to the panel. And for pulse timer - in the expandable it must continue time from previous banner click  
`this.offset = amount;`  
We are using offset for the `getDuration` method.

<sup>used in:</sup>  
<sup>src/tagjs/controllers/bases/ad_base.js - tagjs</sup>  



### 🥒start()
If the field `started` has `false` value then we are getting current date/time and giving it to `this.startTime`.

<sup>used in:</sup>  
<sup>src/tagjs/controllers/bases/ad_base.js - tagjs</sup>  
<sup>src/tagjs/lib/logger.js - tagjs</sup>  
<sup>src/tagjs/lib/heart_beater.js - tagjs</sup>  



### 🥒getDuration()
Here we are counting `initialDuration` what is the difference between date now and `this.startTime`. If we have `offset` then we are adding it also.  
<sup>used in:</sup>  
<sup>src/tagjs/controllers/bases/app_expandable_ad.js - tagjs</sup>  
<sup>src/tagjs/lib/logger.js - tagjs</sup>  


## 📑 FILE: lib/visibility.js
Here we are using page visibility api. The Page `Visibility API` is a browser-based interface that tells your JavaScript application if the page is visible to the user or in the background.
[<sup>read more</sup>](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) 
[<sup>read more</sup>](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
[<sup>read more</sup>](https://golb.hplar.ch/2019/07/page-visibility-api.html)

In this file we have an object visibility with subscribe(callback, errorCallback).
Callback comes from the ad_base.js `handleVisibility(state)`.  


### 🥒subscribe(callback, errorCallback)
If we are using creative on verve sdk we are calling subscribeApp(callback, errorCallback) else subscribeWeb(callback)
<sup>used in:</sup>  
<sup>src/tagjs/controllers/bases/ad_base.js - tagjs</sup>  


### 🥒subscribeApp(callback, errorCallback)  
Here we are adding event listener with the `visibilitychange` event name (or `msvisibilitychange`, or `webkitvisibilitychange`).  
If in the `document.hidden` we haven’t undefined value and function callback({visible: !document[hidden]}).
TODO more details


### 🥒subscribeWeb(callback)  
This function is very familiar with subscribeApp but here we are subscribing to the vrvsdk (vrvsdk.subscribeVisibilityChangeListener). 
TODO more details


## 📑 FILE: lib/window_bridge.js
TODO


## 📑 FILE: lib/heart_beater
Not used
TODO

