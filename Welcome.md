Welcome to the most important repository tag.js. Here you will discover how to create our creatives with their essential power-handling events. 

First of all, you would like to try logging some properties or test something somewhere for more deep understanding. And for this reason, start to run the code first of all.

Go to the National Ad Development repository and clone it.

Open in the terminal and run
	 $ npm i
	 $ git submodule init 
	National Ad Custom is the submodule repository (it can take 			 considerable time).
	
	About National Ad Development and National Ad Custom 
	you can read on the magic pages of our documentation.

3. Only there is a horrible thing that you have to set up ->
read here
			If you have some questions, please free to ask us
			ext_arevik.arevyan@pubnative.net 
			ext_seda.hayrapetyan@pubnative.net
  
4. Now all our creatives are on your computer in the public/custom directory. Please find it in the test creative folder and open it in the terminal (If you prefer to create your own creative - read here). 
This is expandable creative with a map. Open it in the terminal.

5. $ npm i 

6. $ gulp dev 
Tad-am you now could see the creative in the browser 🎉🎉🎉.
	
7. Go to the demo.html file and change the value of <script> src attribute to the ran on localhost tag.js file (http://xxx.x.x.x:5500/dist/tag.1.6.0.js). But now let’s go running our tag.js code.

8. For building tag.js run in terminal 
$ npm run build:watch

You can find in the dist folder the output result. We need the tag.1.6.0.js file served on the local server.
9. Download the live-server extension for vs code and install it. Run server and open from browser dist/tag.1.6.0.js, copy the source, and past in demo.html.

10.Go to the src/tagjs/index.js and log something. You can see the result in the browser inspect on http://localhost:3000/demo-phone.html