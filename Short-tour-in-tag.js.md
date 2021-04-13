Լet's understand the main working flow of the **tag.js**. 

Let's start from core tag.js.   
_The creative-toolkit as a group of useful functions, they used in many files in a creative project, but they are not providing the main flow of tag.js. _  

The first function of Tag.js calling in `demo.html`.  

```html
<html>

<head>
  <meta name="HandheldFriendly" content="true" />
  <meta name="MobileOptimized" content="width" />
  <meta name="viewport" content="width=device-width, minimum-scale=1, maximum-scale=1, user-scalable=no" />
</head>

<body style="margin: 0; padding: 0">
  <div class="vrvWrap" style="width: 100%; height: 100%;">
    <img 
      style="display: none;" 
      onerror="
          (function (w, d, i) 
            {
              var tagElement = i.parentNode;
              var c = {
                'creativeParams': {
                  'variant': '',
                  'product1Url': 'https://www.google.com/',
                  'product2Url': 'https://www.google.com/',
                  'segmentId': ''
                },
                'trackBase': 'https%3A%2F%2Fgo.vrvm.com%2Ft%3Ff%3D42%26c%3D42%26r%3D42%26adnet%3D42%26paid%3D42%26poid%3D42%26ui%3D42%26uis%3D42',
                'appmw': 'mw',
                'latitude': '33.1308002',
                'longitude': '-117.3205237',
                'flightId': '42',
                'creativeId': '42',
                'requestId': '42',
                'adnetId': '42',
                'trackImp': '',
                'trackClick': '',
                'type': 'expandable',
                'width': '320',
                'height': '50',
                'bannerUrl': './banner.html' + location.search,
                'panelUrl': './panel.html' + location.search,
                'expandedUrl': 'https://tags-prod.vrvm.com/tags//expanded.html?tagjs_version=1.6.0',
                'transition': 'fade'
              };
              var script = document.createElement('script');
              script.src = 'https://creative-platform.vrvm.com/tagjs/tag.1.6.0.js';
              script.onload = function () {
                Verve.controllers.factories.AdFactory.makeAd(tagElement, c);
              };
              tagElement.appendChild(script);
            }
          )(window, document, this);
      " 
      src="data:image/png,vrvm" />
  </div>
</body>

</html>
```  
Pay attension to   

```javascript
Verve.controllers.factories.AdFactory.makeAd(tagElement, c);
```  

You can find the `makeAd(tagElement = document.body, options = {})` method in controllers/factories.   


```javascript
  makeAd(tagElement = document.body, options = {}) {
    let Controller = null;

    if (this._isBanner(options.type)) {
      if (this._useMraid(options.appmw)) {
        Controller = MraidBannerAd;
      } else {
        Controller = BannerAd;
      }
    } else if (this._isExpandable(options.type)) {
      if (this._useMraid(options.appmw)) {
        Controller = MraidExpandableAd;
      } else if (this._useApp(options.appmw)) {
        Controller = AppExpandableAd;
      } else if (this._useMobileWeb(options.appmw)) {
        Controller = MobileWebExpandableAd;
      }
    } else if (this._isInterstitial(options.type)) {
      if (this._useMraid(options.appmw)) {
        Controller = MraidInterstitialAd;
      } else if (this._useApp(options.appmw)) {
        Controller = AppInterstitialAd;
      } else if (this._useMobileWeb(options.appmw)) {
        Controller = MobileWebInterstitialAd;
      }
    }

    if (Controller) {
      return new Controller({tagElement, config: options});
    }

    throw "unable to make ad";
  }
```

Data passing in the makeAd(tagElement = document.body, options = {}) and method choosing a suitable controller based on data.  
The work of controllers starting from the base controller ad_base.js. 
Please pay attention to options. They are not coming from our demo.html when we are publishing. The final tag you can find in ads.verve.com (for example - https://ads.verve.com/creatives/2936285)

📦bases  
 ┣ 📜ad_base.js  
 ┣ 📜expandable_ad_base.js  
 ┗ 📜interstitial_ad_base.js  

If the creative type is expandable then `expandable_ad_base.js` extends the base controller and adding methods and fields for expandable type (the same with `interstitial_ad_base.js`).   
 
The flow is continuing in xxxx controllers. 

📦controllers  
 ┣ 📂bases  
 ┃ ┣ 📜ad_base.js  
 ┃ ┣ 📜expandable_ad_base.js  
 ┃ ┗ 📜interstitial_ad_base.js  
 ┣ 📂factories  
 ┃ ┗ 📜ad_factory.js  
 ┣ 📜app_expandable_ad.js  
 ┣ 📜app_interstitial_ad.js  
 ┣ 📜banner_ad.js  
 ┣ 📜mobile_web_expandable_ad.js  
 ┣ 📜mobile_web_interstitial_ad.js  
 ┣ 📜mraid_banner_ad.js  
 ┣ 📜mraid_expandable_ad.js  
 ┗ 📜mraid_interstitial_ad.js  

The controllers are handling events and subscribing to -
`click`, `show`, `close`, ...
Then after subscribing we are also handling events depends on their type. We are tree types of events - click, imp, track.
Click is working when we are clicking on banner. And depend of creative type we are handling event If it is banner then we have to have object about click
Then the controllers are creating `iframes` by the type of creative.  
The iframes making by `views`.  
The base view is `tag.js`, Here element(by default <div>) is creating and adding attributes by passing arguments. Adding also the methods destruct(), 
```javascript
  hide()  
  show()  
  toggle()  
  animateIn(transition = 'fade')  
  animateOut(transition = 'fade')  
  animate(transition = 'fade')   
  appendTo(selector) 
``` 
Then the workflow continuing by  
 
`iframe_tag.js`  
Here creating `iframe` element.  

`creative_tag.js`  
adding special styles
```css
        display: 'block',
        border: 'none',
        overflow: 'hidden',
        '-webkit-touch-callout': 'none',
        '-webkit-user-select': 'none'
```

`creative_tag_expanded.js`  
This view working for panel  

📦views  
 ┣ 📜creative_tag.js  
 ┣ 📜creative_tag_expanded.js  
 ┣ 📜iframe_tag.js  
 ┗ 📜tag.js  

