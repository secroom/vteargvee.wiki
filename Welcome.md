Welcome to the most important repository **tagjs**. Here you will discover how to create creatives with their essential power-handling events.
In this documentation, you can find info about every function or method and every additional info about their use and effects.

Tagjs repository gives you two nested projects.
 
**TAGJS**   
**CREATIVE-TOOLKIT** 
 
Those are related to each other. Tagjs uses the functionality of creative-toolkit, but besides tagjs, the functionality of creative-toolkit use also  [Hooligan](https://github.com/VerveWireless/hooligan), [Tag-builder](https://github.com/VerveWireless/tag-builder), [National Ad Custom](https://github.com/VerveWireless/National_Ad_Custom), and [National Ad Development](https://github.com/VerveWireless/National_Ad_Development). When you are making some changes in these projects, please test also in mentioned projects.

In creative-toolkit, you can find only functions. In tag.js you can find a project written by **MVC pattern**.
The code of tagjs starts to run from every runneding creative. The first method you can find in demo.js - [makeAd](https://github.com/VerveWireless/National_Ad_Custom/blob/c439935bb4548a2e21bb2bd45273b503e190aca8/test/examples/expandable_ad/demo.html#L26) method. For better understanding and investigating please use also test files. They are created by **karma, mocha, chai,** and **sinon**.

Structure of code.  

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