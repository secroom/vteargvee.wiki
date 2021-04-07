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
  ![1](https://vervedoccontent.s3.eu-north-1.amazonaws.com/1.jpeg)  
> * Select QA1  
  ![2](https://vervedoccontent.s3.eu-north-1.amazonaws.com/2.jpeg)  
> * Open menu  
  ![3](https://vervedoccontent.s3.eu-north-1.amazonaws.com/3.jpeg)  
> * Go to the settings  
  ![4](https://vervedoccontent.s3.eu-north-1.amazonaws.com/4.jpeg)  
> * Open about  
  ![5](https://vervedoccontent.s3.eu-north-1.amazonaws.com/5.jpeg)  
> * Long press the Verve's button  
  ![6](https://vervedoccontent.s3.eu-north-1.amazonaws.com/6.jpeg)  
> * Automatically will activate the admin mode  
  ![7](https://vervedoccontent.s3.eu-north-1.amazonaws.com/7.jpeg)  
> * Go to the menu and select the creative preview   
  ![8](https://vervedoccontent.s3.eu-north-1.amazonaws.com/8.jpeg)  
> * Disable OTAS, input the creative id and select the type of creative  
  ![9](https://vervedoccontent.s3.eu-north-1.amazonaws.com/9.jpeg)  
> * 💥💥💥💥  
  ![10](https://vervedoccontent.s3.eu-north-1.amazonaws.com/10.jpeg)  

_If you have any questions, feel free to ask us_  
_ext_arevik.arevyan@pubnative.net_   
_ext_seda.hayrapetyan@pubnative.net_  