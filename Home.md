#Welcome to the vteargvee wiki!

```javascript
var obj = {};
var node = document.createElement('div');

ct.dom.isElement(obj); // false
ct.dom.isElement(node); // true
ct.dom.isElement(document.body); // true

```

```
project
│   README.md
│   file001.txt    
│
└───folder1
│   │   file011.txt
│   │   file012.txt
│   │
│   └───subfolder1
│       │   file111.txt
│       │   file112.txt
│       │   ...
│   
└───folder2
    │   file021.txt
    │   file022.txt
```

```
📦src
 ┣ 📂creative-toolkit
 ┃ ┣ 📜dom.js
 ┃ ┣ 📜domFx.js
 ┃ ┣ 📜entry.js
 ┃ ┣ 📜features.js
 ┃ ┣ 📜index.js
 ┃ ┣ 📜location.js
 ┃ ┣ 📜log.js
 ┃ ┣ 📜message_man.js
 ┃ ┣ 📜messages.js
 ┃ ┣ 📜query.js
 ┃ ┣ 📜url.js
 ┃ ┣ 📜util.js
 ┃ ┗ 📜version.js
 ┗ 📂tagjs
 ┃ ┣ 📂controllers
 ┃ ┃ ┣ 📂bases
 ┃ ┃ ┃ ┣ 📜ad_base.js
 ┃ ┃ ┃ ┣ 📜expandable_ad_base.js
 ┃ ┃ ┃ ┗ 📜interstitial_ad_base.js
 ┃ ┃ ┣ 📂factories
 ┃ ┃ ┃ ┗ 📜ad_factory.js
 ┃ ┃ ┣ 📜app_expandable_ad.js
 ┃ ┃ ┣ 📜app_interstitial_ad.js
 ┃ ┃ ┣ 📜banner_ad.js
 ┃ ┃ ┣ 📜mobile_web_expandable_ad.js
 ┃ ┃ ┣ 📜mobile_web_interstitial_ad.js
 ┃ ┃ ┣ 📜mraid_banner_ad.js
 ┃ ┃ ┣ 📜mraid_expandable_ad.js
 ┃ ┃ ┗ 📜mraid_interstitial_ad.js
 ┃ ┣ 📂lib
 ┃ ┃ ┣ 📜event_factory.js
 ┃ ┃ ┣ 📜heart_beater.js
 ┃ ┃ ┣ 📜logger.js
 ┃ ┃ ┣ 📜timer.js
 ┃ ┃ ┣ 📜visibility.js
 ┃ ┃ ┗ 📜window_bridge.js
 ┃ ┣ 📂models
 ┃ ┃ ┗ 📜config.js
 ┃ ┣ 📂views
 ┃ ┃ ┣ 📜creative_tag.js
 ┃ ┃ ┣ 📜creative_tag_expanded.js
 ┃ ┃ ┣ 📜iframe_tag.js
 ┃ ┃ ┗ 📜tag.js
 ┃ ┣ 📜config.js
 ┃ ┣ 📜entry.js
 ┃ ┣ 📜index.js
 ┃ ┣ 📜util.js
 ┃ ┗ 📜version.js
```