First of all, you would like to try logging some properties or test something somewhere for more deep understanding. And for this reason first of all start to run the code.  
test
- Go to the [National Ad Development](https://github.com/VerveWireless/National_Ad_Development) repository and clone it.

- Open in the terminal and run  
	 `$ npm i`   
	 `$ git submodule init`   
	_Downloading the National Ad Custom submodule repository can take considerable time._
	_About **National Ad Development** and **National Ad Custom** you can read on the magic pages of our documentation._

- There is a horrible thing that you have to set up ->  
[read here](https://pubnativegmbh.atlassian.net/wiki/spaces/EN/pages/1006833105/National+Campaigns+How+To).  
			_If you have some questions, please free to ask us_  
			_ext_arevik.arevyan@pubnative.net_   
			_ext_seda.hayrapetyan@pubnative.net_  
  
- Now all creatives are on your computer in the public/custom directory. Please find [examples](https://github.com/VerveWireless/National_Ad_Custom/tree/master/test/examples) in the test creative folder and open one of them in the terminal (If you prefer to create your own creative - [read here](https://docs.google.com/document/d/1DeP9YnJ1zDuQJRHlV1OQ6vYeF4zOz7qpCJaTKoUG1Tc/edit)).

- Run:  
`$ npm i`  

- Run:  
`$ gulp dev`  

 🎉🎉🎉 now you could see the creative in the browser.
	
- Go to the `demo.html` file and change the value of `<script>` src attribute to the ran on localhost tag.js file (`http://xxx.x.x.x:xxxx/dist/tag.x.x.x.js`). But now let’s go running tag.js code.

- For building tag.js run in terminal 
`$ npm run build:watch`  

You can find in the dist folder the output result. We need the tag.x.x.x.js file served on the local server.
- Download the [live-server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension for vs code and install. Run server and open from browser dist/tag.x.x.x.js, copy the source, and past in demo.html. Change also in .html files (`banner.html`, `panel.html`) script source to `http://xxx.x.x.x:xxxx/dist/creative-toolkit.x.x.x.js`
 
- Go to the `src/tagjs/index.js` and log something. You can see the result in the browser inspect on `http://localhost:3000/demo-phone.html`

- You can also test creatives with Verve test [apk](https://drive.google.com/file/d/1YDhIkxODHStuIxvjGhTS5OugztNCXC49/view?usp=sharing), changing src with Charles proxy :)  
Rewrite
`https://creative-platform.vrvm.com/tagjs/tag.x.x.x.js` to
`http://localhost.charlesproxy.com:xxxx/dist/tag.x.x.x.js`.