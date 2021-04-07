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
* Example rewrites [here](https://drive.google.com/file/d/1J3hxNxDLH5Z6_JlmqzvJGxwpNVNfToMm/view?usp=sharing).


#### In velocity
Tagjs URL can be changed also in velocity.
Better to do this only on test creatives.

* Change creative toolkit URLs in the creative files(in `banner.html`, `panel.html`)
* Deploy creative
* Open velocity page and click Edit
![velocity_edit](https://drive.google.com/file/d/1ldCZE00oZFfKxKQHw6ogTRNhynpVoJox/view?usp=sharing)
* Update tagjs url with the local one and save
* Test with Verve test app
_Don't forget to run VPN and change location to US. <sup>if you are not in US 😃😃</sup>_
> * Run the app
> * Allow access to device's location
  ![1](https://drive.google.com/file/d/1VNx_T2DjuPpIJAKJCB7Ru0_6iXHmvA9J/view?usp=sharing)
> * Select QA1
  ![2](https://drive.google.com/file/d/1MD9hCxHadkrG8q2-zKEa3VCzodyv3j3X/view?usp=sharing)
> * Open menu
  ![3](https://drive.google.com/file/d/1aoI0hJoKu3h5vU-gRbDC5o_9XslVR8jY/view?usp=sharing)
> * Go to the settings
  ![4](https://drive.google.com/file/d/1r6JIX48nXCV8cEGELUmb5ara3liQXG7f/view?usp=sharing)
> * Open about
  ![5](https://drive.google.com/file/d/1hSgV8piINjc4IE16MZcVV4PjZa5cxuX4/view?usp=sharing)
> * Long press the Verve's button
  ![6](https://drive.google.com/file/d/1zxKNvVRy_M3W2ksglLTljtcNbxmwDze8/view?usp=sharing)
> * Automatically will activate the admin mode
  ![7](https://drive.google.com/file/d/1NUs_iEevwzpeA8ISrDaEEvJN5eiQgkEU/view?usp=sharing)
> * Go to the menu and select the creative preview 
  ![8](https://drive.google.com/file/d/18DQsgw_pnNE3nk2LxDoVMZQHGu7E7o-E/view?usp=sharing)
> * Disable OTAS, input the creative id and select the type of creative
  ![9](https://drive.google.com/file/d/1hVsEDQH3FaOIFb9Ai5kEOHUHQPV1k8h0/view?usp=sharing)
> * 💥💥💥💥
  ![10](https://drive.google.com/file/d/1wyVLLzmzWj4th5O14rTTefEEdg2xjG8y/view?usp=sharing)

_If you have any questions, feel free to ask us_  
_ext_arevik.arevyan@pubnative.net_   
_ext_seda.hayrapetyan@pubnative.net_  