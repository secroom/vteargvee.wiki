_**Note:** Sed es masy chisht klini dnel inch vor eji het, arandzin chlini,_
_kam veranvanenq Debugging_


There are few ways to debug or test tagjs.

### Locally

To debug tagjs or creative toolkit locally follow these steps.

* Run in terminal `$ npm run build:watch` 
* Run server and open in browser dist/tag.x.x.x.js, copy the source. 
* Choose any creative and replace tagjs url in `demo.html` with the copied URL.
* Change also in .html files (`banner.html`, `panel.html`) script source to `http://xxx.x.x.x:xxxx/dist/creative-toolkit.x.x.x.js`
* Run `$ gulp dev` for the creative(this should be done in `National_Ad_Development` repo, in the directory of the creative)

When testing on real creatives be sure not to push these changes to github or deploy the creative__.



### Published creative

#### This can be done with Charles Proxy.

* Download Verve test [apk](https://drive.google.com/file/d/1YDhIkxODHStuIxvjGhTS5OugztNCXC49/view?usp=sharing)
* Add rewrites in Charles to change
`https://creative-platform.vrvm.com/tagjs/tag.x.x.x.js` 
to
`http://localhost.charlesproxy.com:xxxx/dist/tag.x.x.x.js`.
* Example rewrites here.

_**Note:** Sed es here-y dardzru link, u rewritnery donwload ara, dir vorpes link eli_

#### In velocity
Tagjs URL can be changed also in velocity.
Better to do this only on test creatives.

* Change creative toolkit URLs in the creative files(in `banner.html`, `panel.html`)
* Deploy creative
* Open velocity page and click Edit
* Update tagjs url with the local one and save
* Test with Verve test app





_**Note:** Es masy pahenq, bayc tanenq urish tex, erevi skzbnery_

_If you have any questions, feel free to ask us_  
_ext_arevik.arevyan@pubnative.net_   
_ext_seda.hayrapetyan@pubnative.net_  