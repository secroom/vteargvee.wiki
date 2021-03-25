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


# 🥅Controllers

## 📑 FILE: controllers/bases/ad_base.js

The base of creatives. Main controller in the MVC pattern.


### 🥒constructor(options={})  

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


### 🥒constructor(options = {})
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

`constructor(options = {})`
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

constructor(options = {})
Fields


    this.bannerFrame = this.buildBannerFrame();
    this.expandedFrame = this.buildExpandedFrame();

Appending banner to this.tagElement (comping from demo.html) -- <div class=’vrvWrap’ style=’width: 100%; height: 100%’>...</div>

Appending panel to tag.util.expandedTarget() -- <body style=’margin: 0; padding: 0’>...</body>

    this.expandedFrame.hide();


Registering windows 
Learn more
	
       this.messageMan.registerWindow(this.bannerFrame.window());
this.messageMan.registerWindow(this.expandedFrame.window());

Subscribing to ‘location’ for banner and expandable

    this.bannerFrame.el.onload = () => {
      this.messageMan.registerWindow(this.bannerFrame.window());
      this.handleImp();
      this.messageMan.publish("env", this.env);
    };

    this.expandedFrame.el.onload = () => {
      this.messageMan.registerWindow(this.expandedFrame.window());
      this.messageMan.publish("env", this.env);
    };



On banner and expandable frames load we are publishing ‘env’ with 
     	isAndroid: false
      isIOS: false
      isPreview: false
      mraid: true
      vrvsdk: true
Object, and only on banner load handling imression



destruct()

    this.enableParentScroll();
    this.bannerFrame.el.onload = null;
    this.bannerFrame.destruct();
    this.bannerFrame = null;
    this.expandedFrame.el.onload = null;
    this.expandedFrame.destruct();
    this.expandedFrame = null;
    super.destruct();


bannerLocation(notification) && expandedLocation(notification) 
Read more 


handleClick()
Animating “in” with transition expanded frame
Publishing “show” message


Message name: `show` TODO   I can't find the subscription to show

Notifies the creative that the panel is loaded and in view. Subscribe to this message to ensure your code is only executed after the panel is in view, such as prompting for user location or requesting Google Maps.

Tracking click with trackClick
snapShotParentStyles();
preventParentScroll();



handleClose()
enableParentScroll();
Animating ”out” with transition expanded frame

preventParentScroll()
TODO


enableParentScroll()
TODO


snapShotParentStyles()
TODO





## 📑 FILE: controllers/mobile_web_interstitial.js

constructor(options = {})
Fields


    this.interstitialFrame = this.buildInterstitialFrame();

    this.expandedFrame.hide();


TODO why here 2 onload ??????
this.interstitialFrame.el.onload = () => {
      this.showInterstitial();
    };


Appending panel to tag.util.expandedTarget() -- <body style=’margin: 0; padding: 0’>...</body>


Registering windows 
Learn more
	
       this.messageMan.registerWindow(this.interstitialFrame.window());

 

   
    this.interstitialFrame.el.onload = () => {
      this.showInterstitial();
      this.messageMan.publish("env", this.env);
    };




On banner and expandable frames load we are publishing ‘env’ with 
     	isAndroid: false
      isIOS: false
      isPreview: false
      mraid: true
      vrvsdk: true
Object, and only on banner load handling impression



destruct()

    this.enableParentScroll();
    this.interstitialFrame.el.onload = null;
    this.interstitialFrame.destruct();
    this.interstitialFrame = null;
    super.destruct();

    if (this.inFriendlyFrame()) {
      this.removeFriendlyFrame();
    }
  




showInterstitial()
Animating “in” with transition expanded frame
Publishing “show” message


Message name: `show` TODO   I can't find the subscription to show

Notifies the creative that the panel is loaded and in view. Subscribe to this message to ensure your code is only executed after the panel is in view, such as prompting for user location or requesting Google Maps.

Tracking impression with handleImp()
snapShotParentStyles();
preventParentScroll();



handleClose()
Animating ”out” with transition expanded frame
And destructing 

inFriendlyFrame()
TODO

removeFriendlyFrame()
TODO


preventParentScroll()
TODO


enableParentScroll()
TODO


snapShotParentStyles()
TODO



## 📑 FILE: controllers/banner_ad.js

constructor(options = {})
config:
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


Here you can get more options because this creative was already published 

Making fields     
this.setupSubscriptions = this.setupSubscriptions.bind(this);
this.setupBannerFrame = this.setupBannerFrame.bind(this);

Calling this two methods 
   this.setupBannerFrame();
  this.setupSubscriptions();



Appending to tagElement (<div class="vrvWrap" style=”width: 100%; height: 100%;”></div>)

Subscribing to resizeBanner && restoreBannerSize




destruct()

    this.bannerFrame.el.onload = null;
    this.bannerFrame.destruct();
    this.bannerFrame = null;
    super.destruct();





handleLocation(notification)

Logging notification
cpv: "1.6.0"
hbt: 3
lat: 40.7185
long: -73.9876
poi: 9089311
x: 0.16
Tracking pixel via trackPixel 
This function is called from setupSubscibtion, subscribing to ‘location’


handleResize(data)
Logging data
height: "100%"
width: "100%"
Working for canopy banner only when baner is loading 


handleRestoreSize()
Working only for canopy banner and calling when we are collapsing canopy or automatically it is collapsed


setupBannerFrame()
this.bannerFrame = this.buildBannerFrame();
On load registering bannerFrame window, handling impression
Publishing  ’env’ event name, with env TODO

setupSubscriptions()
Registering bannerFrame window :// second time ://
And subscribing to location - handleLocation









buildBannerFrame()
Logging href 
https://ad.vrvm.com/creative/custom/test/examples/banner_ad/banner.html



Logging this.config.param("bannerUrl")
https://ad.vrvm.com/creative/custom/test/examples/banner_ad/banner.html


Logging hashString

creativeParams[variant]=&creativeParams[segmentId]=&width=320&height=50&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Fc%253D2916071%2526f%253D0%2526adnet%253D54%2526paid%253D4279%2526poid%253D38%2526r%253D000000d46037848e6ffa8e9529d8cd15%2526ui%253D0fb3d3f3-be83-4db0-9cef-c0b2dc9bda3e%2526uis%253Dg%2526countryCode%253DUS&appmw=app&latitude=40.72&longitude=-73.99&flightId=0&creativeId=2916071&requestId=000000d46037848e6ffa8e9529d8cd15&adnetId=54&DAA=true

Returning a new Creative Tag with href, hashString, verve-creative-banner class name, config’s height and 100% width.



handleClick()
Chaining new invent with click name and notification.trackClick || this.config.param('redirectUrl').




## 📑 FILE: controllers/app_expandable_ad.js


constructor(options = {})

The field are 
    this.handleClick = this.handleClick.bind(this);
    this.handleClose = this.handleClose.bind(this);

    this.setupBannerFrame = this.setupBannerFrame.bind(this);
    this.setupExpandedFrame = this.setupExpandedFrame.bind(this);
TODO
I can’t understand difference between this.config.param(‘expanded’) and “else”
:/// because banner creatives are not created by this controller
By the way if it is true
this.setupExpandedFrame();
Subscribing to location, registering expandedFrame and appending to tag.util.expandedTarget()
And calling this.expandedFrame.show()

else we are setting up banner frame this.setupBannerFrame();
Subscribing to location, registering bannerFrame and appending to this.tagElement

setupBannerFrame()
this.bannerFrame = this.buildBannerFrame();
On bannerFrame load registering window, handling impression and publishing ‘env’ event TODO ‘env’.





setupExpandedFrame()
this.expandedFrame = this.buildExpandedFrame();
On expandedFrame load registering expandedFrame window, Publishing ‘show’ and ‘env’  TODO ‘env’.








destruct()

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




handleClick()

Click to banner -- 
tracking click and creating expandedUrl (https://tags-prod.vrvm.com/tags/d1qo7E/expanded.html?tagjs_version=1.6.0#creativeParams[variant]=&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackImp=&trackClick=&type=expandable&width=320&height=50&bannerUrl=https%3A%2F%2Fad.vrvm.com%2Fcreative%2Fcustom%2Ftest%2Fexamples%2Fexpandable_ad%2Fbanner.html&panelUrl=https%3A%2F%2Fad.vrvm.com%2Fcreative%2Fcustom%2Ftest%2Fexamples%2Fexpandable_ad%2Fpanel.html&expandedUrl=https%3A%2F%2Ftags-prod.vrvm.com%2Ftags%2Fd1qo7E%2Fexpanded.html%3Ftagjs_version%3D1.6.0&transition=fade&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Fc%253D2916073%2526f%253D0%2526adnet%253D54%2526paid%253D4279%2526poid%253D38%2526r%253D000002106037ba3a860f5bea50297032%2526ui%253D0fb3d3f3-be83-4db0-9cef-c0b2dc9bda3e%2526uis%253Dg%2526countryCode%253DUS&appmw=app&latitude=36.12&longitude=-115.14&flightId=0&creativeId=2916073&requestId=000002106037ba3a860f5bea50297032&adnetId=54&dfpUrl=&cpv=1.6.0&expanded=true&hbt=15&pul=0)

Creating a element giving this link to href attribute and dispatching event



handleClose()
this.expandedFrame.hide();



## 📑 FILE: controllers/app_interstitial_ad.js
constructor(options = {})
this.interstitialFrame = this.buildInterstitialFrame();
Appending interstitialFrame to expandedTarget and registering window

On load registering window, publishing ‘show’ and ‘env’
Handling impression.

destruct()
this.interstitialFrame.el.onload = null;    
this.interstitialFrame.destruct();
this.interstitialFrame = null;
super.destruct();



## 📑 FILE: controllers/mraid_banner_ad.js
I can't test it because we have not received mraid creatives. Please find it in ad_factory, when we are choosing a controller for creative. Looking to the code you can notice that here we haven't event subscription in constructor resizeBanner and restoreBanneSize, and we are not appending to tagElement banner frame and in setupBannerAd that is same with usual banner buildBannerFrame method there is only missing this.messageMan.registerWindow(this.bannerFrame.window());
line.  Other methods are the same.




## 📑 FILE: controllers/mraid_expandable_ad.js


## 📑 FILE: controllers/mraid_interstitial_ad.js





🥅Views
## 📑 FILE: view/tag.js
  constructor(name = 'div', attributes = {}, children = []) {
    this.el = ct.dom.create(name, attributes, children);
  }


Logging 
Name -- iframe
Attributes -- 
allow: "geolocation"
class: "verve-creative verve-creative-expanded"
height: "100%"
scrolling: "auto"
seamless: "seamless"
src: "./panel.html?variant=orange#creativeParams[variant]=orange&creativeParams[landingPageUrl]=&creativeParams[segmentId]=&trackBase=https%253A%252F%252Fgo.vrvm.com%252Ft%253Ff%253D42%2526c%253D42%2526r%253D42%2526adnet%253D42%2526paid%253D42%2526poid%253D42%2526ui%253D42%2526uis%253D42&appmw=mw&latitude=33.1308002&longitude=-117.3205237&flightId=42&creativeId=42&requestId=42&adnetId=42&width=320&height=50&DAA=false"
width: "100%"
Children -- []

Here we are creating element with given attributes

And giving possibility with ct functions to: 
destruct()

hide()

show()

toggle()

animateIn(transition = 'fade')

animateOut(transition = 'fade')

animate(transition = 'fade')

appendTo(selector)



## 📑 FILE: view/iframe_tag.js


constructor(options = {})
Calling super constructor with  ‘iframe’ -> creating iframe with following attributes
             src: options.src,
      class: options.class,
      width: options.width,
      height: options.height,
      scrolling: options.scrolling,
      seamless: options.seamless,
      style: options.style,
      allow: options.allow,

window

Returning this.el.contentWindow;


## 📑 FILE: view/creative_tag.js
Calling super constructor with following attributes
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


## 📑 FILE: view/creative_tag_expanded.js
Calling super constructor with following attributes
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
